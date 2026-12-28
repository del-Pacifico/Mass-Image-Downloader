# 🏔️ Mass Image Downloader – Changelog

This project follows [Semantic Versioning](https://semver.org/).
For **planned** releases and release-train sequencing, see [`docs/ROADMAP.md`](docs/ROADMAP.md).

---

## [Unreleased]

### Fixed

- **Web-linked Gallery:** Filter non-gallery candidates to prevent irrelevant tab opening (#112, #113, #114, #116)
  - Added `isInvalidGalleryCandidate()` helper to reject search pages (`/search/`, `/category/`), user profiles (`/@user`), affiliate redirects (`/r/`), and avatar CDN patterns during candidate admission phase
  - Prevents dominant-group-of-noise defect on Pexels, Shutterstock, Unsplash, and Reddit
  - Closes discussion #90 with architectural decision: filter at admission rather than grouping phase
- **Utils:** Sanitized illegal filesystem characters in `buildDownloadPath()` and added Content-Type fallback support for extensionless CDN URLs (#105, #121).
- **Web-linked Gallery**: Resolved a `ReferenceError` where the `dominantGroup` variable was out of scope during the grouping phase evaluation.
- **Options**: Fixed a parsing error (`"The specified value 'undefined' cannot be parsed"`) that occurred when loading the new numeric input for users upgrading from previous versions without the setting in their storage.

### Refactored

- **Utils:** Consolidated cleanup of `utils.js` technical debt (#102, #103, #104, #106, #107, #108, #109):
  - Renamed `calculatePathSimilarity` → `calculateSimplePathSimilarity` to disambiguate from web-linked version (#102).
  - Removed unnecessary `async` from pure predicates `isDirectImageUrl` and `isAllowedImageFormat` (#103).
  - Initialized `downloadFolder` and `customFolderPath` in `configCache` literal (#104).
  - Removed dead code: `moveToNextTab()` and `isValidRelativeFolder()` (#106, #107).
  - Capped `closedTabs` Set at 500 entries for MV3 hygiene (#108).
  - Unified export style for `sanitizeFilenameComponent` (#109).

#### Added

- **Options**: New `Maximum images for smart grouping` setting (default: 300, range: 50-5000) to control the Fast Path threshold. Includes helpful recommendations for low/mid/high-end device specifications.
- **UX**: New toast notification (`"MID: Many images detected (X). Grouping disabled for speed."`) to transparently inform users when the Fast Path is triggered.

#### Performance

- **Web-linked Gallery**: Replaced the $O(N^2)$ pairwise similarity grouping algorithm with a new $O(N)$ linear prefix-based grouping. This reduces grouping time from minutes to milliseconds for large galleries (Discussion #76).
- **Web-linked Gallery**: Introduced a "Fast Path" that completely skips grouping when the number of detected candidates exceeds a configurable threshold, preventing UI freezes and service worker timeouts on massive pages.

### Documentation

- Updated `docs/user-manual/README.md`: added documentation for the new `Maximum images for smart grouping` setting (default: 300, range: 50-5000) under section 9.7 Web-Linked Galleries, including hardware recommendations and Fast Path behavior explanation.
- Updated `docs/technical-manual/README.md`: added `Maximum images for smart grouping` to section 5.9 Web-Linked Gallery Options, documenting the O(N) linear grouping algorithm and Fast Path threshold behavior.
- Updated `docs/configuration-guides/README.md`: added the new setting to section 5 Web-Linked Galleries with recommended values per hardware tier and Fast Path trade-off explanation.
- Updated `docs/project-overview-extended.md`: added `Maximum images for smart grouping` to the Web-Linked Gallery Settings section, documenting the threshold and Fast Path behavior.
- Updated `docs/advanced-manual/README.md`: added new section 3.6 documenting the architectural decision to replace O(N²) pairwise grouping with O(N) linear prefix grouping, the Fast Path design rationale, and the speed vs. accuracy trade-off.
- Updated `docs/advanced-manual/README.md`: Added Section 3.6 "Algorithmic Complexity: O(N²) vs O(N) Grouping", documenting the architectural decision to replace pairwise similarity with linear prefix-based grouping, the Fast Path threshold design rationale, and the speed vs. accuracy trade-off for massive galleries (Discussion #76).
- Updated `docs/user-manual/README.md`, `docs/technical-manual/README.md`, `docs/configuration-guides/README.md`, and `docs/project-overview-extended.md` to document the new `Maximum images for smart grouping` setting, its recommended hardware values (low/mid/high-end), and the expected Fast Path behavior.

---

## [2.8.188] - 2026-12-22

### Maintenance

- Fixed triage parser to accept freeform `##` section headings alongside Issue Form `###`, and to fall back to whole-body search when a matched section is empty. Resolves false-positive `needs: triage` labels on issues created via `bug_report.yml` and later edited with freeform text (e.g., `## 🌐 Environment` with browser/version on separate lines).
- Amended `.github/AGENT_RULES.md` §3: introduced `Level B-Metadata` category for `manifest.json`, `VERSION`, `package.json`, `package-lock.json` (Brave QA + extension load only, no 4-browser table required). Separated governance metadata from runtime core scripts to eliminate unjustified Level C friction on sync and version-bump PRs.
- Hardened `.github/workflows/pr-qa-review.yml`: (1) introduced Level B-Metadata classification so sync PRs (e.g., #137) and version-bump PRs correctly classify as Level B-Metadata instead of Level C; (2) robust `qaTable` regex that accepts bold Markdown (`| **Brave** |`) and checkbox lists (`- [x] Brave`), resolving false-positive "Full QA Table missing" when evidence is present in PR comments; (3) added `issue_comment: created` trigger so the agent re-evaluates when contributors add QA evidence in comments (aligns with `issue-triage.yml` trigger design).
- Aligned `pr-qa-review.yml` with `AGENT_RULES.md` §3: removed unjustified logs requirement for Level B-Metadata, enforced 4-browser check for Level C using Set-based logic, and classified governance files (`.github/workflows/`, `AGENT_RULES.md`, `PULL_REQUEST_TEMPLATE.md`) as Level A.
- Aligned AI Disclosure as mandatory in `AGENT_RULES.md` §5, matching `CONTRIBUTING.md` requirements.
- Added QA evidence examples and comment guidance to `PULL_REQUEST_TEMPLATE.md`.
- Expanded `issue-triage.yml` scope to include `[Hotfix]` and `[Performance]` prefixes, ensuring critical production issues and performance reports receive mandatory triage validation.
- Degraded `AGENT_RULES.md` Rule 2.4 from "Duplicate Detection" to "Critical Module Flag": deterministic duplicate detection without LLM is fragile; the code already flags critical runtime files for maintainer triage, which is more reliable and actionable.
- Fixed `pr-qa-review.yml` checkbox regex to require marked checkboxes (`[x]`) for QA table validation. Previously accepted unmarked checkboxes (`[ ]`) as evidence, causing false-positive "Full QA Table found" for Level C PRs with incomplete browser validation. (It was detected on QA PR #145).

### Fixed

- Enforced strict 1–10000 range validation for `minWidth` and `minHeight` in the shared `utils.js` config cache, replicating the sanitization pattern already shipped in `imageInspector.js`. Corrupted storage values (`NaN`, negatives, or out-of-range values like `999999`) no longer propagate silently into every extraction flow (Bulk, Direct Links, Visual, Web-Linked, Inspector); they now fall back to defaults (`800`/`600`). ([#101](https://github.com/del-Pacifico/Mass-Image-Downloader/issues/101))
- Added missing `downloadLimit` input to `options.html` under Performance Presets. The `options.js` reference to `document.getElementById("downloadLimit")` was falling back to `|| 1`, silently nulling download concurrency on every settings save and defeating the Performance Presets. ([#99](https://github.com/del-Pacifico/Mass-Image-Downloader/issues/99))
- Added six format flags (`allowJPG`, `allowPNG`, `allowWEBP`, `allowAVIF`, `allowBMP`, `allowGIF`) to the `storage.onChanged` listener in `utils.js`. Format toggles now apply immediately to extraction flows instead of taking up to 60s to propagate. ([#100](https://github.com/del-Pacifico/Mass-Image-Downloader/issues/100))
- Fixed Bulk Image Download rejecting Reddit wrapped-media URLs (e.g., `reddit.com/media?url=...`) even when `allowWrappedImageUrls` was enabled. Added generic URL unwrapping logic to `isDirectImageUrl()` in `utils.js` that extracts and validates the inner `url=` query parameter, fulfilling the v2.8.185 promise of consistent wrapped-URL normalization. ([#118](https://github.com/del-Pacifico/Mass-Image-Downloader/issues/118))
- Fixed Bulk Image Download, One-click Download Icon, and manual download rejecting Reddit wrapped-media URLs (e.g., `reddit.com/media?url=...`) even when `allowWrappedImageUrls` was enabled. Added generic URL unwrapping logic to `normalizeImageUrl()` in `utils.js` that extracts and validates the inner `url=` query parameter, fulfilling the v2.8.185 promise of consistent wrapped-URL normalization across all download flows. ([#118](https://github.com/del-Pacifico/Mass-Image-Downloader/issues/118))

---

## [2.8.187] - 2026-09-26

### Fixed

- Improved Image Inspector hover target resolution for sites whose hover target is a wrapper element or anchor instead of the image itself, such as styled-components grids (500px), carousel containers, nested layout wrappers, and gallery aggregators (e.g., Wikimedia Commons results). A bounded spatial fallback now matches the pointer position against candidate images within the hovered subtree only, preserving the existing direct-target and wrapper-resolution paths, respecting the configured minimum-size rules, and keeping the scan free of site-specific selectors. This restores the hover overlay on galleries that previously never triggered the inspector, in line with the project's global-scope fix rules. ([#77](https://github.com/del-Pacifico/Mass-Image-Downloader/issues/77))
- Prevented orphaned Image Inspector overlays: the inspector icon no longer remains floating after opening an image in a new tab or closing the panel. The `mouseover` handler is registered only while the Inspector is active, and the teardown logic now explicitly clears any active overlay when the window loses focus, when mouse events are throttled, when the panel closes, or when the user toggles the Inspector off via hotkey (`Ctrl+Shift+M`), ensuring a clean DOM state and preventing ghost panels and stale listeners. ([#77](https://github.com/del-Pacifico/Mass-Image-Downloader/issues/77))
- Fixed the user‑feedback toast sequence for Web‑linked Gallery. The flow now shows distinct messages for each phase: start, candidates found, opening pages, and completion. This resolves duplicate and missing toast notifications. ([#78](https://github.com/del-Pacifico/Mass-Image-Downloader/issues/78))
- Moved the initial toast notification for Web‑linked Gallery to the content script to ensure immediate user feedback, even when the page scan takes several seconds. This aligns the flow with the behavior of other gallery extraction flows. ([#78](https://github.com/del-Pacifico/Mass-Image-Downloader/issues/78))
- Prevented `Uncaught SyntaxError: Identifier 'debugLogLevelCache' has already been declared` and similar errors on direct image pages by wrapping the entire `injectSaveIcon.js` script in an IIFE with a guard flag. The script now runs only once per tab, eliminating all global declarations and avoiding re‑declaration issues when the script is injected multiple times (e.g., due to retries or repeated hotkey presses). ([#78](https://github.com/del-Pacifico/Mass-Image-Downloader/issues/78))
- Prevented `Uncaught SyntaxError: Identifier 'SUPPORTED_IMAGE_EXTENSIONS' has already been declared` on direct image pages by adding a guard flag to the shared constants declaration. ([#78](https://github.com/del-Pacifico/Mass-Image-Downloader/issues/78))
- Web‑linked gallery now correctly groups pages with purely numeric slugs (e.g., `00.html` … `14.html`). The `normalizeGallerySlug()` helper returns a fixed token (`"numeric"`) when the normalized base is empty and the original slug consists only of digits, allowing `isSameGalleryStructure` to recognise all numeric‑only pages as part of the same sequence. This resolves the "No dominant image group found" error and restores the expected tab‑opening flow. ([#73](https://github.com/del-Pacifico/Mass-Image-Downloader/issues/73))
- One‑click save icon now uses a multi‑factor scoring heuristic to prioritise the main gallery image over advertisement thumbnails. The selection logic considers displayed size (`offsetWidth × offsetHeight`), main content containers, ad containers, affiliate link patterns, aspect ratio, and DOM position. Affiliate links are penalised with a graduated penalty (−80% for all three conditions, −50% for two, −30% for one). This resolves the issue where the icon was incorrectly placed on high‑resolution advertisement thumbnails displayed at small sizes. ([#74](https://github.com/del-Pacifico/Mass-Image-Downloader/issues/74))

### Added

- Question issue template – Added `.github/ISSUE_TEMPLATE/question.yml` (GitHub Issue Form) providing a structured `[Question]` channel for support requests and open questions, completing the issue template set (Bug, Hotfix, Investigation, Edge Case, Feature Request, Documentation, Question).
- Project Philosophy – Added a dedicated `docs/philosophy.md` document and a corresponding section in the root `README.md` to articulate the core principles guiding the project: reliability, user control, performance, security, transparency, quality, and open collaboration.
- Document `docs/quick-start.md`: Comprehensive step-by-step guide for non-technical users, covering installation, first download workflow, and common issues.

- Updated `README.md`: Replaced technical preview image (`Mass-Image-Downloader-preview10.webp`) with user-friendly "The Friendly Hero" illustration (`MID-The-Friendly-Hero.webp`). Added prominent link to Quick Start Guide in the Quick Start section, and added plain-text reference in the Documentation section to drive traffic to the Hub.
- Updated `docs/README.md`: Added Quick Start Guide entry to the Available Documents section (positioned before the User Manual) and updated the "Which Document Should I Read First?" routing guide to recommend the Quick Start for first-time users.
- Updated `docs/project-overview-extended.md`: Added technical preview image (`Mass-Image-Downloader-preview10.webp`) to preserve the "Tech Sheet" visual reference for advanced users and researchers.
- Updated GitHub Issue and Pull Request templates: Reclassified Google Chrome as "Unsupported / At your own risk" to align with the project's privacy-by-design philosophy, and expanded the "Related Feature / Module" dropdowns with a layered, emoji-prefixed architecture to include missing core modules.
- Agent Rules & Quality Contract – Added `.github/AGENT_RULES.md` to define strict, binary rules for AI agents and automated tools interacting with the repository. The document establishes file modification restrictions (Level 1: Total Prohibition for security/version files, Level 2: Draft Only for governance docs), issue triage and escalation rules (missing data detection, redirection, security alerts, duplicate detection within 90 days), minimum QA evidence requirements based on PR scope (Level A: docs only, Level B: isolated code, Level C: core flows), principle hierarchy for conflict resolution (Security > Reliability > User Control > Performance), and common rejection triggers. This contract complements `CONTRIBUTING.md` and `docs/philosophy.md` by translating human guidelines into executable `IF/THEN` logic for AI-assisted development workflows.

### Documentation

- Updated `docs/ROADMAP.md`: added Issue #125 as the v2.8.191 PR M candidate for the Web-linked Visual Gallery fallback defect and re-sequenced Discussion #123 as conditional PR O pending approval and promotion to a feature issue.
- Updated `docs/ROADMAP.md`: added Issue #124 as the v2.8.191 PR N candidate for a behavior-preserving Web-linked Gallery background orchestration refactor, sequenced after the PR M fallback bug fix.
- Updated `docs/ROADMAP.md`: added Issue #122 to v2.8.190 PR L alongside #117 as a behavior-preserving Bulk orchestration refactor, and recorded Discussion #123 as a conditional v2.8.191 PR M candidate pending maintainer approval and promotion to a feature issue.
- Updated `docs/ROADMAP.md`: added Issue #119 (`[EdgeCase] Unchecked runtime.lastError "Download must be in progress" appears intermittently in service worker console`) as a triage item in §8 Meta & housekeeping. No confirmed reproduction flow; no functional impact. Will be promoted to `type: bug` if a reliable reproduction sequence is identified.
- Replaced the repository preview image with an optimized WebP asset (`assets/Mass-Image-Downloader-preview10.webp`), replacing `assets/Mass-Image-Downloader-preview08.png`. Updated the root `README.md` reference accordingly. Reduces the preview payload while preserving the rendered width and visual composition.
- Updated `docs/ROADMAP.md`: scheduled Issue #117 (`[Chore] Extract Bulk Image Download logic from background.js into dedicated bulk.js module`) as PR K in release v2.8.190 (Inspector targeting, UX features, tooling). Architectural refactor to align Bulk Image Download with the project's Single Responsibility principle — currently the only core feature without a dedicated module file.
- Updated `docs/ROADMAP.md`: scheduled Issue #116 (`[Bug] Web-linked Gallery accepts Reddit default avatars as candidates and opens user profile pages instead of gallery images`) as part of PR C in release v2.8.189 (Web-linked Gallery hardening epic). PR C branch renamed `fix/112-114-web-linked-hardening` → `fix/112-116-web-linked-hardening` to reflect the expanded scope. Discovered during QA of PR #110, Social site category (Reddit).
- Added `Release Roadmap` entry to root `README.md` Documentation section, describing the planned-releases document alongside the existing manual references.
- Updated `docs/ROADMAP.md`: scheduled Issue #114 (`[Bug] One-click scoring algorithm prioritizes promotional banners over main content images`) as part of PR C in release v2.8.189 (Web-linked Gallery hardening epic), incorporating Adobe Stock QA evidence that broadens the candidate-detection scope on stock aggregator sites.
- Added `docs/ROADMAP.md`: Release Roadmap as the single source of truth for planned releases, ordering all open work (issues and discussions) into versioned release trains (v2.8.187–v2.8.190) with explicit scope, dependencies, QA gates, and guiding principles. Cross-referenced from the Documentation Hub (`docs/README.md`), `CONTRIBUTING.md` (Release Process), `CHANGELOG.md` header, and `docs/project-overview-extended.md` (Contributions section).
- Updated `CONTRIBUTING.md`: comprehensive update adding `TOC`, `pre-requisites`, `project philosophy`, `repository structure`, `team roles`, `branch/commit conventions`, `security reporting`, `release process`, and `license header standards`.
- Refreshed the documentation set for this release:
  - Technical User Manual (`Image Inspector` spatial fallback and teardown safety; `One-click` multi-factor scoring; `Web-linked Gallery` toast sequence)
  - Advanced Manual (selection-heuristic rationale and Inspector edge cases)
  - User Manual (feature guidance and docs-first question routing)
  - Documentation Hub (`Project Philosophy` entry, relative links, and routing typo fix)
  - Extended Project Overview (Release Highlights updated for 2.8.187: Image Inspector reliability, Web-Linked Gallery accuracy, One-click scoring, internal hardening, documentation alignment)
  - Hotkeys & Keyboard Shortcuts Policy (clarified hotkey-only features, fallback behavior, and browser-specific notes)
- Renamed `docs/configuration-guides/configuration-guides.md` to `docs/configuration-guides/README.md`, normalized its TOC anchors to renderer-agnostic links, and updated the hub and documentation issue-template references to the new path.
- Updated `CONTRIBUTING.md`: Added the 🎯 Minimal Technical Footprint (Zero Over-Engineering) and 🌍 Global Scope Fixes (80/20 Rule) sections to enforce performance-first, scoped, and maintainable solutions in future PRs.
- Enhanced `CONTRIBUTING.md` with clear guidance on the `Discussion` → `Issue flow`, a dedicated `Edge Cases` section, stronger `Pull Request` requirements (must reference an Issue or Discussion), a `Pull Request Review Process` section, and `developer responsibilities` for AI‑assisted contributions. The `incremental commit discipline` and `local validation` reporting are now also clarified.
- Added `docs/quick-start.md`: Comprehensive step-by-step guide for non-technical users, covering installation, first download workflow, and common issues. Linked from root `README.md` and Documentation Hub (`docs/README.md`) to improve discoverability for ordinary users.
- Updated `README.md`: Replaced technical preview image (`Mass-Image-Downloader-preview10.webp`) with user-friendly "The Friendly Hero" illustration (`MID-The-Friendly-Hero.webp`) to better serve ordinary users. Added prominent link to Quick Start Guide in the Quick Start section.
- Updated `docs/README.md`: Added Quick Start Guide entry to the Available Documents section, positioned before the User Manual as the recommended first read for new users.
- Updated `docs/project-overview-extended.md`: Added technical preview image (`Mass-Image-Downloader-preview10.webp`) to preserve the "Tech Sheet" visual reference for advanced users and researchers.
- Updated GitHub Issue and Pull Request templates: Reclassified Google Chrome as "Unsupported / At your own risk" to align with the project's privacy-by-design philosophy, and expanded the "Related Feature / Module" dropdowns to include missing core modules (One-click Download Icon, Settings Peek, Image Inspector Mode, Hotkeys, Toasts, etc.).
- Fixed broken relative links in `docs/quick-start.md` pointing to the User Manual and Hotkeys Policy, ensuring correct navigation to `user-manual/README.md` and `hotkeys/hotkeys.md`.
- Added `ACCESSIBILITY.md`: Comprehensive accessibility statement tailored for browser extensions, covering keyboard navigation, Shadow DOM contrast (Image Inspector), and screen reader compatibility for overlays and toasts.
- Simplified root `README.md`: Removed redundant step-by-step installation instructions, replacing them with a direct pointer to the `Quick Start Guide` to reduce maintenance debt and improve first-time user onboarding.
- Added `.github/ISSUE_TEMPLATE/refactor.yml`: New structured issue form for proposing code refactoring and technical debt reduction without altering user-facing behavior.
- Updated `docs/ROADMAP.md`: registered Issue #120 (`[Docs] Add Quick Start guide for non-technical users`) in the v2.8.187 PR #110 release train (overview table, Mermaid dependency graph, closes table, and change log).
- Refined `CONTRIBUTING.md`: Added concrete examples for good/bad bug reports, commits, PRs, edge cases, and AI disclosure. Added "Definition of Done" and "Common Mistakes to Avoid" sections to streamline PR reviews and reduce iteration cycles.
- Updated `.gitignore`: Added `.continue/` directory to repository hygiene exclusions to prevent tracking of local AI-assistant tooling artifacts.
- Updated `docs/ROADMAP.md`: scheduled Issue #121 (`[Refactor] Upgrade URL validation in utils.js to support Content-Type fallback for extensionless CDN URLs`) as part of PR E in release v2.8.189. Groups the extensionless CDN validation refactor with the existing `utils.js` cleanup batch (#102–#109), respecting the "Refactors ship separately" rule. Discovered during QA of PR #110, Social site category (Bluesky).
- Updated `docs/ROADMAP.md`: corrected the PR E (`refactor/102-121-utils-cleanup`) closes list to explicitly include all `utils.js` issues (#102 through #109, plus #121), ensuring GitHub auto-closes all associated technical debt items upon merge.
- Updated `.gitignore`: Added `.continue/` directory to repository hygiene exclusions to prevent tracking of local AI-assistant tooling artifacts.
- Updated `docs/ROADMAP.md`: removed a duplicated/cloned section in the PR E description, ensuring a clean, single source of truth for the `utils.js` cleanup scope and explicit GitHub auto-close links for issues #102–#109 and #121.
- Added "Real-World Site Compatibility (QA Validated)" section to `docs/project-overview-extended.md`, detailing tested categories (E-commerce, Social, Stock, Portfolios, Archives).
- Added QA validation reference to the `README.md` Requirements section.
- Restructured `docs/philosophy.md` to include a "Core Mission" blockquote and explicit "What it Does / Doesn't Do" capability boundaries, reflecting rigorous QA findings from PR #110.

### QA

- QA completed on Brave (`Windows 11` and `WSL2/Ubuntu`) across seven site categories:
  - stock
  - social
  - portfolios
  - wallpapers
  - reference/Commons
  - e-commerce
  - NSFW gallery aggregator
- Validating the Image Inspector fixes (#77): `hover overlay`, `panel lifecycle`, `open-in-new-tab blur`, and `all teardown paths`, with no regressions in `Bulk`, `gallery`, or `Web-linked` flows.

### Validation

- Confirmed extension compliance with `npm run check`.
- Confirmed automated tests with `npm test`.

### Maintenance

- Added `.aider.conf.yml` to establish safe, deterministic defaults for AI-assisted coding (Aider), preventing context overload and enforcing manual review of code diffs.
- Updated `.gitignore` to exclude ephemeral Aider artifacts (`.aider*`) while explicitly tracking the `.aider.conf.yml` configuration file.
- Added `.vscode/` to repository hygiene exclusions.
- Added `.github/workflows/issue-triage.yml`: deterministic issue triage agent (regex-based, zero external cost) enforcing `.github/AGENT_RULES.md` rules 2.1 (missing mandatory fields), 2.2 (question redirection), and 2.3 (security escalation). Duplicate detection (2.4) is intentionally routed to `needs: human-triage` for maintainer review. Includes bot-loop guards, idempotent comment markers, and a `DRY_RUN` validation mode.
- Added `.github/workflows/pr-qa-review.yml`: non-blocking QA evidence reviewer workflow. Analyzes PR diffs to classify QA Level (A/B/C) per `.github/AGENT_RULES.md`, scans PR body and comments for required evidence (npm checks, Brave QA, logs, tables), and posts an idempotent review comment to guide contributors before maintainer review.

---

## [2.8.186] - 2026-06-02

### Fixed

- Added conditional state rehydration for long-lived tabs so settings-dependent actions can recover stale or incomplete cached settings without requiring a page refresh.
- Hardened download naming and path generation so Bulk, manual download, Image Inspector saves, and gallery downloads refresh naming/folder settings only when the local snapshot is stale or incomplete.
- Improved hotkey-driven content script reliability for Clipboard Hotkeys, Settings Peek, and Image Inspector by validating local settings before executing cached-state-dependent actions.
- Improved Clipboard Hotkeys recovery after extension reloads so invalidated prefix/suffix hotkey attempts show refresh guidance before settings rehydration or clipboard access.
- Added clearer recovery handling for One-click settings load failures when the extension runtime context has changed.
- Added fallback toast rendering from the background service worker when long-lived tabs no longer have an active content-script message receiver after extension reloads.
- Improved Settings Peek recovery after extension reloads by releasing stale hotkey listeners, avoiding false "opened" logs, and logging/showing a clear refresh-needed message when the page-side runtime context is invalidated.
- Standardized user-feedback toast logging so visible messages are recorded with the final rendered text across shared utilities, Options, popup, Image Inspector, gallery extractors, Settings Peek, and One-click flows.
- Replaced Settings Peek clipboard-based JSON copy with an Open Settings JSON action that avoids page-level Clipboard API permission-policy blocks.
- Aligned One-click success toast styling with the documented project feedback palette.
- Added bounded retry backoff for automatic One-click icon injection in newly opened Web-linked Gallery tabs when Chromium reports that the main frame is not ready yet.
- Improved Image Inspector recovery after extension reloads by showing a refresh-needed message on invalidated save attempts and by preferring linked full-size image URLs over rendered thumbnails when opening or saving from the panel.
- Improved Web-linked Gallery and Settings Peek hotkey recovery after extension reloads so invalidated page-side handlers show repeatable refresh-needed feedback instead of failing silently or only logging to the console.
- Suppressed stale Settings Peek hotkey recovery toasts when a newer valid Settings Peek instance is already active in the same tab after popup-driven reinjection.
- Aligned Settings Peek recovery toasts with the shared in-page toast channel so rapid recovery messages respect the user-configured minimum visible time without overlapping.
- Documented the browser QA baseline in the contribution guide and moved browser-specific shortcut behavior to the hotkeys documentation.
- Added Vivaldi to the documented browser QA coverage and header badges after successful QA coverage for the current test pass.
- Documented why MV3 extension reloads can affect long-lived tabs differently depending on whether a workflow is background-owned or page-side content-script-owned.
- Aligned documentation H1 titles with the project documentation naming standard.
- Aligned the root README H1 with the project documentation naming standard.
- Added MV3 runtime resilience rules to the contribution guide for future content-script, hotkey, background handoff, and long-lived tab work.
- Added bugfix scope discipline rules to the contribution guide so corrective work remains focused on the confirmed defect and avoids unrelated flow changes.
- Refined contribution code standards and development rules to clarify scope discipline, logging, recovery paths, business-rule preservation, documentation updates, and local validation expectations.
- Added the documentation title standard to the contribution guide and aligned root documents, manuals, and GitHub templates with the project-name-first heading convention.
- Added UI feedback and visual standards to the contribution guide, including the project palette for toasts, buttons, panels, tables, and tooltips.
- Clarified the contribution guide flows for bug reports and feature suggestions so users prepare evidence, scope, and the right channel before selecting an issue form.
- Added Codex CLI to the AI-assisted contribution tools list.

### Validation

- Confirmed extension compliance with `npm run check`.
- Confirmed automated tests with `npm test`.

---

## [2.8.185] - 2026-05-30

### Fixed

- Fixed extended image URL handling across the download pipeline so valid image URLs with query parameters, CDN suffixes, and wrapped variants are accepted when the corresponding support options are enabled.
- Bulk Image Download, One-click Download Icon, and manual download now normalize supported image URLs consistently, including cases such as `?format=jpg`, `?resize=...`, `?name=...`, and other CDN-style variants that still resolve to the same image asset.
- Filename inference now follows the normalized image URL so the saved file name remains consistent with the actual media source instead of the decorated URL wrapper.
- Restored the normal One-click post-save behavior so the source tab closes again after a successful save.

### Changed

- Reordered `Extended Image URL Support` in Options so it appears after `File system`, matching the current Settings Peek layout.
- Updated the `Extended Image URL Support` section emoji to `🔗`.
- Unified One-click overlay positioning so direct image pages and HTML pages use the same top-right placement logic.
- Kept the One-click flow focused on a manual, explicit download icon rather than expanding the clickable area to the full image.

### Documentation

- Updated the hotkey policy with browser shortcut assignment guidance for Edge, Opera, Brave, and Chrome-based shortcut managers in general.
- Documented that `Ctrl + Shift + M` for Image Inspector is confirmed in Brave and Edge, and may be intercepted by Opera depending on browser/profile configuration.
- Added the same browser-specific hotkey warning to the extended project overview under edge cases and warnings.
- Updated browser QA badges and browser testing status to reflect QA coverage on Brave, Microsoft Edge, and Opera One, and to clarify that Google Chrome has not been validated by the project QA process.
- Refreshed the Options page `How to Use & Optimize` quick reference so it reflects Extended Image URL Support, current workflows, Settings Peek, and active shortcut guidance.
- Clarified README installation steps with HTTPS/SSH clone commands, linked the Extended Project Overview Release Highlights, and expanded CONTRIBUTING setup steps for fork, clone, upstream sync, and PR branch creation.

### QA

- QA was completed on Microsoft Edge 148.0.3967.54 and Opera One 131.0.5877.24 with no failures reported in flows, downloads, hotkeys, or configuration behavior.
- No regression warnings were observed during the final review pass for the release branch.

---

## [2.8.184] - 2026-05-19

### 📄 Documentation

- Reworked the root `README.md` into a compact repository entry point.
- Preserved the previous long-form README as `docs/project-overview-extended.md`.
- Added the preview image reference to the compact README.
- Updated the documentation hub to link to the extended project overview.
- Removed partial Chrome and Edge testing badges from README documents.
- Restored footer badges in the compact README and replaced the `Code Atomic` badge with a modular coding badge.
- Added `Support the Project` and `Acknowledgements` sections to the compact README.
- Removed hardcoded current-version text from README documents; version validation now points to the GitHub Release badge, GitHub tags/releases, the root `VERSION` file, and `manifest.json`.
- Documented the official contribution flow: feature/chore branch -> `dev` -> `main` -> tag/release.
- Added development rules for modularity, testability, error handling, edge-case handling, performance awareness, and professional English in comments, logs, and user-facing messages.
- Added label taxonomy requirements for Issues, Pull Requests, and Discussions.
- Updated Pull Request, Issue Template, and Release Checklist guidance to enforce branch flow and descriptive repository labels.

### 🧪 Validation

- Added Node.js-based extension compliance checks for manifest validity, declared paths, version alignment, command limits, required permissions, and JavaScript syntax.
- Added `npm run check` and `npm test` commands for contributors.
- Added GitHub Actions workflow to run extension validation and compliance tests on PRs targeting `dev` and pushes to `dev` or `main`.
- Added case-sensitive validation for extension script references.
- Consolidated the extension runtime JavaScript under `scripts/` and normalized all extension script references accordingly.
- Added the MPL license header and inline guidance comments to the validation helper for consistency with the rest of the repository.
- Extracted shared Image Inspector download helpers into `scripts/utils.js` to reduce repetition in the background message handler without changing behavior.

---

## [2.08.182] - 2026-04-28

### 🚀 Overview

This release aligns the repository state with the published `v2.08.182` tag and keeps `main` as the stable release branch.

### 🔁 Changed

- Synchronized `dev` and `main` for the `v2.08.182` release flow.
- Confirmed the release version through the root `VERSION` file and `manifest.json`.

### 🧹 Maintenance

- Added repository hygiene exclusions for local logs and old version folders.
- Preserved the standard release path: feature/chore branch → `dev` → `main` → tag/release.

---

## [2.08.181] - 2026-03-12

### 🚀 Overview

This release focuses on **stability, consistency, and user feedback normalization** across all extension workflows.  
The internal toast engine has been standardized to ensure consistent messaging, minimum visibility timing, and predictable behavior across Bulk downloads, gallery extractors, Image Inspector, and manual download flows.

In addition, several runtime issues were corrected during QA validation of the new notification system.

---

### ✨ Added

- **Configurable Toast Minimum Visible Time**
  - New option allowing users to define how long toast notifications remain visible before replacement.

- **Deferred Toast Queue**
  - Implemented logic to prevent overlapping notifications when multiple events occur rapidly.

- **Canonical MID Toast Format**
  - Introduced standardized user feedback message format:
  
  ```html
  MID: <Functionality> started
  MID: <Functionality>: found N image(s)
  MID: <Functionality> completed
  ```

- **Settings Peek Integration**
  - Toast configuration values are now visible in the Settings Peek overlay.

---

### 🔁 Changed

- **Unified User Notification System**
  - All extension workflows now use the same toast engine implemented in `utils.js`.

- **Standardized Feedback Messages**
  - All user-facing messages follow the `MID:` prefix format.

- **Consistent Naming Across Flows**
  - Bulk download
  - Gallery (direct links)
  - Gallery (visual / no links)
  - Gallery (web-linked)
  - One-click download icon
  - Settings peek

- **Removed emoji usage in user notifications**
  - Emojis remain only in developer logs.

---

### 🐛 Fixed

- **Bulk Image Download crash**
  - Fixed `downloadedTotal is not defined` runtime error in `background.js`.

- **Incorrect Bulk image count**
  - Fixed use of `validatedUrls.length` on a `Set`, replaced with `validTabs.length`.

- **Visual Gallery incorrect success message**
  - Fixed condition where success toast appeared even when `chrome.runtime.lastError` occurred.

- **Toast timing inconsistency**
  - Fixed flows that ignored the configured minimum visible time.

- **Overlapping toast notifications**
  - Fixed race condition causing multiple notifications to stack.

- Fixed reliability issues in the **Web-linked Gallery extraction workflow (Alt+Shift+W)**:
  - improved grouping logic for sequential gallery pages
  - added fallback when similarity detection is too strict
  - ensured consistent handoff to the background extraction process

- Fixed false user-facing error message:
  - `MID: Failed to hand off the web-linked gallery to the background process`
  - caused by ephemeral **MV3 callback errors** during successful handoff

- Fixed duplicated default initialization of `enableClipboardHotkeys` in the background settings

### Improved

- Background service worker now **loads and logs the setting**:
  
  `Toast Minimum Visible Time (ms)`

  improving traceability of toast configuration during startup.

- Improved internal consistency of gallery messaging and runtime validation during QA testing.

### Internal

- Cleanup of configuration initialization logic.
- Minor stability improvements discovered during QA validation of **v2.08.180**.

---

### 🧹 Maintenance

- Version bump to **v2.08.178** during toast normalization stage.
- Version bump to **v2.08.179** after successful QA validation.
- Code cleanup across:
  - `imageInspector.js`
  - `injectSaveIcon.js`
  - `extractLinkedGallery.js`
  - `extractVisualGallery.js`
  - `extractWebLinkedGallery.js`
  - `clipboardHotkeys.js`

---

### 📄 Documentation

- Updated internal changelog to include the **toast engine normalization cycle**.
- Improved developer logs and traceability for notification events.

---

## [Unreleased] - 2025-12-12

### 🧩 Governance & Tooling

#### Added
- Introduced a fully standardized issue reporting system using GitHub Issue Forms (YAML) for:
  - Bug reports
  - Hotfixes (production-critical issues)
  - Investigations (pre-triage analysis)
  - Edge cases (non-blocking, context-dependent behavior)
  - Performance & stability reports
  - Documentation issues
- Added dedicated Issue Forms for:
  - Performance / Stability reporting
  - Documentation-related issues
- Added a centralized README for issue templates describing when to use each report type.

#### Changed
- Migrated legacy Markdown-based issue templates to structured Issue Forms where appropriate.
- Refined the Feature Request template to improve clarity, scope definition, and alignment with project principles.
- Normalized `.github/ISSUE_TEMPLATE/config.yml` contact links and security reporting entry.

#### Removed
- Removed deprecated Markdown issue templates after successful migration:
  - `bug_report.md`
  - `hotfix.md`
  - `investigation.md`

#### Notes
- Feature requests intentionally remain Markdown-based to preserve flexibility and exploratory discussion.
- Security vulnerabilities continue to be handled exclusively via the Security Policy and not through public issues.

---

## [2.08.149] - 2025-12-04

### 🚀 Overview

Polish and stability improvements to **Image Inspector Mode**, fixing tooltip behavior, unified icon styling, improved visibility on initial render, and correcting minor inconsistencies discovered while testing on real websites. One syntax error found in field tests was also resolved. A new edge case (`InspectorOverlayOffset`) has been documented for future treatment.

### ✨ Added

- Added a new documented edge case: **InspectorOverlayOffset**  
  (overlay misalignment in responsive, nested figure layouts). Pending treatment along with other inspector edge cases.

- Added guidance in README on how to inspect **Image Inspector logs** via DevTools Console, including how to filter inspector-specific events.

### 🔁 Changed

- Unified all **Image Inspector icons** (✖, ✚, –, ⛶, ⬅️, ➡️, 🔗, 💾, 🕵️) to follow the same hover and background color behavior used by the One-click Download icon.  
- Ensured icons render with consistent size and contrast on initial load (no more “blank until hover”).  
- Updated tooltips inside Image Inspector to a **custom tooltip element** using the extension color palette with proper fade-out behavior.  
- Improved alignment and centering of inspector icons using safer layout rules (`inline-flex`, centered alignment), eliminating the 1–2 px drift reported in some layouts.  
- README updated with revised Image Inspector documentation, visual behavior notes, tooltip usage, and clarity around Inspector logging.

### 🐛 Bug Fixes

- **injectSaveIcon.js**: Fixed duplicate declaration error  
  `Uncaught SyntaxError: Identifier 'debugLogLevelCache' has already been declared`  
  by removing redundant initialization and reusing the shared cache.

- **Image Inspector**: Fixed “sticky tooltip” issue where tooltips persisted after mouse leave due to conflicting lifecycle events inside Shadow DOM.

- **Image Inspector**: Fixed missing icon visibility on initial render (icons appearing white until hover).

- **Image Inspector**: Corrected minor positional drift in Inspector toolbar icons due to nested absolute-position stacking.

### 📄 Documentation

- Added new edge case: **InspectorOverlayOffset**, grouped with pending inspector edge cases (`NestedFigureResponsiveImg` and `DirectImageOverlayPosition`).  
- Expanded Image Inspector explanation in README:  
  - Icon behavior & sizing  
  - Tooltip improvements  
  - How to view inspector-level logs via DevTools  
  - Prefix/Suffix persistence note when reloading configuration via Peek Settings

### 🧹 Maintenance

- Removed redundant `mouseleave` listeners in `injectSaveIcon.js`.  
- Simplified icon hover logic across inspector and manual flows, improving atomicity and reducing DOM churn.  
- Defensive default handling for `allowExtendedImageUrls` to prevent `ReferenceError` in content scripts.  
- Cleaned small internal comments and aligned variable naming consistency in inspector helpers.

---

## [2.08.149] - 2025-01-28

All notable changes between **2.08.128** and **2.08.149** are listed here.

### ✨ Added

- **Image Inspector Mode** (F1–F3.1c):  
  Standalone image inspection layer activated with **Ctrl+Shift+M**, providing a non-intrusive, client-side way to inspect, preview, zoom, navigate and save single images directly from any webpage.
- **🕵️ Hover Overlay**:  
  Lightweight, dynamic overlay over valid images using event delegation. Zero layout shifts.
- **Inspector Panel (Peek-Styled)**:  
  Right-docked panel built using Shadow DOM, matching the Peek Settings UI (colors, spacing, fonts, border-radius).
- **Preview Frame (220px)**:  
  Includes ✚ Zoom In, – Zoom Out, and **⛶ Original Size** reset button with drag-to-pan support.
- **Image Navigation**:  
  Added **⬅️ Previous** and **➡️ Next** to cycle through all images in the page.  
  Updates preview, metadata and developer mode dynamically.
- **Dynamic Metadata & Developer Refresh**:  
  Structured two-column layout for displaying image dimensions, MIME, URL, description, title, and node attributes.
- **Dedicated Save Flow** (`imageInspectorSaveImage`):  
  Inspector now saves using its own background action with independent success/error handling.
- **User Feedback Integration**:  
  All success/error/info messages routed through `showUserMsgSafe()` and respect user preference.

---

### 🔁 Changed

- **Panel Layout**:  
  Sections reordered to: **Preview → Visible Metadata → Developer** (if enabled).
- **Button Placement (UX)**:  
  Prev/Next buttons moved next to **✚ / – / ⛶** to unify all visual controls in one row.
- **Actions Row Simplified**:  
  Now includes only: **🔗 Open full image** and **💾 Save image**.
- **Save Logic Separation**:  
  Removed legacy use of `manualDownloadImage`/`downloadImage` from Inspector and replaced with dedicated action.
- **Logging Consistency**:  
  All console output uses `logDebug(level, ...)` and respects global `debugLogLevel`.

---

### 🐛 Fixed

- **False "Could not start download" error**:  
  Correct handling of MV3 `"message port closed"` behavior; Inspector now treats it as silent success when appropriate.
- **Panel close behavior**:  
  Inspector panel no longer attempts to close tabs; tab shutdown is now handled exclusively in background.js.
- **Navigation safety**:  
  Reset zoom automatically on image change via `zoomResetBtn.click()`.

---

### 🧹 Maintenance

- **Cleanup on disable**:  
  `teardownImageInspector()` fully clears DOM overlays, listeners, shadow roots and cursor changes.
- **Option Live Sync**:  
  Inspector listens for changes to: enabled state, dev mode, close-on-save, feedback messages and debug level.
- **Privacy rules enforced**:  
  Local/blob/data URLs are hidden in metadata for security.

---

### 📄 Documentation

- Added detailed developer notes related to:
  - Image Inspector Mode lifecycle (activation, overlay, panel).
  - Zoom/pan behavior and boundaries.
  - Navigation system and metadata refresh logic.
  - Known edge cases:
    - **NestedFigureResponsiveImg**
    - **DirectImageOverlayPosition**

---

## [Unreleased] - 2015-09-19

### Added

- **Docs/Templates:** Added `.github/ISSUE_TEMPLATE/hotfix.md` for production hotfix tracking.
- **Docs/Templates:** Added `.github/ISSUE_TEMPLATE/release_checklist.md` to standardize release validation steps.

### Changed

- **Docs/Templates:** Updated `.github/ISSUE_TEMPLATE/feature_request.md` with improved structure and clarity.

---

## [Unreleased]

### Fixed

- Improved Image Inspector hover target resolution for sites whose hover target is a wrapper element instead of the image itself, such as styled-components grids (500px), carousel containers, and nested layout wrappers. A bounded spatial fallback now matches the pointer position against candidate images within the hovered subtree only, preserving the existing direct-target and wrapper-resolution paths while keeping the scan bounded and free of site-specific selectors. This restores the hover overlay on galleries that previously never triggered the inspector, in line with the project's global-scope fix rules. ([#77](https://github.com/del-Pacifico/Mass-Image-Downloader/issues/77))

- Prevented orphaned Image Inspector overlays from remaining on screen when the window loses focus, when mouse events are throttled, or when the user manually toggles the Inspector off via hotkey (`Ctrl+Shift+M`). The teardown logic now explicitly clears any active overlay in all three scenarios, ensuring a clean DOM state and preventing ghost panels. ([#77](https://github.com/del-Pacifico/Mass-Image-Downloader/issues/77))

- Fixed the user‑feedback toast sequence for Web‑linked Gallery. The flow now shows distinct messages for each phase: start, candidates found, opening pages, and completion. This resolves duplicate and missing toast notifications. ([#78](https://github.com/del-Pacifico/Mass-Image-Downloader/issues/78))

- Moved the initial toast notification for Web‑linked Gallery to the content script to ensure immediate user feedback, even when the page scan takes several seconds. This aligns the flow with the behavior of other gallery extraction flows. ([#78](https://github.com/del-Pacifico/Mass-Image-Downloader/issues/78))

- Prevented `Uncaught SyntaxError: Identifier 'debugLogLevelCache' has already been declared` and similar errors on direct image pages by wrapping the entire `injectSaveIcon.js` script in an IIFE with a guard flag. The script now runs only once per tab, eliminating all global declarations and avoiding re‑declaration issues when the script is injected multiple times (e.g., due to retries or repeated hotkey presses). ([#78](https://github.com/del-Pacifico/Mass-Image-Downloader/issues/78))

- Prevented `Uncaught SyntaxError: Identifier 'SUPPORTED_IMAGE_EXTENSIONS' has already been declared` on direct image pages by adding a guard... ([#78](https://github.com/del-Pacifico/Mass-Image-Downloader/issues/78))

- Web‑linked gallery now correctly groups pages with purely numeric slugs (e.g., `00.html` … `14.html`). The `normalizeGallerySlug()` helper returns a fixed token (`"numeric"`) when the normalized base is empty and the original slug consists only of digits, allowing `isSameGalleryStructure` to recognise all numeric‑only pages as part of the same sequence. This resolves the "No dominant image group found" error and restores the expected tab‑opening flow. ([#73](https://github.com/del-Pacifico/Mass-Image-Downloader/issues/73))

- One‑click save icon now uses a multi‑factor scoring heuristic to prioritise the main gallery image over advertisement thumbnails. The selection logic considers displayed size (`offsetWidth × offsetHeight`), main content containers, ad containers, affiliate link patterns, aspect ratio, and DOM position. Affiliate links are penalised with a graduated penalty (−80% for all three conditions, −50% for two, −30% for one). This resolves the issue where the icon was incorrectly placed on high‑resolution advertisement thumbnails displayed at small sizes. ([#74](https://github.com/del-Pacifico/Mass-Image-Downloader/issues/74))- Fixed the orphaned Image Inspector overlay so the inspector icon no longer remains floating after opening an image in a new tab and closing the panel. The `mouseover` handler is registered only while the Inspector is active, and the overlay is now torn down deterministically on window blur, inspector panel close, and hotkey toggle-off (`Ctrl+Shift+M`), eliminating orphaned overlays and stale listeners across all three teardown paths. ([#77](https://github.com/del-Pacifico/Mass-Image-Downloader/issues/77))

- Fixed Image Inspector hover detection on targets that are not `<img>` nodes by adding a bounded spatial fallback in `findValidImgFromEvent()`, limited to the hovered subtree and subject to the configured minimum-size rules. Wrapper and anchor hover targets (e.g., grid links on 500px, Wikimedia Commons, and gallery aggregators) now resolve to their nested image without leaking detection outside the hovered subtree. ([#77](https://github.com/del-Pacifico/Mass-Image-Downloader/issues/77))

### Added

- **Question issue template** – Added `.github/ISSUE_TEMPLATE/question.yml` (GitHub Issue Form) providing a structured `[Question]` channel for support requests and open questions, completing the issue template set (Bug, Hotfix, Investigation, Edge Case, Feature Request, Documentation, Question).

- **Project Philosophy** – Added a dedicated `docs/philosophy.md` document and a corresponding section in the root `README.md` to articulate the core principles guiding the project: reliability, user control, performance, security, transparency, quality, and open collaboration.

### Documentation

- Updated `CONTRIBUTING.md`: comprehensive update adding TOC, pre-requisites, project philosophy, repository structure, team roles, branch/commit conventions, security reporting, release process, and license header standards.

- Updated `CONTRIBUTING.md`: Added the **🎯 Minimal Technical Footprint (Zero Over-Engineering)** and **🌍 Global Scope Fixes (80/20 Rule)** sections to enforce performance-first, scoped, and maintainable solutions in future PRs.

- Enhanced `CONTRIBUTING.md` with clear guidance on the Discussion → Issue flow, a dedicated Edge Cases section, stronger Pull Request requirements (must reference an Issue or Discussion), a Pull Request Review Process section, and developer responsibilities for AI‑assisted contributions. The incremental commit discipline and local validation reporting are now also clarified. 

---

## [2.8.186] - 2026-06-02

### Fixed

- Added conditional state rehydration for long-lived tabs so settings-dependent actions can recover stale or incomplete cached settings without requiring a page refresh.
- Hardened download naming and path generation so Bulk, manual download, Image Inspector saves, and gallery downloads refresh naming/folder settings only when the local snapshot is stale or incomplete.
- Improved hotkey-driven content script reliability for Clipboard Hotkeys, Settings Peek, and Image Inspector by validating local settings before executing cached-state-dependent actions.
- Improved Clipboard Hotkeys recovery after extension reloads so invalidated prefix/suffix hotkey attempts show refresh guidance before settings rehydration or clipboard access.
- Added clearer recovery handling for One-click settings load failures when the extension runtime context has changed.
- Added fallback toast rendering from the background service worker when long-lived tabs no longer have an active content-script message receiver after extension reloads.
- Improved Settings Peek recovery after extension reloads by releasing stale hotkey listeners, avoiding false "opened" logs, and logging/showing a clear refresh-needed message when the page-side runtime context is invalidated.
- Standardized user-feedback toast logging so visible messages are recorded with the final rendered text across shared utilities, Options, popup, Image Inspector, gallery extractors, Settings Peek, and One-click flows.
- Replaced Settings Peek clipboard-based JSON copy with an Open Settings JSON action that avoids page-level Clipboard API permission-policy blocks.
- Aligned One-click success toast styling with the documented project feedback palette.
- Added bounded retry backoff for automatic One-click icon injection in newly opened Web-linked Gallery tabs when Chromium reports that the main frame is not ready yet.
- Improved Image Inspector recovery after extension reloads by showing a refresh-needed message on invalidated save attempts and by preferring linked full-size image URLs over rendered thumbnails when opening or saving from the panel.
- Improved Web-linked Gallery and Settings Peek hotkey recovery after extension reloads so invalidated page-side handlers show repeatable refresh-needed feedback instead of failing silently or only logging to the console.
- Suppressed stale Settings Peek hotkey recovery toasts when a newer valid Settings Peek instance is already active in the same tab after popup-driven reinjection.
- Aligned Settings Peek recovery toasts with the shared in-page toast channel so rapid recovery messages respect the user-configured minimum visible time without overlapping.
- Documented the browser QA baseline in the contribution guide and moved browser-specific shortcut behavior to the hotkeys documentation.
- Added Vivaldi to the documented browser QA coverage and header badges after successful QA coverage for the current test pass.
- Documented why MV3 extension reloads can affect long-lived tabs differently depending on whether a workflow is background-owned or page-side content-script-owned.
- Aligned documentation H1 titles with the project documentation naming standard.
- Aligned the root README H1 with the project documentation naming standard.
- Added MV3 runtime resilience rules to the contribution guide for future content-script, hotkey, background handoff, and long-lived tab work.
- Added bugfix scope discipline rules to the contribution guide so corrective work remains focused on the confirmed defect and avoids unrelated flow changes.
- Refined contribution code standards and development rules to clarify scope discipline, logging, recovery paths, business-rule preservation, documentation updates, and local validation expectations.
- Added the documentation title standard to the contribution guide and aligned root documents, manuals, and GitHub templates with the project-name-first heading convention.
- Added UI feedback and visual standards to the contribution guide, including the project palette for toasts, buttons, panels, tables, and tooltips.
- Clarified the contribution guide flows for bug reports and feature suggestions so users prepare evidence, scope, and the right channel before selecting an issue form.
- Added Codex CLI to the AI-assisted contribution tools list.

### Validation

- Confirmed extension compliance with `npm run check`.
- Confirmed automated tests with `npm test`.

---

## [2.8.185] - 2026-05-30

### Fixed

- Fixed extended image URL handling across the download pipeline so valid image URLs with query parameters, CDN suffixes, and wrapped variants are accepted when the corresponding support options are enabled.
- Bulk Image Download, One-click Download Icon, and manual download now normalize supported image URLs consistently, including cases such as `?format=jpg`, `?resize=...`, `?name=...`, and other CDN-style variants that still resolve to the same image asset.
- Filename inference now follows the normalized image URL so the saved file name remains consistent with the actual media source instead of the decorated URL wrapper.
- Restored the normal One-click post-save behavior so the source tab closes again after a successful save.

### Changed

- Reordered `Extended Image URL Support` in Options so it appears after `File system`, matching the current Settings Peek layout.
- Updated the `Extended Image URL Support` section emoji to `🔗`.
- Unified One-click overlay positioning so direct image pages and HTML pages use the same top-right placement logic.
- Kept the One-click flow focused on a manual, explicit download icon rather than expanding the clickable area to the full image.

### Documentation

- Updated the hotkey policy with browser shortcut assignment guidance for Edge, Opera, Brave, and Chrome-based shortcut managers in general.
- Documented that `Ctrl + Shift + M` for Image Inspector is confirmed in Brave and Edge, and may be intercepted by Opera depending on browser/profile configuration.
- Added the same browser-specific hotkey warning to the extended project overview under edge cases and warnings.
- Updated browser QA badges and browser testing status to reflect QA coverage on Brave, Microsoft Edge, and Opera One, and to clarify that Google Chrome has not been validated by the project QA process.
- Refreshed the Options page `How to Use & Optimize` quick reference so it reflects Extended Image URL Support, current workflows, Settings Peek, and active shortcut guidance.
- Clarified README installation steps with HTTPS/SSH clone commands, linked the Extended Project Overview Release Highlights, and expanded CONTRIBUTING setup steps for fork, clone, upstream sync, and PR branch creation.

### QA

- QA was completed on Microsoft Edge 148.0.3967.54 and Opera One 131.0.5877.24 with no failures reported in flows, downloads, hotkeys, or configuration behavior.
- No regression warnings were observed during the final review pass for the release branch.

---

## [2.8.184] - 2026-05-19

### 📄 Documentation

- Reworked the root `README.md` into a compact repository entry point.
- Preserved the previous long-form README as `docs/project-overview-extended.md`.
- Added the preview image reference to the compact README.
- Updated the documentation hub to link to the extended project overview.
- Removed partial Chrome and Edge testing badges from README documents.
- Restored footer badges in the compact README and replaced the `Code Atomic` badge with a modular coding badge.
- Added `Support the Project` and `Acknowledgements` sections to the compact README.
- Removed hardcoded current-version text from README documents; version validation now points to the GitHub Release badge, GitHub tags/releases, the root `VERSION` file, and `manifest.json`.
- Documented the official contribution flow: feature/chore branch -> `dev` -> `main` -> tag/release.
- Added development rules for modularity, testability, error handling, edge-case handling, performance awareness, and professional English in comments, logs, and user-facing messages.
- Added label taxonomy requirements for Issues, Pull Requests, and Discussions.
- Updated Pull Request, Issue Template, and Release Checklist guidance to enforce branch flow and descriptive repository labels.

### 🧪 Validation

- Added Node.js-based extension compliance checks for manifest validity, declared paths, version alignment, command limits, required permissions, and JavaScript syntax.
- Added `npm run check` and `npm test` commands for contributors.
- Added GitHub Actions workflow to run extension validation and compliance tests on PRs targeting `dev` and pushes to `dev` or `main`.
- Added case-sensitive validation for extension script references.
- Consolidated the extension runtime JavaScript under `scripts/` and normalized all extension script references accordingly.
- Added the MPL license header and inline guidance comments to the validation helper for consistency with the rest of the repository.
- Extracted shared Image Inspector download helpers into `scripts/utils.js` to reduce repetition in the background message handler without changing behavior.

---

## [2.08.182] - 2026-04-28

### 🚀 Overview

This release aligns the repository state with the published `v2.08.182` tag and keeps `main` as the stable release branch.

### 🔁 Changed

- Synchronized `dev` and `main` for the `v2.08.182` release flow.
- Confirmed the release version through the root `VERSION` file and `manifest.json`.

### 🧹 Maintenance

- Added repository hygiene exclusions for local logs and old version folders.
- Preserved the standard release path: feature/chore branch → `dev` → `main` → tag/release.

---

## [2.08.181] - 2026-03-12

### 🚀 Overview

This release focuses on **stability, consistency, and user feedback normalization** across all extension workflows.  
The internal toast engine has been standardized to ensure consistent messaging, minimum visibility timing, and predictable behavior across Bulk downloads, gallery extractors, Image Inspector, and manual download flows.

In addition, several runtime issues were corrected during QA validation of the new notification system.

---

### ✨ Added

- **Configurable Toast Minimum Visible Time**
  - New option allowing users to define how long toast notifications remain visible before replacement.

- **Deferred Toast Queue**
  - Implemented logic to prevent overlapping notifications when multiple events occur rapidly.

- **Canonical MID Toast Format**
  - Introduced standardized user feedback message format:
  
  ```html
  MID: <Functionality> started
  MID: <Functionality>: found N image(s)
  MID: <Functionality> completed
  ```

- **Settings Peek Integration**
  - Toast configuration values are now visible in the Settings Peek overlay.

---

### 🔁 Changed

- **Unified User Notification System**
  - All extension workflows now use the same toast engine implemented in `utils.js`.

- **Standardized Feedback Messages**
  - All user-facing messages follow the `MID:` prefix format.

- **Consistent Naming Across Flows**
  - Bulk download
  - Gallery (direct links)
  - Gallery (visual / no links)
  - Gallery (web-linked)
  - One-click download icon
  - Settings peek

- **Removed emoji usage in user notifications**
  - Emojis remain only in developer logs.

---

### 🐛 Fixed

- **Bulk Image Download crash**
  - Fixed `downloadedTotal is not defined` runtime error in `background.js`.

- **Incorrect Bulk image count**
  - Fixed use of `validatedUrls.length` on a `Set`, replaced with `validTabs.length`.

- **Visual Gallery incorrect success message**
  - Fixed condition where success toast appeared even when `chrome.runtime.lastError` occurred.

- **Toast timing inconsistency**
  - Fixed flows that ignored the configured minimum visible time.

- **Overlapping toast notifications**
  - Fixed race condition causing multiple notifications to stack.

- Fixed reliability issues in the **Web-linked Gallery extraction workflow (Alt+Shift+W)**:
  - improved grouping logic for sequential gallery pages
  - added fallback when similarity detection is too strict
  - ensured consistent handoff to the background extraction process

- Fixed false user-facing error message:
  - `MID: Failed to hand off the web-linked gallery to the background process`
  - caused by ephemeral **MV3 callback errors** during successful handoff

- Fixed duplicated default initialization of `enableClipboardHotkeys` in the background settings

### Improved

- Background service worker now **loads and logs the setting**:
  
  `Toast Minimum Visible Time (ms)`

  improving traceability of toast configuration during startup.

- Improved internal consistency of gallery messaging and runtime validation during QA testing.

### Internal

- Cleanup of configuration initialization logic.
- Minor stability improvements discovered during QA validation of **v2.08.180**.

---

### 🧹 Maintenance

- Version bump to **v2.08.178** during toast normalization stage.
- Version bump to **v2.08.179** after successful QA validation.
- Code cleanup across:
  - `imageInspector.js`
  - `injectSaveIcon.js`
  - `extractLinkedGallery.js`
  - `extractVisualGallery.js`
  - `extractWebLinkedGallery.js`
  - `clipboardHotkeys.js`

---

### 📄 Documentation

- Updated internal changelog to include the **toast engine normalization cycle**.
- Improved developer logs and traceability for notification events.

---

## [Unreleased] - 2025-12-12

### 🧩 Governance & Tooling

#### Added
- Introduced a fully standardized issue reporting system using GitHub Issue Forms (YAML) for:
  - Bug reports
  - Hotfixes (production-critical issues)
  - Investigations (pre-triage analysis)
  - Edge cases (non-blocking, context-dependent behavior)
  - Performance & stability reports
  - Documentation issues
- Added dedicated Issue Forms for:
  - Performance / Stability reporting
  - Documentation-related issues
- Added a centralized README for issue templates describing when to use each report type.

#### Changed
- Migrated legacy Markdown-based issue templates to structured Issue Forms where appropriate.
- Refined the Feature Request template to improve clarity, scope definition, and alignment with project principles.
- Normalized `.github/ISSUE_TEMPLATE/config.yml` contact links and security reporting entry.

#### Removed
- Removed deprecated Markdown issue templates after successful migration:
  - `bug_report.md`
  - `hotfix.md`
  - `investigation.md`

#### Notes
- Feature requests intentionally remain Markdown-based to preserve flexibility and exploratory discussion.
- Security vulnerabilities continue to be handled exclusively via the Security Policy and not through public issues.

---

## [2.08.149] - 2025-12-04

### 🚀 Overview

Polish and stability improvements to **Image Inspector Mode**, fixing tooltip behavior, unified icon styling, improved visibility on initial render, and correcting minor inconsistencies discovered while testing on real websites. One syntax error found in field tests was also resolved. A new edge case (`InspectorOverlayOffset`) has been documented for future treatment.

### ✨ Added

- Added a new documented edge case: **InspectorOverlayOffset**  
  (overlay misalignment in responsive, nested figure layouts). Pending treatment along with other inspector edge cases.

- Added guidance in README on how to inspect **Image Inspector logs** via DevTools Console, including how to filter inspector-specific events.

### 🔁 Changed

- Unified all **Image Inspector icons** (✖, ✚, –, ⛶, ⬅️, ➡️, 🔗, 💾, 🕵️) to follow the same hover and background color behavior used by the One-click Download icon.  
- Ensured icons render with consistent size and contrast on initial load (no more “blank until hover”).  
- Updated tooltips inside Image Inspector to a **custom tooltip element** using the extension color palette with proper fade-out behavior.  
- Improved alignment and centering of inspector icons using safer layout rules (`inline-flex`, centered alignment), eliminating the 1–2 px drift reported in some layouts.  
- README updated with revised Image Inspector documentation, visual behavior notes, tooltip usage, and clarity around Inspector logging.

### 🐛 Bug Fixes

- **injectSaveIcon.js**: Fixed duplicate declaration error  
  `Uncaught SyntaxError: Identifier 'debugLogLevelCache' has already been declared`  
  by removing redundant initialization and reusing the shared cache.

- **Image Inspector**: Fixed “sticky tooltip” issue where tooltips persisted after mouse leave due to conflicting lifecycle events inside Shadow DOM.

- **Image Inspector**: Fixed missing icon visibility on initial render (icons appearing white until hover).

- **Image Inspector**: Corrected minor positional drift in Inspector toolbar icons due to nested absolute-position stacking.

### 📄 Documentation

- Added new edge case: **InspectorOverlayOffset**, grouped with pending inspector edge cases (`NestedFigureResponsiveImg` and `DirectImageOverlayPosition`).  
- Expanded Image Inspector explanation in README:  
  - Icon behavior & sizing  
  - Tooltip improvements  
  - How to view inspector-level logs via DevTools  
  - Prefix/Suffix persistence note when reloading configuration via Peek Settings

### 🧹 Maintenance

- Removed redundant `mouseleave` listeners in `injectSaveIcon.js`.  
- Simplified icon hover logic across inspector and manual flows, improving atomicity and reducing DOM churn.  
- Defensive default handling for `allowExtendedImageUrls` to prevent `ReferenceError` in content scripts.  
- Cleaned small internal comments and aligned variable naming consistency in inspector helpers.

---

## [2.08.149] - 2025-01-28

All notable changes between **2.08.128** and **2.08.149** are listed here.

### ✨ Added

- **Image Inspector Mode** (F1–F3.1c):  
  Standalone image inspection layer activated with **Ctrl+Shift+M**, providing a non-intrusive, client-side way to inspect, preview, zoom, navigate and save single images directly from any webpage.
- **🕵️ Hover Overlay**:  
  Lightweight, dynamic overlay over valid images using event delegation. Zero layout shifts.
- **Inspector Panel (Peek-Styled)**:  
  Right-docked panel built using Shadow DOM, matching the Peek Settings UI (colors, spacing, fonts, border-radius).
- **Preview Frame (220px)**:  
  Includes ✚ Zoom In, – Zoom Out, and **⛶ Original Size** reset button with drag-to-pan support.
- **Image Navigation**:  
  Added **⬅️ Previous** and **➡️ Next** to cycle through all images in the page.  
  Updates preview, metadata and developer mode dynamically.
- **Dynamic Metadata & Developer Refresh**:  
  Structured two-column layout for displaying image dimensions, MIME, URL, description, title, and node attributes.
- **Dedicated Save Flow** (`imageInspectorSaveImage`):  
  Inspector now saves using its own background action with independent success/error handling.
- **User Feedback Integration**:  
  All success/error/info messages routed through `showUserMsgSafe()` and respect user preference.

---

### 🔁 Changed

- **Panel Layout**:  
  Sections reordered to: **Preview → Visible Metadata → Developer** (if enabled).
- **Button Placement (UX)**:  
  Prev/Next buttons moved next to **✚ / – / ⛶** to unify all visual controls in one row.
- **Actions Row Simplified**:  
  Now includes only: **🔗 Open full image** and **💾 Save image**.
- **Save Logic Separation**:  
  Removed legacy use of `manualDownloadImage`/`downloadImage` from Inspector and replaced with dedicated action.
- **Logging Consistency**:  
  All console output uses `logDebug(level, ...)` and respects global `debugLogLevel`.

---

### 🐛 Fixed

- **False "Could not start download" error**:  
  Correct handling of MV3 `"message port closed"` behavior; Inspector now treats it as silent success when appropriate.
- **Panel close behavior**:  
  Inspector panel no longer attempts to close tabs; tab shutdown is now handled exclusively in background.js.
- **Navigation safety**:  
  Reset zoom automatically on image change via `zoomResetBtn.click()`.

---

### 🧹 Maintenance

- **Cleanup on disable**:  
  `teardownImageInspector()` fully clears DOM overlays, listeners, shadow roots and cursor changes.
- **Option Live Sync**:  
  Inspector listens for changes to: enabled state, dev mode, close-on-save, feedback messages and debug level.
- **Privacy rules enforced**:  
  Local/blob/data URLs are hidden in metadata for security.

---

### 📄 Documentation

- Added detailed developer notes related to:
  - Image Inspector Mode lifecycle (activation, overlay, panel).
  - Zoom/pan behavior and boundaries.
  - Navigation system and metadata refresh logic.
  - Known edge cases:
    - **NestedFigureResponsiveImg**
    - **DirectImageOverlayPosition**

---


### Changed

- **Docs/Templates:** Updated `.github/ISSUE_TEMPLATE/feature_request.md` with improved structure and clarity.

---

## [2.08.127] - 2025-08-28

All notable changes between **2.07.159** and **2.08.127** are listed here.  

### ✨ Added

- **One-click download icon** (hotkey **Alt+Shift+I**): injects a floating download button over the highlighted image in the current page. Clicking the icon immediately downloads the image following the configured rules (minimum resolution, allowed formats, filename mode with prefix/suffix).
- **Extract Web-linked Galleries** (new flow).
- **Allow extended image URLs** (`:large`, `:orig`, etc. for Twitter/X, Pixiv).
- **Support for AVIF and BMP** image formats.

---

### 🔁 Changed

- **Popup UI** updated with a modern color palette.
- **Options** reorganized into clear sections (Galleries, Image Size, File System) with explicit defaults and ranges.
- **Badge color logic clarified and stabilized**:
  - **Green** (white numbers) → active bulk downloads.
  - **Yellow** → manual downloads in progress.
  - **Blue** → all downloads completed.
- **Minimum Chromium version requirement enforced**: v93+.
- README: removed the branch badge snippet to avoid stale branch indicators (no longer displayed on any branch).

---

### 🐛 Fixed

- **Async filename bug** in Bulk Download (resolved `undefined finalName` caused by async generation).
- **Badge reset issue** in Bulk Download (counter now accumulates properly and avoids early “Done” state).
- **Service Worker memory usage** optimized to prevent prolonged RAM consumption.

---

### 🧹 Maintenance

- **utils.js**
  - `logDebug` refactored with improved error handling and legacy support.
  - `closeTabSafely` enhanced using a `Set` to prevent duplicate closures.
  - Functions standardized with JSDoc comments and consistent formatting.
- **background.js**
  - Redundant validations removed and batch logic consolidated.
  - Listeners wrapped with `try/catch` for stability.
- **options.js**
  - Default values handling improved (e.g., `galleryMaxImages`).
  - Console logs standardized with `[Mass image downloader]` prefix.
- **General**
  - Code refactored for clarity and maintainability across modules.
  - Deleted `.github/workflows/branch-badge.yml` and removed the stray `.github/workflow/` folder. Discontinued the branch-badge automation. (No impact on extension runtime.)

---

### 📄 Documentation

- **README** updated to reflect:
  - Bulk Image Download improvements and stable badge behavior.
  - New/clarified gallery options and thresholds (`galleryMaxImages`, `gallerySimilarityLevel`).
  - Minimum Chromium version requirement (v93).
  - README: removed all references to `.gif` (feature set does not support GIF).
  - README: kept allowed formats strictly aligned with implementation — JPG/JPEG, PNG, WEBP, AVIF, BMP.
- - Updated **CONTRIBUTING.md**:
  - Removed outdated “Resources” section (no wiki available yet).
  - Added new **AI-Assisted Contributions** policy, clarifying responsible use of Copilot, ChatGPT, Gemini, and DeepSeek.
- **Issue templates**:
  - Fixed front-matter in `bug_report.md` and `feature_request.md` by replacing `description:` with required `about:` field (resolves GitHub error “About can't be blank”).
  - Cleaned `.github/ISSUE_TEMPLATE/config.yml` by removing invalid `issue_templates` section and leaving only valid `blank_issues_enabled` and `contact_links`.

---

## 🛠 Pull Request: Add CODEOWNERS file

### 🗂 CODEOWNERS Overview

This update introduces a `.github/CODEOWNERS` file that assigns `@sergiopalmah` as the designated Code Owner for the entire repository.

This change ensures that Pull Requests can be self-approved when necessary, while keeping branch protection rules active and compliant with GitHub's organizational workflows.

---

### 🛠 Maintenance

- **Added `.github/CODEOWNERS` file**  
  Declares `@sergiopalmah` as the repository's sole Code Owner.  
  Enables self-approval of Pull Requests under branch protection rules, while maintaining audit and control policies.

---

## [2.07.159] - 2025-05-18

### 🗂 Overview

This release focuses on robustness, fault-tolerance, and fine-grained control across all major workflows: **Bulk Image Download**, **Extract Visual Gallery**, and **Extract Linked Gallery**. Several enhancements improve script injection reliability, clipboard usage, image filtering performance, and badge update tracking. Logging across modules has been heavily enriched to support diagnostics and edge case transparency.

**Key highlights include:**

- 🔒 **Script execution protection**: Prevents gallery scripts from running multiple times simultaneously in the same tab.
- 🧠 **Smarter image validation**: Filters small or invalid images early via HEAD request and format validation, reducing processing time and memory use.
- 🚀 **Download rate control**: Uses dynamic delays and concurrency limits to ensure smooth and fast bulk downloading without overwhelming the browser.
- 📦 **Enhanced filename handling**: Applies consistent prefix/suffix/timestamp rules with character sanitization for cleaner file organization.
- 🧰 **Improved diagnostics with fine-grained logging**: Offers detailed logs by phase, including validations, downloads, errors, and badge updates.
- 👁️ **New View Settings (peek) mode**: Allows users to review current extension settings in a read-only view without navigating to the full Options page.
- 📘 **New documentation sections**: Shortcuts & Commands, Runtime Behavior, Peek Settings Mode, Use Cases, Donations, and Related Projects.

Several enhancements improve script injection reliability, clipboard usage, image filtering performance, and badge update tracking. Logging across modules has been heavily enriched to support diagnostics and edge case transparency.

---

### ✨ Added

- **Execution lock for gallery scripts**  
  Introduced runtime flags (`window.__mdi_extractVisualGalleryRunning`, `__mdi_extractLinkedGalleryRunning`) to avoid duplicated script execution within the same tab context.

- **Advanced clipboard support & fallback handling**  
  - Integrated permission checks for `navigator.permissions.query({ name: 'clipboard-read' })` and `document.readyState` validation before reading clipboard content.
  - Displays user feedback for unsupported or denied clipboard API contexts.

- **Pre-download HEAD request for image size validation**  
  Downloads are skipped early if `Content-Length` indicates a file smaller than 20 KB—avoiding unnecessary bandwidth and bitmap creation attempts.

- **Download concurrency queue with delay control**  
  Sequential processing of images now respects the user-defined `galleryMaxImages` rate (1–10) using dynamic delays in `handleExtractLinkedGallery` and `handleExtractVisualGallery`.

- **🆕 New "View Settings (peek)" functionality**  
  A keyboard shortcut (Ctrl+Shift+Y) or internal trigger now allows users to open a read-only summary of current configuration.  
  Useful for quickly verifying settings (e.g., prefix, suffix, filename mode, batch size) without modifying them or leaving the active tab.
  This mode is non-intrusive and does not affect the current workflow.
  The settings are displayed in a modal overlay with a close button.
  The modal is styled to match the extension's theme and includes a close button.

- **New "Extension Shortcuts & Commands" section in README**  
  Lists all available and planned hotkeys, including prefix/suffix clipboard shortcuts and performance presets.

- **New "Behavior When Navigating or Closing the Page" section**  
  Documents runtime behavior for all flows if the tab is closed or navigated away from.

- **New "Peek Settings Mode" section**  
  Describes the read-only settings overlay injected into tabs for quick reference.

- **New "Support the Project" and donation section**  
  Added PayPal link and messaging inviting user support.

- **New "Related Projects" section**  
  Includes link and description for the Unicode to PNG companion project.
  This project allows users to convert Unicode characters into PNG images, which can be useful for various applications, such as creating custom icons or graphics.
  The project is open-source and available on GitHub, encouraging collaboration and contributions from the community.  

---

### 🔁 Changed

- **Filename generation logic**  
  `generateFilename(...)` was reinforced to sanitize and apply formatting rules based on prefix/suffix/timestamp reliably and consistently across all modes.

- **User feedback message display**  
  Visual toast messages (`showUserMessage`) now include:
  - Background color based on message type (`#007EE3` or `#d9534f`)
  - Duration variation (`5s` for info/success, `10s` for errors)
  - Exception guards on DOM manipulation for display and removal

- **Log verbosity with debug levels (1–3)**  
  All scripts (`background.js`, `popup.js`, `options.js`, `utils.js`, etc.) implement fine-grained `logDebug(...)` calls categorized by:
  - Phase markers (BEGIN/END)
  - Validation steps
  - Download status
  - Errors and fallbacks
  - Final completion

- **Badge behavior fully restructured**  
  - Badge remains green (`#4CAF50`) during any ongoing download or gallery image processing.
  - Badge switches to blue (`#1E90FF`) only when all processing steps are completed (even across batches or delayed loops).
  - `updateBadge(...)` now includes text color control and cumulative update tracking.

- **README.md: structure and clarity improvements**  
  Overview rewritten with a more commercial and engaging tone. Typos corrected, redundant content removed, and content reorganized for better flow.

- **Clipboard Hotkeys documentation reorganized**  
  Moved full description to Options section and replaced duplicate in How It Works with a concise reference link.

- **Use Cases section rewritten**  
  Now includes marketing-focused use cases for researchers, designers, developers, and data engineers.

---

### ⚙️ Performance

- **Download concurrency and queue processing redesigned**  
  Introduced a rate-limited download queue to handle image downloads with precise concurrency control.  
  This eliminates blocking behavior and improves throughput in high-volume galleries (`galleryMaxImages` respected consistently).

- **HEAD-based early rejection for small images**  
  Added a lightweight HEAD request before bitmap decoding to discard images under ~20 KB.  
  Prevents costly `createImageBitmap(...)` calls and reduces unnecessary memory usage.

- **Script execution flags prevent redundancy**  
  Gallery scripts (`extractLinkedGallery.js`, `extractVisualGallery.js`) now use runtime flags to avoid duplicate injection and execution, particularly when clicking buttons multiple times or during rapid toggles.

- **Badge logic no longer blocks UI feedback**  
  The badge update function was refactored to allow asynchronous, cumulative updates without interrupting image processing logic.

---

### 🐛 Fixed

- **Image filtering with fallback**  
  - Enhanced path similarity fallback logic when dominant group is too small.
  - Automatically retries with lower threshold (–10%) if `galleryEnableFallback` is enabled.

- **`isAllowedImageFormat(...)` fallback correction**  
  In `extractLinkedGallery.js`, a safeguard fallback was added in case extension-based logic fails—reducing false negatives.

- **Silent download errors during clipboard injection**  
  Errors triggered by invalid clipboard context are now fully caught and logged, with user feedback shown conditionally if enabled.

- **Custom folder path sanitization**  
  `customFolderPath` values are cleaned via regex to avoid illegal filesystem characters before generating download paths.

- **Edge case tab validation**  
  Tabs missing valid image URLs, extensions, or resolution now trigger complete debug logs without interrupting the flow.

- **Uncaught `sendResponse` failures**  
  All asynchronous message handlers now safely wrap `sendResponse(...)` with `respondSafe(...)` to avoid runtime exceptions.

---

### 📁 Repository & Project Structure

- **Repository namespace updated**  
  The official repository location has moved from  
  `https://github.com/sergiopalmah/mass-image-downloader`  
  to  
  `https://github.com/del-Pacifico/mass-image-downloader`  

  All related repositories are now maintained under the GitHub organization **Del-Pacifico** for long-term collaborative development and community contributions.
  The original repository will remain available for historical reference.

---

## [2.07.139] - 2025-05-09

### 🗂 Overview

Version 2.07.139 introduces a major leap forward in both functionality and usability. This release focuses on power-user features, advanced image grouping logic, and an overall more resilient, flexible architecture.

Key highlights include:

- 🆕 A brand new extraction mode for web-linked gallery pages (`<a href="page.html"><img>`), including dynamic tab opening and in-page image icon injection.
- 🧠 Smart and fallback grouping for visual galleries, with user-defined similarity thresholds and group size enforcement.
- 📋 Global clipboard hotkeys for quick filename customization (`Ctrl+Alt+P` / `Ctrl+Alt+S`).
- 🔁 Flow renaming and internal modular refactors for consistency and separation of concerns.
- 📦 Fully enforced rate limits per second for gallery processing.
- 🧪 Detailed logging and runtime diagnostics with configurable debug levels.
- 💬 New visual user feedback messages and real-time status updates.
- 🎨 Refined UI/UX for both the popup and options page, including dynamic icons and color consistency.
- 📄 Full documentation rewrite, better onboarding, and a license migration from MIT to MPL-2.0.

This version prepares the foundation for scalable future improvements while preserving performance, privacy, and user control.

### ✨ Added

- **🖱️ Download Icon Injection over Images**  
  When using the *Web-Linked Gallery* extraction mode in `tab` mode, each opened page now displays a floating download icon directly over each valid image. This allows for manual selection and download of individual images.

- **📋 Clipboard Hotkeys**  
  Introduced `Ctrl+Alt+P` and `Ctrl+Alt+S` hotkeys that allow users to paste a prefix or suffix from the clipboard directly into the extension’s settings. The input is sanitized, validated, saved to storage, and acknowledged with a visual confirmation.

- **🔗 New Mode: Extract Web-Linked Galleries**  
  This new flow detects `<a href="page.html"><img>` structures, opens the linked pages in background tabs, and scans them for downloadable high-resolution images.

- **🧠 Smart Grouping Engine**  
  Visual galleries now group images using configurable path similarity thresholds. The user defines the minimum similarity percentage (default 70%) and minimum group size. Only the dominant group is processed.

- **🛟 Fallback Grouping**  
  If Smart Grouping fails to find a dominant group, the system automatically retries with a lower similarity threshold (e.g., 60%, 50%, etc.) until a match is found or minimum is reached.

- **📦 Per-Second Rate Limiting**  
  A new option `galleryMaxImages` allows users to define how many images per second are processed during gallery extraction (default: 3). Helps manage performance and avoid blocking.

- **📁 Download Folder Control**  
  The user may now choose between the system default download folder and a custom folder path (validated). Custom folders must exist or will be auto-created inside the system downloads directory.

- **📐 Advanced Image Filters**  
  Options for minimum image width and height now apply across all extraction flows, preventing invalid or placeholder downloads.

- **📋 User Feedback Messages**  
  Visual notifications (toast style) appear for success, progress, or error events during interaction. This behavior can be toggled on or off.

- **🧪 Log Levels**  
  New debug levels (0 to 3) control verbosity of console logs:
  - `0`: No logs
  - `1`: Core events
  - `2`: Verbose with warnings
  - `3`: Full trace, grouping logic, errors

- **📎 Toolbar Pinning Guide**  
  README now explains how to pin the extension icon in Brave, Chrome, or Edge.

### 🔁 Changed / Renamed

- **🧩 Flow Renaming and Reorganization**
  - `Bulk Image Download` → `Download Images in Open Tabs`
  - `Extract Gallery Images` → split into:
    - `Extract Galleries (with links)`
    - `Extract Galleries (without links)`
  - `Gallery Finder` → functionality merged into both extractors as Smart Grouping logic

- **UI Updates**
  - `popup.html` and `options.html` now show the extension icon beside the main title
  - New color palette applied
  - Descriptions improved with examples and default values

- **Settings Page Overhaul**
  - All options grouped under: File System, Clipboard Hotkeys, Galleries, Image Size, Notifications, Debugging
  - Includes grouped settings per extraction flow
  - Tooltips and field-level info texts added for clarity

- **Badge Behavior Improved**
  - Green while downloads are active
  - Blue only after all batches are done
  - Counter now persists across batch iterations

- **Naming Logic**
  - Now supports `prefix`, `suffix`, `both`, `timestamp`, or `none`
  - Input fields support clipboard paste and clear actions
  - Filename conflicts resolved using `conflictAction: 'uniquify'`

- **Validation Logic Enhanced**
  - All image candidates validated using `HEAD` and `createImageBitmap()` before download
  - Invalid dimensions, formats, or duplicates are skipped with detailed logs

### 🐛 Fixed

- **🧾 Filename Issue**  
  Bug where `finalName` was `undefined` due to missing async `await` in `generateFilename(...)` resolved.

- **🟢 Badge Counter Reset**  
  Resolved issue where the badge would reset or turn blue too early between batches.

- **📤 Duplicates in Bulk Mode**  
  Now filters out already-processed or unsupported images before download begins.

- **🔁 Infinite Retry Prevention**  
  Gallery fallback logic now aborts cleanly when fallback threshold is too low or no group found.

- **📋 Clipboard Hotkey Failures**  
  Errors due to "Extension context invalidated" now handled gracefully with logs.

- **🖼 Image Skip Conditions**  
  Improved detection of images with no `naturalWidth`, placeholder images, or missing attributes.

- **🧪 Options UI Issues**  
  Fixed cases where changes weren't applied immediately due to race conditions or storage errors.

### 📄 Documentation & License

- **README.md Completely Rewritten**
  - New sections: `Technical Design`, `Advanced Usage`, `Installation`, `Recommended Setup`, and `Toolbar Pinning`
  - All flows explained step-by-step
  - Visual feedback, download logic, badge colors and grouping fully documented

- **LICENSE**
  - Changed from MIT to Mozilla Public License 2.0 (MPL-2.0)
  - Source files include required MPL 2.0 headers
  - License section updated in manifest and README

- **CHANGELOG**
  - Now follows semantic format with `Added`, `Changed`, `Fixed`, `Docs`
  - Emojis indicate scope of each change

---

## [2.06.64] - 2025-04-14

### 🚀 Overview

This release focuses on stability, clarity, and functional consistency within the **Bulk Image Download** module. Several key behaviors have been improved, including badge accuracy, batch handling logic, and URL validation.

### ✨ Added

- **Batch Processing Control**: Introduced support for the `Max Images Per Batch` option within Bulk Image Download.
- **Looping Behavior**: Added `Continue from where it left off` toggle, allowing repeated batch cycles until all valid image tabs are processed.
- **Total Accumulator**: Implemented `totalProcessed` accumulator across batches to maintain badge consistency and track global progress.

### 🔁 Changed

- **Badge Handling Logic**:
  - Badge remains green during all active downloads.
  - Badge turns blue only once all images are processed (no longer per batch).
  - Counter is no longer reset between batches.

- **Download Flow**:
  - `handleStartDownload(...)` and `processValidTabs(...)` were refactored to separate batch logic from global flow control.
  - Parameters were added to support incremental downloads and badge updates with full continuity.

### 🛠 Fixed

- **Incorrect badge reset behavior** on each batch cycle.
- **Premature blue coloring** of badge before process completion.
- **Missing function reference**: Removed `isValidImageUrl` export and import which caused module load failure.
- **Redundant URL checks**: Ensured that only direct image URLs are evaluated using `isDirectImageUrl(...)` before validating format.

### 🧼 Code Quality

- Preserved original structure, logs, and formatting conventions.
- All logs and comments adhere to descriptive and traceable formats (`begin...end`).
- Inline documentation updated to match new parameters and control flow.

---

### 📄 Documentation Updates – README.md

#### ✅ Modified

- Updated the **version badge** to reflect the current version `2.06.64`.
- Rewrote the entire **Bulk Image Download** sections across:
  - `### 📸 Bulk Image Download`
  - `## 🚀 Features`
  - `## 🧩 How It Works`
  - `## ⚙️ Options Available`
- Adjusted descriptions to reflect:
  - Batch-based download flow.
  - Accumulative badge counter behavior.
  - Real-time feedback with green/blue badge logic.
  - Support for looped downloads with `Continue from where it left off`.

#### ➕ Added

- **New section:** `💡 Recommended Configurations`
  - Provides preconfigured settings for Low, Medium, and High performance systems.
  - Offers practical guidance on setting simultaneous downloads, batch size, and looping.
  - Helps users balance performance vs stability based on their machine specs.

---

## [2.06.63] - 2025-04-10

### 🚀 Enhancements

- **Bulk Image Download**
  - Badge now updates incrementally after each successful image download.
  - Badge background color is green (`#4CAF50`) during download, and switches to blue (`#1E90FF`) after completion.
  - Improved tab closure handling with safe callback validation (`closeTabSafely`).

### 🐛 Bug Fixes

- **Redundant Option Removed**
  - Removed `Image Preference` dropdown from the Options UI and associated logic. This field was redundant, as high-resolution filtering is inherently enforced in the Extract Gallery Images process.
- **Bulk Image Download**
  - Fixed `Assignment to constant variable` runtime error when parsing filenames.
  - Fixed `callback is not a function` error when calling `closeTabSafely()` without a callback.
- **Extract Gallery Images**
  - Ensured correct enforcement of all image selection rules: file format, minimum resolution, URL path similarity, and user-defined dimension thresholds.

### 🧰 Technical Improvements

- Improved consistency and structure of developer logging via `[Mass image downloader]:` prefix.
- Standardized access to DOM elements in options.js using descriptive variable bindings.
