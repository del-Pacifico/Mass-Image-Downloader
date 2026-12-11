<!--
This Source Code Form is subject to the terms of the Mozilla Public License, v. 2.0.
If a copy of the MPL was not distributed with this file, You can obtain one at https://mozilla.org/MPL/2.0/

Original Author: Sergio Palma Hidalgo
Project URL: https://github.com/del-Pacifico/Mass-Image-Downloader
Copyright (c) 2025 Sergio Palma Hidalgo
All rights reserved.
001-justification-of-broad-permissions.md - Mass Image Downloader
-->

# 🏔️ Mass Image Downloader - ADR 001: Justification of Broad Permissions and Content Script Security

**Status:** Accepted
**Date:** 2026-12-12
**Deciders:** @sergiopalmah, @agentsmid

## 🧾 Context

**Mass Image Downloader** (MID) requires the execution of content scripts (`clipboardHotkeys.js`, `settingsPeek.js`, `imageInspector.js`) across all web pages (`<all_urls>`). 

Broad permissions trigger security warnings in browser extension stores and increase the theoretical attack surface. However, the core value proposition of MID relies on global, context-aware user interactions that cannot be reliably achieved with on-demand permissions like `activeTab`.

## ⚔️ Decision

We will maintain the `<all_urls>` host permission and persistent content script injection. To mitigate the associated security and privacy risks, we enforce a strict set of architectural constraints detailed in the "Security Mitigations" section.

### Why `activeTab` or on-demand injection was rejected

1. **Global Hotkeys:** Features like the Image Inspector (`Ctrl+Shift+M`) and Settings Peek (`Alt+Shift+S`) must be triggerable from any tab without requiring the user to first click the extension icon. `activeTab` only grants permissions *after* the icon is clicked.
2. **Clipboard API Context:** The Clipboard API (`navigator.clipboard.readText()`) requires a secure, focused document context. Injecting scripts on demand breaks the seamless workflow of assigning prefixes/suffixes via `Ctrl+Shift+P/S`.
3. **DOM Inspection Reliability:** The Image Inspector relies on continuous `mouseover` and `pointer` events to resolve image wrappers and bounding boxes. Delayed injection causes race conditions and missed hover states on complex SPAs.

## Security Mitigations

To minimize the risk of Cross-Site Scripting (XSS) and data leakage while operating under `<all_urls>`, the following rules are strictly enforced in all content scripts:

1. **Isolated Worlds:** Content scripts run in the Chrome Extension isolated world. They have DOM access but cannot read or write the page's JavaScript variables, and vice versa.
2. **Zero `innerHTML` Usage:** All dynamic text from the page (e.g., `img.alt`, `img.title`, clipboard text) is injected exclusively using `textContent` or `setAttribute`. This prevents HTML/Script injection even if a malicious site crafts deceptive attribute values.
3. **Shadow DOM Encapsulation:** The Image Inspector UI is rendered inside a Shadow DOM (`mode: "open"`). This prevents page-level CSS from leaking into the extension UI and prevents page-level JavaScript from easily querying or tampering with the inspector's internal elements.
4. **Strict `postMessage` Origins:** Communication between content scripts and extension iframes (e.g., `peekOptions.html`) must use `chrome.runtime.getURL("")` as the target origin, never `"*"`.
5. **Background Validation:** Any URL extracted from the DOM and sent to the background service worker (e.g., for downloading) must be re-validated by the background script to ensure it uses `http:` or `https:` and rejects `javascript:` or `data:` schemes.

## 🫯 Consequences

- **Positive:** Uninterrupted user experience, reliable global hotkeys, and robust DOM inspection across all site architectures.
- **Negative:** The Chrome Web Store will display the "Read and change all your data on all websites" warning. Users must be educated via the Privacy Policy and Philosophy documents that MID does not transmit this data externally.
