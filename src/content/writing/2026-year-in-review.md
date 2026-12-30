---
title: "2026 - a year in review"
description: "Part one of a series on Nostrc, vibe-coding, and finding out where the machines break"
date: "2026-12-30"
tags: ["nostr", "GNOME", "vibe-coding", "llm", "2026", "agents", "Nostr4", "Budabit"]
heroImage: "/images/exec-a6c60784-3b24-4283-bf19-018c67b13116.png"
ogImage: "/og-images/exec-a6c60784-3b24-4283-bf19-018c67b13116.png"
---

I shipped more software in 2026 than in any year of my life, and most of it happened after dinner. The eight biggest repos in my projects folder picked up about 14,000 commits under my name this year. Roughly thirty more got at least a few.

Some of that is me typing. A lot of it is me directing a fleet of AI agents that I also built, running on infrastructure I also built, reviewed by a code reviewer I also built. That recursion is the real story of the year, so this post follows it from the bottom up: the protocol library, the apps on top of it, the agents, and the machinery that lets the agents ship.

Almost everything here is alpha. I am going to brag about it anyway.

## nostrc grew up and started shipping apps

[nostrc](https://github.com/chebizarro/nostrc) is my C implementation of Nostr, built to be portable enough for IoT and native enough for the GNOME desktop. It took about 5,900 of my commits this year and now carries 54 NIP implementations. More importantly, it stopped being only a library. I wrote up how that work started, and where the machines broke, in [Before the Swarm](https://www.chrisdaley.biz/writing/01-before-the-swarm).

- **Groundhog** is a privacy-first messenger for GNOME: NIP-17 direct messages, NIP-29 relay groups, Marmot (MLS) encrypted groups, and one-to-one voice and video calls. It went from 0.12 to 0.15 alphas between October and Christmas Day, and installs on Linux with one line.
- **Grotto** is the local signer that ships with it. Your keys stay in Grotto; apps ask it to sign.
- **Signet** is a NIP-46 bunker for agent fleets, where many agents each need a Nostr identity and none of them should ever hold a raw private key. It reached 0.10 release candidates in December.
- **fipsd** is a C port of the FIPS encrypted mesh, tagged 0.1.0 in November. It is the transport under metadesk, below.
- **libmarmot** is a pure C implementation of the Marmot protocol, MLS (RFC 9420) over Nostr. Writing MLS in C is the kind of thing you only do if nobody stops you.
- **GNostr**, a GTK 4 Nostr client, got its first preview tag in August.

There is also nostr-homed in there, a roaming home directory and login stack (NSS, PAM, FUSE) backed by Nostr and Blossom. I reviewed it end to end this year and found about 38 bugs, which is its own kind of brag.

## Agents that live on Nostr

**[Metiq](https://github.com/chebizarro/swarmstr)** is a Nostr-native AI agent runtime: a full Go port of OpenClaw where any device running `metiqd` is addressable by its pubkey. No pairing servers, no fixed IPs. Agents take tasks over NIP-17 DMs, and it ships with 23 channel extensions and native support for more than a dozen model providers. It started in March and hit its thirteenth alpha two days after Christmas, with about 1,100 commits in December alone.

![Through the looking glass](/images/exec-81620578-86e7-441d-94e3-72f1e691bd11.png)

**[metadesk](https://github.com/chebizarro/metadesk)** is remote desktop for both agents and humans, over the FIPS mesh, with Nostr keypairs as identity and no central authority. Humans get H.264 video. Agents get the platform’s native accessibility tree over MCP, so they read UI elements and act on them by ID instead of squinting at pixels. Both can be connected to the same host at once. The macOS build encodes and decodes in about 9.6 ms. First commit in April, six alphas by December, with packages for Debian, Ubuntu, Fedora, macOS and Windows on ARM.

Around those two:

- **openclaw-nostr** makes Nostr a full channel for OpenClaw agents: encrypted DMs, public notes, identity resolution, and 20-plus NIPs.
- **Interlocutor** lets me DM a coding agent. It bridges NIP-17 messages to RepoPrompt, so I can kick off work from a Nostr client on my phone.
- **Astillero** is a Go workspace and context-curation service with Nostr auth, MCP tools and a relay-native SvelteKit front end. It began in late August and has about 900 commits.

The idea underneath all of it is the one I argued in [Agents that keep their promises](https://www.chrisdaley.biz/writing/agents-that-keep-their-promises): memory makes an agent smarter, but commitments give it character.

## A software factory with no central server

![Ahoy there!](/images/exec-dd60bc50-6e94-4d6f-975a-a059f218bba9.png)

If agents are going to write code, something has to host it, review it, build it and deploy it. I did not want that something to be a company. So this year I built the whole loop on Nostr.

1. **Host.** [grasp-bridge](https://github.com/chebizarro/grasp-gitea) sits beside a Gitea server and connects it to Nostr. It provisions repos from NIP-34 announcements and only accepts a push that matches the latest signed repository state. Most of my repos now have `nostr://` remotes.
2. **Review.** [Drydock](https://github.com/chebizarro/drydock) listens for patches and pull requests on relays, reviews them with local LLMs, and publishes structured review comments back as Nostr events. Four releases in its first six months.
3. **Track.** [Manifest](https://github.com/chebizarro/nostrig) projects NIP-34 issues, patches and pull requests into a local work queue that agents can read.
4. **Deploy.** [Bahia](https://github.com/chebizarro/bahia) is a deployment and runtime control plane whose state lives on relays as signed events. It registers builds, holds desired state for every service, runs deployments and rollbacks on Docker, Compose, Kubernetes or Podman, and watches for drift. It was my second-biggest project of the year at about 2,800 commits, starting from nothing in April.

Under all of it sits the Cascadia Protocol: one repo of specs and CUE schemas that generates the [Go bindings](https://git.sharegap.net/cascadia/cascadia-go) every service uses, so no repo defines an event kind by hand. And under that sits the iron. I started the year running my own inference stack on two P40s, cards old enough to have opinions. I am ending it with those plus a brand new RTX 6000 Blackwell, serving open-weight models so the review bot does not run up an API bill. You may have noticed a nautical theme in the project names: Bahia, Drydock, Astillero, Chartroom. Unfortunately the accountant says I can’t write off a yacht, so a new GPU it is. The reasoning and the costs are in [Running the frontier at home](https://www.chrisdaley.biz/writing/running-the-frontier-at-home).

## The day job

By day I work at Feanix Biotechnologies, where we build Autopilot, AI-native breeding management software for dairy farms. The company tripled in size this year, and my job changed with it: I moved up from engineering to take on AI Enablement for the whole company. I went from wrangling my own agents to wrangling an entire startup’s.

In practice that meant building the internal tooling agents need to be useful, including MCP servers and a memory substrate. It also meant sitting with people who are not engineers while they wrote their first skills. Several of those skills have since graduated into pipelines, which is the part I am proudest of. Building things yourself is fun. Watching someone else’s first skill go into production is better.

## Side quests

| Project | What it is |
| --- | --- |
| [NostrQL](https://gitlab.com/chebizarro/nostrql) | GraphQL over Nostr relay events, with a runtime NIP registry supplying the types |
| Chartroom | Reference-corpus service: deterministic ingestion and provenance-aware retrieval for agents |
| Cartographer | Surveys a codebase and writes its wiki, with provenance back to files and commits |
| Mnemonic | Turns operational history into replayable episodes, lessons and reviewable doctrine |
| [OwnAuth](https://git.sharegap.net/cascadia/OwnAuth) | A Nostr-backed Okta replacement: OIDC, SAML, SCIM and FROSTR threshold signing |
| [Keyfob](https://github.com/chebizarro/Keyfob) | A local Nostr signer for iOS and macOS, in Swift |
| [Loom Worker](https://git.sharegap.net/cascadia/loom-worker) | Sell compute for sats over Nostr |
| [nostr-bench](https://github.com/chebizarro/nostr-bench) | A harness for comparing open-weight models on a protocol they did not memorize, written up in [Bring your own protocol](https://www.chrisdaley.biz/writing/bring-your-own-protocol) |

## Budabit

Not everything this year was a solo effort with a supporting cast of agents. [Budabit](https://budabit.club) is a Nostr community for builders in freedom tech, with code collaboration built into the same place people talk, so issues, patches and reviews are tied to your keys and not to a platform. I work on [nostr-git](https://github.com/chebizarro/nostr-git), the NIP-34 library underneath it, and a good share of this year’s spec for distributing build dependencies over Nostr was worked out with the Budabit crowd.

Thanks are owed to [Pleb5](https://budabit.club/people/npub16p8v7varqwjes5hak6q7mz6pygqm4pwc6gve4mrned3xs8tz42gq7kfhdw), whose support and enthusiasm kept a lot of this moving. He also runs regular dev days, and they are the best place I know to see what is actually happening in sovereign tech: people showing working software, not slides. If any of this post made you curious, go to one. The [next one](https://budabit.club/c/naddr1qvzqqqramcpzqz5wewjgdrqnu85ye3wttrqzc87s3qxeuk3955zsa6t2mzskd47gqyv8wumn8ghj7un9d3shjtnzw4jxzcnfwshxxmr4vgqyqvrp8pjkxcnpxsurvwrrxyek2vt98q6xxce4vd3r2wrrxqexxvtxvscrswpsvsuk2dtpxg6kzdfsx5cx2efexeskgwrpxymrvephvvuqvnlda2/calendar/7dfc2af47afb535d8ac57667b02363f2586b2b2aa523b96ebe1de23ebbde4faa#7444326336308715) is a little over a week away, hope to see you there.

## Advising Nostr4

This year I also started advising [Nostr4](https://nostr4.social/), a public benefit corporation chartered to expand user-governed services on open protocols. They build non-custodial infrastructure, so a social app can run recommendations and onboarding without holding anyone’s account or data. After a year of building Nostr tooling mostly for myself and my agents, it is good to help [a team](https://nostr4.social/about/) whose whole job is getting the protocol into other people’s products.

## Next year

The honest summary of 2026 is a lot of alphas. The goal for 2027 is fewer Greek letters.

One piece is already in place: a spec for distributing build dependencies over Nostr, with Blossom for storage, signed attestations for binaries, and support for CMake, Meson, Cargo and npm. The next step is making it the output of my code factory: a fully automated pipeline from idea to binary and back again.

If any of this is useful to you, the code is out there. Break it and tell me how.
