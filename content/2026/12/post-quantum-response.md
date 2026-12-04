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

The NSA [published an advisory](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) urging operators of national security systems to "immediately accelerate" their move to post-quantum cryptography. nxthdr is not a national security system, but one sentence in the release caught our attention: frontier AI companies had disclosed to the US government "recent discoveries that impact the security of some cryptographic systems currently in use". So the threat is no longer only a future quantum computer, and the release does not say which systems are affected. We took the advice literally and spent a day on the three steps it recommends: inventory, assess, triage. The most important thing we found was not a quantum problem at all.

<!--more-->

## Two threats, two kinds of cryptography

It helps to separate two uses of public-key cryptography, because they fail differently.

**Key exchange** decides the secret that encrypts a session. If it breaks, an attacker who recorded the traffic years ago can decrypt it after the fact. This is the "harvest now, decrypt later" threat, and it is why key exchange is urgent: traffic recorded today is already exposed to tomorrow's breaks.

**Signatures** prove who you are talking to (host keys, certificates, firmware signatures). If they break, an attacker can impersonate a server, but only on live connections. A broken signature does not let anyone read old traffic.

The good news is that hybrid key exchange, which combines a classical algorithm with a post-quantum one such as ML-KEM, covers both threats at once: an attacker has to break both halves. If either the quantum or the classical half holds, the session stays private.

## Step 1: inventory

We listed everything on the platform that uses cryptography, and checked what each component actually negotiates on the wire rather than what its documentation promises.

- **SSH** was already fine. Every host we tested negotiates a hybrid key exchange: the newer ones use ML-KEM with X25519, the older Debian and Ubuntu hosts use sntrup761 with X25519. Both are post-quantum hybrids.
- **HTTPS** was fine too. Our websites sit behind [Caddy](https://caddyserver.com/), which negotiates `X25519MLKEM768` by default.
- **Our Rust services** needed a closer look. Most use [rustls](https://github.com/rustls/rustls), which only offers ML-KEM with the aws-lc-rs backend, and some of our crates pulled in both backends. Reading the dependency trees and the library sources settled it: the gateways actually use OpenSSL 3.6 through reqwest, which leads with the hybrid group, and the [Saimiris](https://github.com/nxthdr/saimiris) agent offers it too. We confirmed each one with `openssl s_client` against the real endpoints.
- **WireGuard**, which carries our routing traffic between Amsterdam and Frankfurt, uses Curve25519 only. No post-quantum component at all.
- **Kafka** was the surprise, and gets its own section below.

## WireGuard: preshared keys

WireGuard's protocol is fixed: there is no post-quantum handshake to switch on. It does have an optional `PresharedKey` per peer, a symmetric secret that is mixed into the session keys. With it, an attacker who breaks Curve25519 still cannot derive the keys without the preshared secret, and symmetric keys are not threatened the same way. This is the mitigation the WireGuard authors recommend for post-quantum resistance.

We generated one key per tunnel, stored it in our Ansible Vault, and deployed both ends together. The tunnel came back immediately, and the BGP session riding on it reestablished in about 50 seconds.

While doing this we found that our WireGuard deployment playbook had been broken all along: its copy step referenced a field that does not exist, so it failed before deploying anything. Nobody had noticed because we rarely touch the tunnels. It is fixed now.

## The real finding: our probing pipeline was in cleartext

Our probing agents run on Vultr and talk to our [Redpanda](https://redpanda.com/) (Kafka) broker in Amsterdam: they receive the probes users submit, and send back millions of replies an hour. While tracing which traffic crossed which tunnel, we found that this traffic crossed neither. The agents reached the broker directly over the public internet, with `SASL_PLAINTEXT`. The password was protected by the SCRAM challenge, but the probes and their results crossed the internet in cleartext.

No post-quantum upgrade matters for a connection that is not encrypted in the first place. This became the priority of the day.

The fix had a few parts:

- **TLS support in Saimiris.** The agent only knew `PLAINTEXT` and `SASL_PLAINTEXT`. We added `SASL_SSL`, with an option to pin a certificate authority ([saimiris#86](https://github.com/nxthdr/saimiris/pull/86)). The change also removed the authentication code that had been copied five times.
- **A TLS listener on Redpanda, with a private CA.** Our usual path, Let's Encrypt through Caddy, does not work here: the broker's hostname points at the broker itself, so Caddy cannot answer the challenge for it. Since every client is ours, we created a private certificate authority and had the agents pin it. That turned out to be stricter than a public CA, since no other authority can vouch for our broker.
- **A gradual migration.** We opened the TLS listener next to the plaintext one, moved one agent first and watched it handle a full probing round, then moved the others after their running batch finished, so no measurement was cut short. Services on the same host as the broker moved to its internal listener. Only then did we close the plaintext port.

Redpanda ships with OpenSSL 3.5, and our agent images are built on Debian trixie, which also uses OpenSSL 3.5. So the new connections did not just get encrypted: they negotiate TLS 1.3 with `X25519MLKEM768`, a hybrid post-quantum key exchange. The probing pipeline went from no encryption to post-quantum encryption in one step.

## What we cannot fix (yet)

Some items on the list are not ours to change, or not changeable today:

- **Signatures.** Let's Encrypt does not issue post-quantum certificates yet, and OpenSSH has no post-quantum host keys. We will move when the ecosystem does. In the meantime, a broken signature only allows impersonation of live connections, not decryption of recorded traffic.
- **Firmware and hardware roots of trust**, the advisory's main focus, belong to our hosting providers and hardware vendors. Our part is keeping systems updated.
- **One external service** our gateways depend on only supports TLS 1.2 with classical key exchange. Only its operator can change that, and the credentials we send there can be rotated.
- **Strict CNSA 2.0** asks for ML-KEM-1024, while the hybrids deployed everywhere use ML-KEM-768. CNSA 2.0 is only mandatory for national security systems, so we treat it as a direction rather than a requirement.

## Things you find when you look

As in our [summer update](/blog/2026/09/summer-update/), looking closely surfaced problems unrelated to the original question. Besides the WireGuard playbook, the startup script that recreates Redpanda's access rules had been failing at every restart for a long time: a tool parsed an IPv6 address wrong, and the existing rules only survived because they had been created long before. A routine dependency update had also left our local Terraform setup out of sync, which blocked our config rendering. None of these were security holes, but each would have bitten us at a bad moment.

## Assisted operations

As in the previous seasons, this work was done with Claude in the loop: reading the advisory, building the inventory, testing endpoints, writing the changes, and running the deployments. Every production change went through a dry run first, and was gated on an explicit go-ahead. The tooling actually stopped one deployment until we confirmed it, which is how it should be. The canary-first rollout and the verification after each step (connections per port on the broker, replies per agent in ClickHouse) are habits we want to keep for every change, not just security ones.

## Takeaways

The advisory's advice is good advice for anyone, national security or not: inventory your cryptography, look at what it actually negotiates, and prioritize. For us the biggest risk was not a weak algorithm but a missing one. If you run infrastructure, the cheapest first step is to check what your own services negotiate on the wire.
