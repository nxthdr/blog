---
title: "caracat joins nxthdr"
date: "2026-11-30"
authors:
- name: Matthieu Gouel
  link: https://github.com/matthieugouel
  image: https://github.com/matthieugouel.png
tags:
- organization
- probing
---

[caracat](https://github.com/nxthdr/caracat), the Rust probing library at the heart of our probing platform, now lives in the nxthdr GitHub organization, next to the projects that depend on it. [June](https://github.com/junekiwi), who wrote caracat and is part of nxthdr, moved the repository from her personal account.

<!--more-->

## What is caracat?

caracat (always in lowercase) is a Rust port of [caracal](https://github.com/dioptra-io/caracal), the high-speed stateless prober developed within the [Dioptra](https://dioptra.io) team (we talked about their work in [an earlier post](/blog/2025/06/dioptra-presentation/)). It sends ICMP and UDP probes at high rates, matches the replies, and works with both IPv4 and IPv6. The crate also ships example binaries, including a simple `traceroute` and an implementation of [yarrp](https://github.com/cmand/yarrp).

caracat started in 2023, with the goal of getting a saner build system than the C++ version to make the project easier to maintain. [Saimiris](https://github.com/nxthdr/saimiris) agents use caracat to send the probes our users submit, and [prowl](https://github.com/nxthdr/prowl) generates probes in the caracat format. In other words, every probe sent from the nxthdr platform goes through caracat.

## Why move it?

When we built Saimiris in early 2025, we needed a couple of changes in caracat, such as choosing the IPv4 or IPv6 source address on the sender and exposing the probe source address in the replies, and we sent them upstream. With caracat living in a personal account, it sat a bit apart from the rest of the platform even though nxthdr depends on it so directly. Having the repository in the organization means we can maintain it with the same tooling as our other Rust projects: shared CI workflows, [Renovate](https://docs.renovatebot.com/) for dependency updates, and crate releases published to [crates.io](https://crates.io/crates/caracat) from CI with Trusted Publishing.

Nothing changes for users of the crate: it keeps the same name on crates.io, and GitHub redirects the old repository URL. Starting with [v2.0.0](https://github.com/nxthdr/caracat/releases/tag/v2.0.0), caracat is maintained by nxthdr.

## Thank you

caracat is a clean, well-designed piece of software, and it saved us a lot of work when we built the probing pipeline. Thank you June for writing it in the first place, and for bringing it home to nxthdr.

If you use caracat or would like to contribute, issues and pull requests are open on [GitHub](https://github.com/nxthdr/caracat).
