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

## What we cannot fix (yet)

Some items on the list are not ours to change, or not changeable today:

- **Signatures.** Let's Encrypt does not issue post-quantum certificates yet. OpenSSH added a hybrid post-quantum host key type (`ssh-mldsa44-ed25519`) in [10.6](https://www.openssh.org/releasenotes.html), released in October. Our Debian 13 servers now run 10.6 from Debian's backports and offer that key next to the classical ones. The others run OpenSSH 9.2 to 9.6, with no backport available, so they will switch when they move to a release that ships it. In the meantime, a broken signature only allows impersonation of live connections, not decryption of recorded traffic.
- **Firmware and hardware roots of trust**, the advisory's main focus, belong to our hosting providers and hardware vendors. Our part is keeping systems updated.
- **One external service** our gateways depend on only supports TLS 1.2 with classical key exchange. Only its operator can change that, and the credentials we send there can be rotated.
- **Strict CNSA 2.0** asks for ML-KEM-1024, while the hybrids deployed everywhere use ML-KEM-768. CNSA 2.0 is only mandatory for national security systems, so we treat it as a direction rather than a requirement.

## Takeaways

The advisory's advice is good advice for anyone, national security or not: inventory your cryptography, look at what it actually negotiates, and prioritize. For us, the most useful outcome was not a new algorithm: it was finally fixing the gap we had kept postponing.
