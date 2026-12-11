# 🏔️ Mass Image Downloader – Project Overview

![Chromium 93+](https://img.shields.io/badge/Chromium-93%2B-4285F4?logo=google-chrome&logoColor=white)
![Manifest V3](https://img.shields.io/badge/Manifest-V3-FF9800)
![GitHub Release](https://img.shields.io/github/v/release/del-Pacifico/Mass-Image-Downloader?display_name=tag)
![Brave QA Tested](https://img.shields.io/badge/Brave-QA%20Tested-FB542B?logo=brave&logoColor=white)
![Edge QA Tested](https://img.shields.io/badge/Edge-QA%20Tested-0078D7?logo=microsoftedge&logoColor=white)
![Opera QA Tested](https://img.shields.io/badge/Opera-QA%20Tested-FF1B2D?logo=opera&logoColor=white)
![Vivaldi QA Tested](https://img.shields.io/badge/Vivaldi-QA%20Tested-EF3939?logo=vivaldi&logoColor=white)
![License](https://img.shields.io/badge/license-MPL--2.0-green?style=flat-square)
![Status](https://img.shields.io/badge/status-active-brightgreen?style=flat-square)
![GitHub community standards](https://img.shields.io/badge/community%20standards-100%25-brightgreen?style=flat-square&logo=github)

<p align="center">
  <img src="assets/MID-The-Friendly-Hero.webp" alt="Mass Image Downloader preview" width="900">
</p>

**Mass Image Downloader** is a Chromium Manifest V3 extension for collecting and downloading images at scale from open tabs, single pages, and multi-page galleries while keeping results filtered, named, and reproducible.

---

## ✨ Features

- **Bulk image download** across open tabs.
- **Gallery extraction** for direct links, visual galleries, and web-linked gallery pages.
- **Format and dimension** filters for JPG/JPEG, PNG, WEBP, AVIF, and BMP.
- **Deterministic filename modes** using prefix, suffix, both, or timestamp.
- **One-click manual save** overlay for selective curation.
- **Image Inspector mode** with preview, metadata, navigation, and save controls.
- **Clipboard hotkeys** for dataset labeling.
- **Notifications**: User toast, badge states, debug levels, pacing, batching, and concurrency controls.

---

## 🏗️ Installation

- For detailed, step-by-step unpacked installation instructions (including OS-specific guides and developer mode setup), please refer to our [Quick Start Guide](docs/quick-start.md).

- *Even more detailed?* For the long-form unpacked installation notes, see the [Extended Project Overview](docs/project-overview-extended.md#-installation-developer-mode--unpacked).

---

## Quick Start

**New here?** Start with our [Quick Start Guide](docs/quick-start.md) for a step-by-step walkthrough designed for `first-time users`.

1. Pin the extension icon.
2. Open the popup and choose a download mode.
3. Configure formats, size filters, naming, pacing, and gallery limits from the Options page.
4. Run the workflow from the popup or with the configured keyboard shortcuts.

> ⚠️ *Before running*, disable your browser's **"Ask where to save each file before downloading"** prompt so bulk and gallery downloads proceed without interruption.

---

## ✅ Validation

Contributors can run local compliance checks before opening a pull request:

```bash
npm run check
npm test
```

These commands validate the extension manifest, declared paths, version alignment, command limits, required permissions, and JavaScript syntax.

---

## 📑 Documentation

Explore the complete documentation set, organized by audience and use case. From quick-start walkthroughs to deep technical references, each document serves a distinct purpose and avoids overlap.

- [Documentation Hub](docs/README.md) - entry point for all manuals.
  - `Quick Start Guide` - step-by-step guide for first-time, non-technical users.
  - `User Manual` - basic usage and workflows.
  - `Configuration Guides` - scenario-based setup.
  - `Technical Manual` - internal behavior and execution flow.
  - `Advanced Manual` - design rationale, trade-offs, and edge cases.
  - `Extended Project Overview` - the *previous long-form README* preserved as a reference, including Release Highlights.
  - `Hotkeys Policy` - official shortcut policy.
  - `Release Roadmap` - planned releases, release-train sequencing, and contribution alignment.
  - `Architecture Decision Records (ADR)` - Technical decisions and their rationale (e.g., permission model, security mitigations).

---

## 📋 Requirements

Before installing and running **Mass Image Downloader**, ensure your environment meets the following baseline criteria. Compatibility and QA coverage vary across Chromium-based browsers.

- Manifest version: `3`.
- Minimum Chromium version: `93` (declared in `manifest.json`).

### Browser Compatibility

| Browser | Support Policy |
| --- | --- |
| Brave | Primary QA browser — fully supported and tested |
| Microsoft Edge | Supported and QA-tested |
| Opera | Supported and QA-tested |
| Vivaldi | Supported and QA-tested |
| Google Chrome | May work, but **not QA-tested**. Use at your own risk. Issues specific to Chrome will not be accepted. |
| Firefox | Out of scope (built for Manifest V3 Chromium APIs) |

**Notes on Google Chrome:**

- The extension is expected to function on Chrome, but it has **not been validated** by our QA process.
- Usage on Chrome is **entirely at the user's own risk** and falls outside our support scope.
- Bug reports or feature requests specific to Chrome behavior will **not be accepted** as Issues or Discussions.
- Contributors are free to **fork the repository** and develop a Chrome-validated variant independently.

- Browser-level shortcut conflicts or restrictions may require manual configuration (MS Edge and Opera).

> **🧪 QA Validation — Tested on real sites.**
>
> **Mass Image Downloader** is QA-validated across popular platforms including Amazon, MercadoLibre, Reddit, X (Twitter), Unsplash, Pexels, DeviantArt, Behance, and Wikimedia Commons. Each release is tested against live pages with real-world challenges like lazy loading, zoom overlays, wrapped CDN URLs, and responsive lightboxes. See the full [Site Compatibility list](docs/project-overview-extended.md#-real-world-site-compatibility-qa-validated) for details.

---

## 🏷️ Version

The current public version is shown by the GitHub Release badge above.
For source-level validation, check:

- the latest GitHub tag/release
- the root `VERSION` file
- `manifest.json`

See [CHANGELOG.md](CHANGELOG.md) for release history.

---

## 🏛️ Project Philosophy

**Mass Image Downloader** is built on a set of core principles: reliability, user control, performance, security, quality, privacy and open collaboration.

These values guide every decision – from code architecture to user feedback design. 
For a deeper dive, see the full **[Project Philosophy](docs/philosophy.md)** document.

---

## 🫵🏼 Contributing

Contributions follow a structured release path to ensure stability, code quality, and traceability.

```mermaid
flowchart TD
    A[Local: Create feature/chore branch] --> B[Implement changes]
    B --> C{Unit test: Run local validation\nnpm run check && npm test}
    C -->|Fails| B
    C -->|Passes| D[Open Pull Request to dev]
    D --> E{Automated CI &\nManual QA Review}
    E -->|Changes requested| D
    E -->|Approved| F[Merge to main]
    F --> G[Tag & Release]
```

All issues, pull requests, and discussions should use the repository's descriptive label taxonomy so planning, review, and release work stay traceable.
See [CONTRIBUTING.md](CONTRIBUTING.md), [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md), and [SECURITY.md](SECURITY.md).

---

## 🆘 Support the Project

If **Mass Image Downloader** helps your workflow, consider starring the repository, opening focused issues, sharing reproducible test cases, or contributing documentation and fixes through the standard branch flow.

Responsible feedback is especially useful for gallery `edge cases`, `browser compatibility` checks, and `real-world` configuration scenarios.

---

## 😌 Acknowledgements

Thank you for using **Mass Image Downloader** and supporting a `focused`, `privacy-friendly` tool for collecting images with `predictable`, `browser-native` workflows.

Built for `power users`, `researchers`, `curators`, `QA teams`, `dataset builders`, and `automation workflows` that need controlled output without external services, *tracking*, or `unnecessary complexity`.

Made with ❤️ by **Del-Pacifico**.

---

## ⚖️ License

**Mass Image Downloader** is licensed under the [Mozilla Public License 2.0](LICENSE).

---

<!-- Badges (Footer) -->
![Star this project](https://img.shields.io/github/stars/del-Pacifico/Mass-Image-Downloader?style=flat-square&logo=github)
![Made with JavaScript](https://img.shields.io/badge/Made%20with-JavaScript-yellow?style=flat-square&logo=javascript)
![No Tracking](https://img.shields.io/badge/Privacy-No%20tracking-blueviolet?style=flat-square&logo=shield)
![Lightweight](https://img.shields.io/badge/Built-lightweight-lightgrey?style=flat-square)
![Modular Design](https://img.shields.io/badge/Architecture-Modular-informational?style=flat-square)
![ES Modules](https://img.shields.io/badge/ESM-Enabled-success?style=flat-square&logo=javascript)
![Open Source](https://img.shields.io/badge/Open%20Source-Yes-brightgreen?style=flat-square&logo=github)
![Contributions welcome](https://img.shields.io/badge/contributions-welcome-brightgreen?style=flat-square)
![Modular Coding](https://img.shields.io/badge/Code-Modular-blue?style=flat-square)
![Made with ❤️ by Del-Pacifico](https://img.shields.io/badge/Made%20with-%E2%9D%A4%EF%B8%8F%20by%20Del--Pacifico-orange?style=flat-square)
