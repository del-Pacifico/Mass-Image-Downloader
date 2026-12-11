# 🏔️ Mass Image Downloader – Project Philosophy

**Mass Image Downloader** is more than a tool for downloading images. It is a *well‑structured software engineering project* guided by a clear set of principles that shape every line of code, every design decision, and every contribution.

---

## 🎯 Core Mission

> *"If the image is loaded in your browser, **Mass Image Downloader** can find it, filter it, and save it — at the highest resolution the site exposes."*

This core mission is grounded in rigorous, real-world QA validation. To maintain transparency and set clear expectations, here is what the extension is designed to do, and what it intentionally avoids.

---

## ✅ What Mass Image Downloader Does

- 🎯 **Prioritizes maximum resolution:** Actively seeks high-resolution assets (e.g., `-OO.webp`, `:large`, `:orig`, or `srcset` variants) over cached thumbnails when the site exposes them.
- 🧩 **Adapts to complex DOMs:** Handles lazy loading, carousels, zoom overlays, responsive `<figure>` wrappers, and nested layout containers gracefully.
- ⚖️ **Respects user constraints:** Strictly enforces configured size, format, pacing, naming, and grouping rules before any download occurs.
- 🛡️ **Ensures privacy and locality:** All processing, filtering, and downloading happen locally in your browser. No telemetry, no external servers, no data collection.
- 📊 **Groups and filters intelligently:** Path-similarity grouping, smart and fallback grouping, and multi-factor scoring reduce duplicates and filter out ads and irrelevant candidates.
- 🔄 **Supports multiple extraction flows:** Bulk Image Download, Galleries (with direct links), Galleries (without links), Web-linked Galleries, One-click Download Icon, and Image Inspector Mode — each adapted to different page structures.
- 📝 **Produces deterministic outputs:** Filename modes (prefix, suffix, both, timestamp) and sanitized folder paths keep datasets reproducible and auditable.
- 🧭 **Provides clear feedback:** Badge states (green/yellow/blue), toast notifications prefixed with `MID:`, and four-level debug logging (0–3) make every flow traceable.

---

## ❌ What Mass Image Downloader Doesn't Do

- 🔒 **Bypass security or DRM:** It cannot download images behind `active paywalls`, `encrypted media streams`, or strict `CORS` blocks that the browser itself rejects.
- ⬆️ **Upscale or invent images:** It only extracts what the website's DOM actually provides; it cannot magically enhance low-resolution assets or fabricate higher-resolution versions.
- 🛰️ **Track or collect data:** Zero telemetry, zero hidden background activities, and no data transmission to MID servers. Your browsing data never leaves your machine. 

> *(Note: If your browser's native sync is enabled, your extension preferences may be replicated across your devices via the browser vendor's infrastructure, but MID itself never initiates external transmissions.)*

- 👦🏻 **Override user intent:** The extension acts as a precise assistant, not an autonomous agent. Every flow requires an explicit user trigger (hotkey, popup, or inspector action).
- 🌐 **Send data to external servers:** All configuration is managed via the browser's native storage APIs; no analytics, no crash reporting, no third-party endpoints.
- ✏️ **Modify original site content:** It only injects lightweight overlays (save icon, inspector panel) for user interaction; it never alters the page's underlying content or behavior.
- ⛔ **Operate on restricted pages:** It does not run on `chrome://`, `edge://`, `about:blank`, or other browser-internal pages, respecting Chromium's security boundaries.

---

## 🎯 Core Principles

1. **Reliability Above All**
   The extension is built to keep working even under adverse conditions:
   - Automatic recovery after extension reloads (configuration rehydration, toast reinjection from the background).
   - Explicit handling of invalidated context errors in Manifest V3.
   - Retry with backoff for script injection into frames that are not ready yet.
   - No assumption that page content or browser state is stable – continuous validation.

2. **Granular User Control**
   The user is at the centre of the experience:
   - Dozens of configurable options: image formats, naming modes, download limits, gallery grouping, similarity thresholds, etc.
   - Multiple extraction flows adapted to different page types (bulk, visual, linked, web-linked).
   - Clear visual feedback (toasts) with the option to disable it if preferred.

3. **Performance and Efficiency**
   The extension is optimised not to overload the browser:
   - Concurrency control for downloads and tab opening.
   - Early filtering of small images (HEAD requests).
   - Configuration caching to avoid unnecessary storage access.
   - Rate limiting for gallery processing to prevent blocking.

4. **Security and Privacy**
   Browser limits and minimal permissions are respected:
   - No code injection into restricted pages (`chrome://`, `edge://`, `about:blank`).
   - URL normalisation to remove tracking parameters (when allowed).
   - No storage of sensitive user data.
   - Logs do not expose private information.
   - For the technical rationale behind our permission model, see [ADR 001](adr/001-permissions-and-content-scripts.md).

5. **Transparency and Debuggability**
   Development and operation are traceable:
   - Four‑level logging system (0–3) for easy diagnosis.
   - Clear, professional, and actionable user messages (prefixed with `MID:`).
   - Automated validation (`npm run check`, `npm test`) and detailed contribution guidelines.

6. **Quality and Maintainability**
   The code is designed to last and evolve:
   - Strict modularity (1 file = 1 responsibility).
   - Consistent coding standards (JSDoc, emoji‑based logs, naming conventions).
   - Controlled branch flow (`feature/chore → dev → main → tag`).
   - Automated tests and compliance checks.
   - Exhaustive documentation and contribution guides.

7. **Open Collaboration and Ethics**
   Community participation is actively encouraged:
   - Transparent use of AI tools (Copilot, ChatGPT, etc.) with explicit declaration.
   - Clear policies for bugs, features, investigations, and edge cases.
   - Rigorous labelling system to prioritise and classify work.
   - Peer review and codeowners.

---

## ✍🏻 In Summary

**Mass Image Downloader** is not just a tool – it is a *project that values robustness, user control, performance, security, quality, and community*.

Every feature, from handling complex responsive layouts to parsing extended URL suffixes, is rigorously QA-validated against real-world sites to ensure the extension consistently delivers on its core mission. Every contribution, big or small, helps maintain these principles and improve the experience for everyone.

> *"Build something reliable, give users the control they need, and keep the code clean and collaborative."* – That is the spirit of **Mass Image Downloader**.
