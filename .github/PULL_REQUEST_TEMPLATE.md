# 🏔️ Mass Image Downloader – Pull Request

Thank you for contributing! Please fill this out so reviews stay fast, clear, and predictable.

---

## 📋 Summary

_Provide a concise summary of the changes introduced in this PR._

---

## 🔧 Type of Change

- [ ] Bug fix
- [ ] New feature
- [ ] Enhancement (non-breaking improvement)
- [ ] Code refactor (no behavior change)
- [ ] Documentation update
- [ ] Build/CI/Repo tooling
- [ ] Other (please describe):

---

## 🧪 Related Issues

_Reference any issues this PR addresses (e.g. Closes #42)._

- [ ] **Trivial Change:** This PR contains only minor fixes (typos, docs, accessibility) and intentionally skips the Issue requirement. *(Note: Ensure the PR title starts with `[Trivial]`)*

---

## 🧭 Branch Flow & Labels

- **Target branch:** `dev`
- **Source branch type:** `feature/*`, `fix/*`, `chore/*`, `docs/*`, `refactor/*`, or another focused branch name
- **Required labels:** `type:*`, `scope:*`, and applicable `behavior:*`, `dev:*`, `status:*`, or `priority:*`

---

## 🎯 Scope & Impact

- **User-facing change?** (UI/UX, settings, downloads behavior, output naming, docs)  
  - [ ] Yes
  - [ ] No
- **Affected modules/features:** (e.g., Bulk, Galleries, Image Inspector, Background SW, Options, Popup)
- **Expected behavior change:** (brief)

---

## ⚠️ Risk Assessment

- **Risk level:**
  - [ ] Low
  - [ ] Medium
  - [ ] High
- **Potential blast radius:** What could break?
- **Rollback plan:** How do we revert or mitigate if needed?

---

## ✅ Testing Performed

_Check what you actually ran._

**Automated checks:**

- [ ] `npm run check`
- [ ] `npm test`

**Browsers tested:**

- [ ] Brave: `version`
- [ ] Edge (Chromium): `version`
- [ ] Opera (Chromium): `version`
- [ ] Vivaldi (Chromium): `version`
- [ ] Chrome (Unsupported / At your own risk): `version`
- [ ] Other Chromium: `version`

**Steps verified (short list):**
1.
2.
3.

> **Note for Level B/C PRs:** Include filtered console logs with the `[Mass image downloader]` prefix.
> Example:
>
> ```text
> [Mass image downloader]: 🔄 Min width updated in cache: 250 → 800
> [Mass image downloader]: ✅ Settings loaded and applied.
> ```

**Tip:** QA evidence (logs, screenshots) can be added in PR comments after creation. The QA agent re-evaluates automatically when you comment.

---

## 📸 Screenshots / Recordings (if applicable)

_Add screenshots or screencasts to demonstrate UI/UX changes._

---

## 🧾 Documentation & Changelog (Required when user-facing)

- [ ] Documentation updated (README / docs/ manuals) if behavior, UI, or settings changed
- [ ] **CHANGELOG.md updated** for any user-facing change (this is required)
- [ ] No documentation/changelog needed (refactor/tooling only)

---

## ✅ Checklist

- [ ] This PR targets `dev` and follows `feature/chore branch -> dev -> main -> tag/release`
- [ ] Required repository labels were assigned (`type:*`, `scope:*`, and lifecycle/impact labels as applicable)
- [ ] The code follows the project’s style guide
- [ ] Local compliance checks pass, or any skipped checks are explained
- [ ] Changes are modular, focused, and testable
- [ ] Error handling and edge cases were considered, with clear logs or user-facing messages where appropriate
- [ ] CPU, memory, filesystem, and batch-processing impact were considered
- [ ] Code comments, logs, and user-facing messages use professional, approachable English
- [ ] I’ve tested this functionality locally in a supported browser
- [ ] I’ve reviewed and updated documentation where applicable
- [ ] I’ve added or adjusted relevant logging/debug output (no sensitive data)
- [ ] I’ve confirmed that no sensitive information is exposed in this PR
- [ ] MV3-friendly: no leaking listeners/timers; resources cleaned up appropriately (if relevant)

---

> For architecture, manuals, and configuration guidance, please refer to the `docs/` folder.
> For user-facing changes, `CHANGELOG.md` is the source of truth.
