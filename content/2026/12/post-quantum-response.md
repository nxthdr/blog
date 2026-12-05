---
title: "What we did after the NSA's post-quantum advisory"
date: "2026-12-04"
authors:
- name: Matthieu Gouel
  link: https://github.com/matthieugouel
  image: https://github.com/matthieugouel.png
tags:
- security
- infrastructure
---

The NSA [published an advisory](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) urging operators of national security systems to "immediately accelerate" their move to post-quantum cryptography, warning that some cryptographic systems in use today are already affected, without saying which. nxthdr is not a national security system, but the advice applies to anyone running infrastructure, so we followed the three steps it recommends: inventory, assess, triage. It was also the push we needed to close a gap we had known about for a long time.

<!--more-->

## Two threats, two kinds of cryptography

It helps to separate two uses of public-key cryptography, because they fail differently.

**Key exchange** decides the secret that encrypts a session. If it breaks, an attacker who recorded the traffic years ago can decrypt it after the fact. This is the "harvest now, decrypt later" threat, and it is why key exchange is urgent: traffic recorded today is already exposed to tomorrow's breaks.

**Signatures** prove who you are talking to (host keys, certificates, firmware signatures). If they break, an attacker can impersonate a server, but only on live connections. A broken signature does not let anyone read old traffic.

The good news is that hybrid key exchange, which combines a classical algorithm with a post-quantum one such as ML-KEM, covers both threats at once: an attacker has to break both halves. If either the quantum or the classical half holds, the session stays private.

## Inventory

We listed everything on the platform that uses cryptography, and checked what each component actually negotiates on the wire rather than what its documentation promises.

- **SSH** was already fine. Every host we tested negotiates a hybrid key exchange: the newer ones use ML-KEM with X25519, the older Debian and Ubuntu hosts use sntrup761 with X25519. Both are post-quantum hybrids.
- **HTTPS** was fine too. Our websites sit behind [Caddy](https://caddyserver.com/), which negotiates `X25519MLKEM768` by default.
- **Our Rust services** needed a closer look. Most use [rustls](https://github.com/rustls/rustls), which only offers ML-KEM with the aws-lc-rs backend, and some of our crates pulled in both backends. Reading the dependency trees and the library sources settled it: the gateways actually use OpenSSL 3.6 through reqwest, which leads with the hybrid group, and the [Saimiris](https://github.com/nxthdr/saimiris) agent offers it too. We confirmed each one with `openssl s_client` against the real endpoints.
- **WireGuard**, which carries our routing traffic between Amsterdam and Frankfurt, uses Curve25519 only. No post-quantum component at all.
- **Kafka** was a gap we already knew about, and gets its own section below.

## WireGuard: preshared keys

WireGuard's protocol is fixed: there is no post-quantum handshake to switch on. It does have an optional `PresharedKey` per peer, a symmetric secret that is mixed into the session keys. With it, an attacker who breaks Curve25519 still cannot derive the keys without the preshared secret, and symmetric keys are not threatened the same way. This is the mitigation the WireGuard authors recommend for post-quantum resistance.

We generated one key per tunnel, stored it in our Ansible Vault, and deployed both ends together. The tunnel came back immediately, and the BGP session riding on it reestablished in about 50 seconds.

## Finally encrypting our probing pipeline

Our probing agents run on Vultr and talk to our [Redpanda](https://redpanda.com/) (Kafka) broker in Amsterdam: they receive the probes users submit, and send back millions of replies an hour. We knew this traffic was not encrypted: the agents reached the broker directly over the public internet, with `SASL_PLAINTEXT`. The password was protected by the SCRAM challenge, but the probes and their results crossed the internet in cleartext. Fixing it was always on our list, just never at the top of it.

No post-quantum upgrade matters for a connection that is not encrypted in the first place, so the advisory was the right moment to finally take the swing.

The fix had a few parts:

- **TLS support in Saimiris.** The agent only knew `PLAINTEXT` and `SASL_PLAINTEXT`. We added `SASL_SSL`, with an option to pin a certificate authority ([saimiris#86](https://github.com/nxthdr/saimiris/pull/86)). The change also removed the authentication code that had been copied five times.
- **A TLS listener on Redpanda, with a private CA.** Our usual path, Let's Encrypt through Caddy, does not work here: the broker's hostname points at the broker itself, so Caddy cannot answer the challenge for it. Since every client is ours, we created a private certificate authority and had the agents pin it. That turned out to be stricter than a public CA, since no other authority can vouch for our broker.
- **A gradual migration.** We opened the TLS listener next to the plaintext one, moved one agent first and watched it handle a full probing round, then moved the others after their running batch finished, so no measurement was cut short. Services on the same host as the broker moved to its internal listener. Only then did we close the plaintext port.

Redpanda ships with OpenSSL 3.5, and our agent images are built on Debian trixie, which also uses OpenSSL 3.5. So the new connections did not just get encrypted: they negotiate TLS 1.3 with `X25519MLKEM768`, a hybrid post-quantum key exchange. The probing pipeline went from no encryption to post-quantum encryption in one step.

## Then we upgraded every server

The inventory made one thing clear: most of what was left was a matter of versions. Four of our nine servers still ran older releases, three routers on Debian 12 and our core server on Ubuntu 24.04 LTS. Their SSH was post-quantum through sntrup761, but they could not get the new host keys, and their system OpenSSL (3.0) had no ML-KEM at all. So instead of listing them as "will switch later", we upgraded them: the three routers to Debian 13, and the core server, which runs most of the platform, to Ubuntu 26.04 LTS, whose OpenSSL 3.5 and OpenSSH 10.2 ship ML-KEM by default.

We checked the result on the wire again, from outside, on every server:

| | When this post was first published | Now |
|---|---|---|
| SSH key exchange | ML-KEM on 5 servers, sntrup761 on 4 | `mlkem768x25519` on all 9 |
| Post-quantum SSH host key (`ssh-mldsa44-ed25519`) | 4 servers | 8 of 9 |
| System OpenSSL with ML-KEM and ML-DSA | 5 servers (3.5) | all 9 (3.5) |
| HTTPS and Kafka | `X25519MLKEM768` | `X25519MLKEM768` |

Every server now uses the same standardized key exchange, ML-KEM, rather than two different post-quantum schemes, and every tool on every host (package downloads, scripts, anything linked against the system OpenSSL) can negotiate it too. The one server without the post-quantum host key is the core: Ubuntu 26.04 ships OpenSSH 10.2, and the host key type needs 10.6. No Ubuntu release ships 10.6 yet (26.10 has 10.5, and 10.6 is only in the development series), and a [backport to 26.04](https://bugs.launchpad.net/ubuntu/+source/openssh/+bug/2181621) has been requested but not done. Since we stay on LTS releases, the core will likely get it with the next LTS unless that backport lands. Its key exchange is post-quantum like everywhere else.

## What we cannot fix (yet)

Some items on the list are not ours to change, or not changeable today:

- **Signatures.** Let's Encrypt does not issue post-quantum certificates yet. OpenSSH added a hybrid post-quantum host key type (`ssh-mldsa44-ed25519`) in [10.6](https://www.openssh.org/releasenotes.html), released in October. All our Debian servers now run 10.6 from Debian's backports and offer that key next to the classical ones. Our core server is the exception until an Ubuntu LTS ships 10.6 (see above). In the meantime, a broken signature only allows impersonation of live connections, not decryption of recorded traffic.
- **Firmware and hardware roots of trust**, the advisory's main focus, belong to our hosting providers and hardware vendors. Our part is keeping systems updated.
- **One external service** our gateways depend on only supports TLS 1.2 with classical key exchange. Only its operator can change that, and the credentials we send there can be rotated.
- **Strict CNSA 2.0** asks for ML-KEM-1024, while the hybrids deployed everywhere use ML-KEM-768. CNSA 2.0 is only mandatory for national security systems, so we treat it as a direction rather than a requirement.

## Takeaways

The advisory's advice is good advice for anyone, national security or not: inventory your cryptography, look at what it actually negotiates, and prioritize. For us, the most useful outcome was not a new algorithm: it was finally fixing the gap we had kept postponing. The second lesson is that most post-quantum progress comes from simply staying current: the algorithms are already in today's releases, and the biggest step we took was upgrading the servers that were behind.
