# ovos-skill-browser

![status](https://img.shields.io/badge/status-archived-lightgrey)

<img src="logo.png" width="96" height="96" alt="OpenVoiceOS logo">

> ⚰️ **Archived — replaced by a different plan.** A standalone web app was the original idea
> for browsing and installing OVOS skills. It's been replaced by managing skills as **config
> subentries** directly inside [ha-ovos-integration](https://github.com/andlo/ha-ovos-integration)
> (one place, same as everything else in HA), backed by a small install API in
> [haos-ovos-skills](https://github.com/andlo/haos-ovos-skills). See that repo's
> `DEVELOPER.md` for the current plan. Nothing here was ever built beyond scaffolding.

A self-hosted, web-based browser for OpenVoiceOS skills — fork of
[OpenVoiceOS/OVOS-skills-store](https://github.com/OpenVoiceOS/OVOS-skills-store), which is
explicitly designed to be forked into your own marketplace. Displays skill metadata (icon,
description, example phrases, tags) from the community `skills.json` feed, with an "Install
Skill" button per skill.

Runs outside HAOS — e.g. on the same host as your OVOS stack (Proxmox, a VM, or bare Docker).
Not a Supervisor add-on; see [haos-ovos-addons](https://github.com/andlo/haos-ovos-addons) for
what actually installs on HAOS itself.

## Open question (investigate before building)

Does the "Install Skill" button already talk to a live `ovos-core` instance, or does it only
support GGWave audio transfer for network-less devices? If a bridge to `ovos_skill_manager`
(OSM) is needed to connect it to a real instance, that bridge is the actual scope of this repo.

## Related repos
- [ha-ovos-integration](https://github.com/andlo/ha-ovos-integration) — HA integration for shared config & per-skill settings

- [haos-ovos-addons](https://github.com/andlo/haos-ovos-addons) — HAOS Supervisor add-ons (Wyoming bridges, persona, skill config)
- [haos-ovos-skills](https://github.com/andlo/haos-ovos-skills) — deferred: skills inside a single HAOS container

## About

Part of the **HA-OVOS** project: making it easy for a Home Assistant OS user to discover and
use OpenVoiceOS, through interfaces that feel native to HAOS. This repo is the web-based skill
browser — see [haos-ovos-addons](https://github.com/andlo/haos-ovos-addons) for the actual
Supervisor add-ons and the project's `DEVELOPER.md`.

## License

![license](https://img.shields.io/badge/license-Apache--2.0-blue)

Licensed under the [Apache License 2.0](LICENSE), matching OpenVoiceOS's own project license.

The OpenVoiceOS logo is used with attribution to the [OpenVoiceOS project](https://openvoiceos.org); this project is not officially affiliated with or endorsed by OpenVoiceOS.
Note: this repo is a fork of `OpenVoiceOS/OVOS-skills-store`, itself Apache-2.0 licensed.
