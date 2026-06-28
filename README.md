<div align="center">

# 🛡️ App Store Metadata Review

**A Claude Code skill that reviews your App Store Connect metadata against Apple's App Review Guidelines — and flags likely rejection causes *before* you submit.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-skill-8A63D2.svg)](https://docs.claude.com/en/docs/claude-code)
[![Platform](https://img.shields.io/badge/platform-iOS%20%7C%20macOS%20%7C%20App%20Store-lightgrey.svg)]()
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](#-contributing)

</div>

---

## Overview

Metadata rejections (Guideline **2.3 — Accurate Metadata**, plus parts of 1.x, 3.x, and 5.x) are among the **most common and most avoidable** App Review failures. Each one costs you a full review cycle — often days.

This skill runs a structured pre-submission pass over your listing, buckets every issue by severity (🔴 **Blocker** / 🟡 **Risk** / 🟢 **Polish**), and gives you **concrete corrected copy** — not just "this is wrong."

---

## ✨ What It Checks

| Area | Guideline | Checks |
|---|---|---|
| **App name** | 2.3.7 | 30-char limit · pricing · superlatives ("#1", "Best") · keyword stuffing |
| **Subtitle** | 2.3.7 / 5.2 | 30-char limit · competitor names · pricing |
| **Keywords** | 2.3.7 / 5.2 | 100-char limit · competitor trademarks · wasted spaces · irrelevant terms |
| **Description** | 2.3.1 / 2.3.3 / 2.3.10 | "coming soon"/beta · other-platform refs · keyword dumps · external-purchase steering |
| **Promo text & What's New** | 2.3.12 | char limits · placeholder text · thin release notes |
| **Screenshots & previews** | 2.3.3 / 2.3.4 | must show real in-app UI · no Android frames · no price/competitor overlays |
| **In-app purchases** | 2.3.2 / 3.1.1 / 3.1.2 | char limits · vague descriptions · subscription disclosure requirements |
| **Privacy & legal** | 5.1.1 / 5.2 | missing Privacy Policy / Support URLs · trademark misuse · demo-account reminder |
| **Age rating** | 1.x | metadata vs. selected rating consistency |

Every finding comes with **why** Apple enforces it and a **ready-to-paste fix** with character counts.

---

## 🚀 Quick Start

Once installed, just ask Claude Code in plain language:

```
Review my App Store metadata before I submit:
<paste your name, subtitle, keywords, description, IAPs…>
```

…or point it at a fastlane/deliver `metadata/` folder, or run it explicitly with `/appstore-metadata-review`.

---

## 📦 Installation

```bash
# 1. Clone this repo
git clone https://github.com/Saad-twinbit/appstore-metadata-review-marketplace.git

# 2a. Install globally (available in every project)
cp -r appstore-metadata-review-marketplace/skills/appstore-metadata-review ~/.claude/skills/

# 2b. …or install into a single project only
cp -r appstore-metadata-review-marketplace/skills/appstore-metadata-review your-project/.claude/skills/
```

Claude Code auto-discovers any folder containing a `SKILL.md` under `.claude/skills/`. Restart Claude Code and the skill is live.

---

## 🗂️ Directory Structure

```
appstore-metadata-review-marketplace/
├── README.md
├── LICENSE
└── skills/
    └── appstore-metadata-review/
        ├── SKILL.md                      # workflow + high-frequency rejection causes
        └── references/
            └── guidelines-checklist.md   # field-by-field guideline checklist
```

The skill uses **progressive disclosure**: `SKILL.md` stays lean (it loads whenever the skill triggers), while the long guideline checklist is read only when a review actually runs.

---

## 📋 Example Output

```
# Metadata Review: PhotoMagic

## Summary
High rejection risk — 8 blockers, 5 risks. All fixable in metadata.

## 🔴 Blockers (fix before submitting)
- App name — 2.3.7: 48 chars (max 30) + pricing ("Free") + superlative ("#1")
  Fix: "PhotoMagic: Photo Editor" (24/30)
- Description — 3.1.1: steers users to "subscribe on our website"
  Fix: delete the line — digital subscriptions must use Apple IAP

## 🟡 Risks (likely to draw a rejection)
- What's New — 2.3.12: "Bug fixes." for a feature release
  Fix: list the real changes

## 🟢 Polish (optional improvements)
...
```

---

## 🔄 Updating

```bash
cd appstore-metadata-review-marketplace && git pull
cp -r skills/appstore-metadata-review ~/.claude/skills/
```

---

## 🤝 Contributing

Apple revises the App Review Guidelines several times a year. PRs that update the checklist in
[`guidelines-checklist.md`](skills/appstore-metadata-review/references/guidelines-checklist.md)
— with a link to the relevant guideline section — are very welcome. Open an issue first for larger changes.

---

## ⚠️ Disclaimer

This is an **unofficial** tool and is not affiliated with or endorsed by Apple. It encodes a human reading of the public [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/), which change over time and are applied at the reviewer's discretion. It reduces the odds of a metadata rejection — it does not guarantee approval. Always confirm against the current official guidelines.

---

## 📄 License

[MIT](LICENSE) © Masudur Rahaman Saad
