# App Store Metadata Review — Claude Code skill

A Claude Code skill that reviews your **App Store Connect metadata** (app name, subtitle, keywords, description, promotional text, what's-new notes, screenshots, app previews, and in-app purchase metadata) against Apple's **App Review Guidelines** and flags likely rejection causes **before** you submit.

Metadata rejections (Guideline 2.3 and friends) are among the most common and most avoidable App Review failures — each one costs a full review cycle. This skill catches them up front.

## What it checks

- Character-limit overflows (name 30, subtitle 30, keywords 100, promo 170, description 4000)
- Keyword stuffing, pricing, and superlatives in the name/subtitle
- Competitor trademarks in name/keywords (e.g. naming Instagram/VSCO)
- "Coming soon" / beta / placeholder text (features that aren't in the build)
- Other-platform references (Android / Google Play)
- External-purchase steering (Guideline 3.1.1)
- Vague or non-compliant in-app purchase & subscription descriptions
- Missing Support / Privacy Policy URLs
- …and more, with a severity-bucketed report (🔴 Blocker / 🟡 Risk / 🟢 Polish) and concrete corrected copy.

## Installation

```bash
# 1. Clone this repo
git clone https://github.com/Saad-twinbit/appstore-metadata-review-marketplace.git

# 2a. Install globally (available in every project)
cp -r appstore-metadata-review-marketplace/skills/appstore-metadata-review ~/.claude/skills/

# 2b. …or install into a single project only
cp -r appstore-metadata-review-marketplace/skills/appstore-metadata-review your-project/.claude/skills/
```

Claude Code auto-discovers any folder containing a `SKILL.md` under `.claude/skills/`, so that's all there is to it — restart Claude Code and the skill is available.

## Usage

The skill triggers automatically when you ask things like *"review my App Store metadata"* or *"will this listing get rejected?"*, or you can run it explicitly:

```
/appstore-metadata-review
```

Point it at a `fastlane`/`deliver` `metadata/` folder, a metadata export, or just paste your listing text:

```
Review my App Store metadata before I submit:
<paste name, subtitle, keywords, description, IAPs…>
```

## Updating

Re-clone (or `git pull`) and copy again, overwriting the old folder:

```bash
cd appstore-metadata-review-marketplace && git pull
cp -r skills/appstore-metadata-review ~/.claude/skills/
```

## License

MIT — see [LICENSE](LICENSE). Author: Masudur Rahaman Saad.
