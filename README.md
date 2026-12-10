**English** · [简体中文](README.zh-CN.md) · [Türkçe](docs/tr/README.md)

# DevMask 📱

<img src="docs/logo.png" width="96" alt="DevMask logo">

**One app, one identity.** Per-package model, Build fingerprint, system properties and DPI — and each app can egress through its own proxy, authenticated residential ones included.

[![Release](https://img.shields.io/github/v/release/uamind/DevMask?logo=github)](https://github.com/uamind/DevMask/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/uamind/DevMask/total?logo=github&logoColor=green)](https://github.com/uamind/DevMask/releases)
[![Stars](https://img.shields.io/github/stars/uamind/DevMask?logo=github&color=yellow)](https://github.com/uamind/DevMask/stargazers)
[![License](https://img.shields.io/github/license/uamind/DevMask)](LICENSE)
[![Language](https://img.shields.io/badge/language-Rust-orange?logo=rust)](https://www.rust-lang.org/)
[![Platform](https://img.shields.io/badge/platform-Android%2012%2B-3ddc84?logo=android&logoColor=white)](#known-limits)

> v0.0.1 is the first DevMask release; versioning restarts from zero. History: [CHANGELOG](docs/CHANGELOG.md).

DevMask is an **independently maintained project**, not a mirror or fork of the upstream repository. Early versions were built on [Device Faker](https://github.com/Seyud/device_faker); the configuration model and Zygisk injection approach originate there. Thanks to Seyud and the community — the original copyright and license notices remain in [NOTICES](NOTICES) and in every source file header.

## Official sources

| Purpose | URL |
| --- | --- |
| Repository | [uamind/DevMask](https://github.com/uamind/DevMask) |
| Downloads / updates | [Releases](https://github.com/uamind/DevMask/releases/latest) · [Update.json](Update.json) |
| Device template repo (maintained by us) | [GitHub](https://github.com/uamind/devmask-config) · [Gitee mirror](https://gitee.com/cutebabylab/devmask-config) |
| Documentation site | [uamind.github.io/DevMask](https://uamind.github.io/DevMask/) |
| Issues | [uamind/DevMask/issues](https://github.com/uamind/DevMask/issues) |

## What it solves

Ten apps on one phone can be linked through model, Build fingerprint, properties and DPI; switch devices and they still share one home IP. DevMask splits the problem:

- **Device layer** — per-package spoofing of model and system properties; apps without config still read the real values
- **Network layer** — device-wide or per-app egress proxy; authenticated proxies are filled in by an on-device relay
- **Fleet layer** — a Relay aggregates many devices, applies one model in bulk, and exposes a single API for AI agents

## Capabilities

| Area | Details |
| --- | --- |
| Model / templates | manufacturer, brand, model, device, product, board, SoC, fingerprint, build id, and more; apply as templates to many packages |
| System properties | property-family expansion (including ro.product partition copies), custom-property allow list, `__DELETE__` / `__EMPTY__` semantics |
| Version spoofing | Android version, SDK, security patch, Build.DISPLAY, incremental |
| DPI | per-app display density (120–640) |
| Per-app egress | HTTP or SOCKS5 proxy per package without affecting other apps |
| Authenticated relay | credentials filled by an on-device relay; HTTP Basic and SOCKS5 (RFC 1929) |
| Device egress | device-wide HTTP proxy through system settings |
| Fleet tooling | Manager proxy pool, bindings, job dispatch, per-device results, exit-IP checks, audit |
| Observability | status / overview / templates / app matrix / egress probe / audit log |

## Entry points

1. **Device WebUI** — open it from your root manager, configure templates and apps, enable external access for LAN use
2. **Manager / Relay** — manage every device from one place: unified models, proxy pool, bulk apply
3. **AI / scripts** — device `/api/v1` and manager `/relay/api/v1`, both HTTP + Bearer; see [API](docs/API.md) and [manager API](manager/docs/API.md)

## Quick start

1. Install the module (requires a Zygisk implementation such as ZygiskNext; the built-in Magisk Zygisk is not supported)
2. Open the WebUI and create a model template (or apply one from the [online template library](https://github.com/uamind/devmask-config)), or edit fields for a single app
3. Bind the template to a package and restart that app
4. For egress, open the "Network" tab and configure a proxy; authenticated proxies go through the on-device relay automatically
5. For many devices, start the Manager, add devices (base URL + device token), then use the proxy pool and bulk apply

Config lives at `/data/adb/devmask/config/config.toml` — see [CONFIG](docs/CONFIG.md) and [SERVER](docs/SERVER.md).

## Known limits

- Authenticated proxies require the on-device relay (built in since v0.0.1); device-level egress supports HTTP only, not SOCKS5
- App-level injection covers the Java networking stack only; native and WebView traffic is unaffected, and configured apps keep the module code pages mapped
- Spoofed properties live in a per-process copy (strict copy-on-write): a `fork`/`exec`ed child such as `getprop`, or native code reading `/data/.../build.prop` directly, still sees the real device
- Strict uid attribution is still pending (kernel owner match plus rate-limited re-checks today)
- Validated on Pixel 9 / Android 17 / KernelSU and Redmi 2510DRK44C / Android 16 / KernelSU Next + ZygiskNext 1.5.3; other devices need their own verification

## Star history

<a href="https://star-history.com/#uamind/DevMask&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=uamind/DevMask&type=Date&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=uamind/DevMask&type=Date" />
    <img alt="Star history of uamind/DevMask" src="https://api.star-history.com/svg?repos=uamind/DevMask&type=Date" />
  </picture>
</a>

## Docs

- [Configuration](docs/CONFIG.md) · [Service & API](docs/SERVER.md) · [API contract](docs/API.md)
- Egress: [proxy plan](docs/plans/proxy-support-plan.md) · [authenticated proxy](docs/plans/authenticated-proxy-plan.md) · [relay contract](docs/plans/relay-contract.md)
- Manager: [API](manager/docs/API.md) · [Architecture](manager/docs/ARCH.md) · [Runbook](manager/docs/RUN.md)
- Project migration and branding: [repo-migration.md](docs/plans/repo-migration.md) (repository / template source / release channel)

## Credits

Early versions of DevMask were built on [Device Faker](https://github.com/Seyud/device_faker) by Seyud; the configuration model and Zygisk injection approach originate there. Thanks to Seyud and the community for that foundation. The repository is now maintained independently by the DevMask team, with the WebUI, egress and fleet management rebuilt on top. Zygisk-ecosystem references are listed on the [documentation site](https://uamind.github.io/DevMask/en/guide/#acknowledgments).

Original copyright and license notices are preserved in [NOTICES](NOTICES) and in every source file header.

## License

GPL-3.0-or-later. Redistributions must keep the SPDX identifiers, copyright lines and license notices, and provide the complete corresponding source.
