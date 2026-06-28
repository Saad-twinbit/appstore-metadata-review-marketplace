---
name: appstore-metadata-review
description: Reviews App Store Connect metadata (app name, subtitle, keywords, description, promotional text, what's-new notes, screenshots, app previews, and in-app purchase metadata) against Apple's App Review Guidelines to catch likely rejection causes BEFORE submission. Use this whenever the user is preparing an App Store / App Store Connect submission, finalizing or editing listing text, writing or revising a description/subtitle/keywords, planning screenshots, got (or wants to avoid) a metadata rejection, or asks to "check my metadata", "review my listing", "will this get rejected", or anything about Guideline 2.3 / accurate metadata. Trigger it even when the user doesn't name the guidelines explicitly.
allowed-tools: [Read, Write, Edit, Glob, Grep, AskUserQuestion, WebSearch]
---

# App Store Connect Metadata Guideline Review

Catch metadata problems that cause App Review rejections **before** the user submits. Metadata rejections (Guideline 2.3, plus parts of 1.x, 3.x, 4.x, 5.x) are among the most common and most avoidable — they cost a full review cycle each time, so a careful pass here saves the user days.

This skill reviews *listing metadata*, not app binary behavior. When you spot something that's really a binary/functionality concern (e.g. "the app must actually do what the screenshot shows"), flag it as a cross-check rather than silently passing it.

## Workflow

### 1. Gather the metadata
Collect whatever the user has. Don't block on missing fields — review what's present and note what you couldn't check. Fields to look for:

| Field | Apple limit | Notes |
|---|---|---|
| App name | 30 chars | Most scrutinized field |
| Subtitle | 30 chars | |
| Keywords | 100 chars total | Comma-separated, no spaces after commas (spaces waste the limit) |
| Promotional text | 170 chars | Editable without review |
| Description | 4000 chars | |
| What's New (release notes) | 4000 chars | |
| Screenshots | per-device sets | Must show the app in actual use |
| App previews | up to 3, 15–30s | Device-captured footage only |
| In-app purchase name / description | 30 / 45 chars | Reviewed separately from the app |
| Promotional image (IAP) | — | For promoted IAPs |

If metadata is in a file (a `.json` export, `fastlane`/`deliver` `metadata/` folder, a doc), read it. Otherwise ask the user to paste it, or use AskUserQuestion to collect the key fields if they're unsure what to provide.

### 2. Run the checks
Review every provided field against the checklist in `references/guidelines-checklist.md`. **Read that file** — it maps each guideline to concrete things to look for. Pay special attention to the high-frequency rejection causes called out below.

For each issue, determine **severity**:
- **Blocker** — will almost certainly cause rejection (e.g. exceeds character limit, names a competing platform, mentions a price in the app name, hidden/placeholder content).
- **Risk** — reviewer-dependent, often rejected (e.g. keyword stuffing in description, "best/#1" superlatives, vague IAP descriptions, beta/test language).
- **Polish** — won't cause rejection but weakens the listing or invites scrutiny.

### 3. Report findings
ALWAYS use this structure so the user can act fast:

```
# Metadata Review: [App Name]

## Summary
[1–2 sentences: overall submission risk, count of blockers/risks.]

## 🔴 Blockers (fix before submitting)
- **[Field] — [Guideline #]**: [what's wrong]
  - Why: [the rule and why Apple enforces it]
  - Fix: [specific corrected text or concrete action]

## 🟡 Risks (likely to draw a rejection)
[same format]

## 🟢 Polish (optional improvements)
[same format]

## Not checked
[Fields the user didn't provide, so they know the review's coverage.]
```

For every finding, give a **concrete fix** — ideally the rewritten text, not just "shorten this." When you propose replacement copy, respect the character limit and show the resulting count, e.g. `(28/30)`.

### 4. Offer the cross-checks
After the report, remind the user of the things metadata review *can't* verify but reviewers will: that screenshots/description match real in-app functionality, that all features in the description are reachable without a hidden code, that demo account credentials are provided if login is required, and that the privacy "nutrition label" matches actual data collection.

## High-frequency rejection causes (check these first)

These cause a large share of real-world metadata rejections — scan for them early:

1. **App name / subtitle keyword stuffing or pricing** (2.3.7) — no category terms, competitor names, "free", "#1", or prices in the name/subtitle.
2. **Description ≠ app reality** (2.3.1, 2.3.3) — no mention of features that aren't in the build, no "coming soon", no other-platform references ("also on Android").
3. **Screenshots not showing the app** (2.3.3) — no pure marketing/splash art, no lifestyle photos, no Android UI, no device frames that misrepresent.
4. **Vague or missing IAP descriptions** (2.3.2, 3.1.2) — subscriptions must state what's unlocked; auto-renewable subs have specific disclosure requirements.
5. **Competing-platform or external-purchase mentions** (3.1.1, 2.3.10) — don't tell users to buy elsewhere or name Google Play/Android.
6. **Beta / test / placeholder language** (2.3.1) — "beta", "test", "lorem ipsum", dummy URLs, or "TODO" anywhere in metadata.
7. **Trademark / IP in keywords or name** (5.2) — don't use other companies' brand names you don't own.
8. **Inaccurate age rating triggers** (1.x) — metadata describing mature content inconsistent with the rating.

When unsure whether current guideline wording still matches, use WebSearch against `developer.apple.com/app-store/review/guidelines/` rather than guessing — the guidelines are revised several times a year.
