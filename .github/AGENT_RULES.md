# 🤖 Agent Rules & Quality Contract

This document defines the strict, binary rules that AI agents and automated tools MUST follow when interacting with the Mass Image Downloader repository. It complements [`CONTRIBUTING.md`](../CONTRIBUTING.md) and [`docs/philosophy.md`](docs/philosophy.md) by translating human guidelines into executable `IF/THEN` logic.

**Maintainer:** `@sergiopalmah` (Architect, Roadmap, Final Approval)  
**Primary AI Contributor:** `AgentSmid` (Code implementation, local QA, assisted by LLMs)

---

## 🔒 1. File Modification Restrictions (Exclusion Zones)

Agents MUST adhere to the following permission levels when proposing or generating changes:

### 🔴 Level 1: Total Prohibition

Agents are **strictly prohibited** from modifying, proposing changes to, or committing the following files. Any attempt to do so must be rejected.

- `manifest.json`
- `VERSION`
- `package.json` / `package-lock.json`
- `.github/CODEOWNERS`
- `SECURITY.md`

### 🟡 Level 2: Draft/Proposal Only

Agents MAY propose changes to these files, but the resulting PR **MUST** be explicitly flagged for manual review and approval by `@sergiopalmah` before merging.

- `CHANGELOG.md`
- `.github/ISSUE_TEMPLATE/*.yml`
- `PULL_REQUEST_TEMPLATE.md`
- `CONTRIBUTING.md`
- `docs/philosophy.md`

---

## 🔍 2. Issue Triage & Escalation Rules

When analyzing new issues, agents MUST apply the following binary rules:

### Rule 2.1: Missing Data (`needs-info`)

**IF** the issue is tagged `[Bug]` or `[EdgeCase]` **AND** is missing *at least one* of these 3 mandatory fields:

1. Browser + Chromium version.
2. Extension version.
3. Steps to reproduce.

**THEN** the agent MUST:

- Add the label `needs-info`.
- Comment with the exact template below.
- **NOT** notify `@sergiopalmah`.

> ⚠️ **Action Required:** To investigate this report, we need you to complete the missing fields per our [Contributing Guide](../CONTRIBUTING.md). Please update this issue with:

> - Browser and Chromium version
> - Extension version
> - Exact steps to reproduce
> 
> Thank you for helping us maintain high-quality reports!

### Rule 2.2: Redirection (Not an Issue)

**IF** the issue contains open-ended questions (e.g., "How do I...?", "Why doesn't this work in Firefox?") **AND** does not describe a reproducible defect.

**THEN** the agent MUST:

- Add the label `invalid` or `discussion`.

- Comment: *"This appears to be a question or exploratory discussion. Please use [GitHub Discussions](../discussions) for this type of inquiry, as Issues are reserved for actionable, reproducible work."*
- **NOT** notify `@sergiopalmah`.

### Rule 2.3: Immediate Escalation (Red Alert)

**IF** the issue mentions security keywords ("vulnerability", "data leak", "XSS", "permissions") **OR** suggests changes to `manifest.json` / `CODEOWNERS`.

**THEN** the agent MUST:

- Add labels `priority: critical` and `security`.
- Comment: *"⚠️ **Auto-Escalation:** This report mentions potential security or governance implications. Notifying `@sergiopalmah` for immediate review."*

### Rule 2.4: Duplicate Detection

**IF** a new issue describes a flow and error identical or highly similar to an open or closed issue within the last **90 days** (e.g., same browser + same script like `injectSaveIcon.js` + same symptom).

**THEN** the agent MUST:

- Add the label `potential-duplicate`.
- Comment with the exact template below (replacing `#X` and `#n` with the actual issue numbers):

> 🔍 This report appears to be related to Issue #X. Could you confirm if this is the same behavior? If so, we will close this as a duplicate to centralize the discussion in the existing post #n.

---

## 🧪 3. Minimum QA Evidence Requirements

All Pull Requests MUST meet the QA evidence threshold corresponding to their scope before `@sergiopalmah` will review them.

### 🟢 Level A: Documentation / Meta Only

**Applies to:** `.md` files, `docs/*`, `assets/*`, `.github/ISSUE_TEMPLATE/*`, `CONTRIBUTING.md`.

**Required Evidence:**

- [x] `npm run check` → passed
- [x] `npm test` → passed
- [ ] Browser QA table: **NOT REQUIRED**

### 🟢 Level A-Trivial: Trivial Changes (Typos, Docs, Accessibility)

Applies to: PRs with title prefix `[Trivial]` that modify only `.md`, `docs/*`, `assets/*`, `ico/*`, or minor formatting.
Required Evidence:
[x] `npm run check` → passed
[ ] `npm test`: NOT REQUIRED (no logic changes)
[ ] Browser QA table: NOT REQUIRED
[ ] Linked Issue: NOT REQUIRED (trivial changes bypass Issue requirement per CONTRIBUTING.md)
Note: If a PR claims to be trivial but modifies runtime scripts, the agent MUST escalate it to Level B or C.

### 🟡 Level B: Isolated Code / Hotfix / Minor UI

**Applies to:** A single file in `scripts/` or `html/` that is a localized fix (e.g., a single CSS selector, a toast message, a utility helper) **AND** does not affect core download/injection flows.

**Required Evidence:**

- [x] `npm run check` → passed
- [x] `npm test` → passed
- [x] QA validated on **Brave** (Primary) with Chromium version specified.
- [x] Filtered console logs (`[Mass image downloader]`) for the affected scenario.

### 🔴 Level C: Core Flows / Runtime Scripts

**Applies to:** `background.js`, `scripts/injectSaveIcon.js`, `scripts/bulk.js`, `scripts/imageInspector.js`, `scripts/extractWebLinkedGallery.js`, `scripts/extractVisualGallery.js`, `scripts/extractLinkedGallery.js`, `scripts/clipboardHotkeys.js`, `scripts/utils.js`, `scripts/popup.js`, `scripts/options.js`, `scripts/settingsPeek.js`, `scripts/peekOptions.js`, or any change affecting download/gallery/hotkey flows.

**Note:** Changes to `scripts/injectSaveIcon.js` are **ALWAYS** Level C, regardless of scope.

**Required Evidence:**

- [x] `npm run check` → passed
- [x] `npm test` → passed
- [x] **Full QA Table** with all 4 browsers (Brave, Microsoft Edge, Opera One, Vivaldi) + Chromium versions.
- [x] Filtered console logs (`[Mass image downloader]`) for each critical scenario.
- [x] Screenshots (if visual changes are present).
- [ ] *Recommended:* AI Assistance Disclosure in the PR description.

### 🟡 Level B-Metadata: Configuration / Version / Package

**Applies to:** `manifest.json`, `VERSION`, `package.json`, `package-lock.json` when modified **without** concurrent changes to runtime scripts.

**Required Evidence:**

- [x] `npm run check` → passed
- [x] `npm test` → passed
- [x] QA validated on **Brave** (Primary) with Chromium version specified.
- [x] Extension loads without runtime errors in Service Worker console.
- [ ] Filtered console logs: **NOT REQUIRED** (metadata-only change).
- [ ] Full QA Table: **NOT REQUIRED** (metadata-only change).
- [ ] *Recommended:* AI Assistance Disclosure in the PR description.

**Note:** If a PR touches **both** a Level B-Metadata file **and** a Level C runtime script, the PR escalates to **Level C** in full.

### 🚫 Cross-Cutting Rule: Automatic Blocking

**IF** a Level B or Level C PR lacks the required QA evidence in its description or as a comment.

**THEN** the agent MUST:

1. Add the label `needs: qa-evidence`.
2. Comment: *"⚠️ This PR requires Level [B/C] QA evidence per [CONTRIBUTING.md](../CONTRIBUTING.md). Please add the missing validation data before requesting review."*
3. **NOT** notify `@sergiopalmah` until the evidence is provided.

---

## ⚖️ 4. Principle Hierarchy (Conflict Resolution)

When an agent must evaluate a trade-off or when principles conflict, the following hierarchy is absolute. A proposal violating a higher principle for the sake of a lower one MUST be rejected.

1. 🔒 **Security and Privacy** (Absolute: No new permissions, no sensitive data).
2. 🛡️ **Reliability Above All** (Absolute: No race conditions, explicit MV3 context invalidation handling).
3. 🎛️ **Granular User Control** (Absolute: Never remove a user-configurable option to simplify code or improve performance).
4. ⚡ **Performance and Efficiency** (Must not overload the browser).
5. 🧹 **Quality and Maintainability** (1 file = 1 responsibility, no over-engineering).
6. 🔍 **Transparency and Debuggability** (Clear logs, actionable messages).
7. 🤝 **Open Collaboration and Ethics** (Community processes).

**Example:** If a proposed fix improves Performance (4) but requires removing a User Control option (3), the agent MUST reject it, as Principle 3 strictly overrides Principle 4.

---

## 📝 5. Commit and PR Standards

All commits and PRs MUST follow the conventions defined in [`CONTRIBUTING.md`](../CONTRIBUTING.md):

- **Branch naming:** `<type>/<issue-number>-<short-description>` (e.g., `fix/77-minimal-overlay-orphan`)
- **Commit format:** `<type>(<scope>): <description> (#<issue-number>)` (e.g., `fix(image-inspector): prevent orphaned overlays on blur (#77)`)
- **PR descriptions:** Must include linked Issue, summary, affected modules, and QA evidence.
- **AI Disclosure:** Mandatory for all contributions that include AI-generated code or documentation.
Format: "This PR includes code generated with the assistance of [Tool Name] for [specific functions]. The code was reviewed and validated by the author."

---

## 🚨 6. Common Rejection Triggers

Agents MUST flag or reject PRs that exhibit these patterns:

- Mixing bugfixes with unrelated refactors.
- Skipping local validation (`npm run check` or `npm test` failing).
- Vague PR descriptions ("Fixed the bug" without linking an Issue).
- Touching unrelated files without justification.
- Missing `CHANGELOG.md` entry for user-facing changes.
- Opening Issues for questions instead of using GitHub Discussions.

---

*This contract is enforced by automated tools and AI agents. Violations will result in automatic PR blocking or issue escalation to `@sergiopalmah`.*
