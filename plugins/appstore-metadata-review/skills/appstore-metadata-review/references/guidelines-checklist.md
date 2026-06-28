# App Store Metadata Guideline Checklist

Concrete, field-by-field checks mapped to Apple's App Review Guidelines. Use this as the working checklist during a review. Guideline numbers refer to the official App Review Guidelines (developer.apple.com/app-store/review/guidelines/); wording is paraphrased — verify current text with WebSearch when a finding hinges on exact phrasing.

## Table of contents
1. App name (2.3.7)
2. Subtitle (2.3.7, 2.3.8)
3. Keywords (2.3.7, 5.2)
4. Description (2.3.1, 2.3.3, 2.3.10)
5. Promotional text & What's New
6. Screenshots & app previews (2.3.3, 2.3.4)
7. In-app purchases & subscriptions (2.3.2, 3.1.1, 3.1.2)
8. Privacy & legal metadata (5.1.1, 5.2)
9. Age rating & objectionable content (1.x)
10. Support/marketing URLs & misc

---

## 1. App name (2.3.7)
- **≤ 30 characters.** Hard limit.
- No prices or pricing terms ("Free", "$2.99", "50% off").
- No category/keyword stuffing ("Photo Editor Filters Camera Pro Best").
- No competitor or platform names you don't own ("for Instagram", "Android").
- No "#1", "Best", "Top" superlatives — treated as unsubstantiated claims.
- No emoji or decorative unicode.
- A short brand descriptor is fine ("Bear — Notes"), but it must be accurate.

## 2. Subtitle (2.3.7, 2.3.8)
- **≤ 30 characters.**
- Same content rules as the name: no pricing, superlatives, competitor names, stuffing.
- Should summarize function, not repeat the name verbatim.

## 3. Keywords (2.3.7, 5.2)
- **≤ 100 characters total**, comma-separated.
- **No spaces after commas** — `photo,filter,edit` not `photo, filter, edit`. Spaces consume the 100-char budget for nothing.
- No competitor brand names or trademarked terms you don't own (5.2 — a common rejection).
- No category names already implied (e.g. "app", "free").
- No irrelevant terms (trending words unrelated to the app) — 2.3.7.
- Don't duplicate words already in the name/subtitle (Apple indexes those automatically; duplicates waste space — this is optimization, not a violation).

## 4. Description (2.3.1, 2.3.3, 2.3.10)
- **≤ 4000 characters.**
- Must describe only features that exist in the submitted build (2.3.1). No "coming soon", roadmap promises, or features behind unreleased flags.
- No references to other platforms ("Also available on Android/Google Play/web") — 2.3.10.
- No external purchase steering ("Subscribe on our website to save") — ties to 3.1.1.
- No keyword stuffing / repeated keyword lists at the bottom of the description (2.3.7) — a frequent reviewer flag.
- No unsubstantiated superlatives or fake urgency.
- No placeholder/beta/test language ("beta", "test build", "lorem ipsum", dummy text).
- Auto-renewable subscription details, if present in the description, must match the IAP setup (see §7).
- Contact/support info belongs in the support URL, not as the main pitch.

## 5. Promotional text & What's New
- **Promotional text ≤ 170 characters.** Editable without a new submission — good place for time-sensitive notes, but same content rules apply.
- **What's New ≤ 4000 characters.** Must describe actual changes in this version. "Bug fixes and performance improvements" alone is allowed but bland; if the release adds features, list them. No placeholder text. For significant changes Apple expects accurate release notes (2.3.12).

## 6. Screenshots & app previews (2.3.3, 2.3.4)
- Screenshots must show the **app actually in use** — real UI, not pure marketing art, splash screens, or lifestyle photography (2.3.3).
- No other-platform UI (e.g. Android status bars/navigation).
- Captions/overlays must not describe features the app lacks, name competitors, or mention prices.
- Title text burned into screenshots must not contradict the listing.
- App previews: device-captured footage of the app only, 15–30 seconds, no fabricated transitions or non-app content (2.3.4).
- Required device sizes must be provided; misrepresenting one device's UI as another is a violation.
- No "rate us 5 stars", fake notification, or fake review imagery.

## 7. In-app purchases & subscriptions (2.3.2, 3.1.1, 3.1.2)
- IAP display name **≤ 30 chars**, description **≤ 45 chars**.
- Each IAP description must clearly state **what the user gets** (2.3.2). Vague descriptions ("Premium", "Unlock") are commonly rejected.
- Auto-renewable subscriptions (3.1.2) require, in metadata/description and the binding the user sees:
  - Subscription title and length.
  - Price and price-per-unit if relevant.
  - A functional link to your Privacy Policy and Terms (EULA).
  - Clear statement that payment is charged to the Apple ID and auto-renews unless turned off.
- No steering users to purchase outside the app (3.1.1) — no "buy on our site", external payment links, or discounts-for-leaving-the-app language (note: reader/external-link entitlements are exceptions — verify if the user claims one).
- IAP promotional image (if a promoted IAP) must show the IAP content, not unrelated art.

## 8. Privacy & legal metadata (5.1.1, 5.2)
- **Privacy Policy URL** is required and must load (5.1.1). Apps with accounts/subscriptions especially.
- The **Privacy "nutrition label"** (data collection disclosures in App Store Connect) must match what the app actually collects — mismatches are a rejection and a removal risk.
- **Demo account / sign-in**: if the app requires login, App Review needs working credentials in the App Review notes, or the build is rejected as "unable to review." (Notes field, not public metadata, but check it's filled.)
- No use of Apple trademarks/branding implying endorsement (5.2.5).
- Don't use third-party content, logos, or brand names you lack rights to (5.2).

## 9. Age rating & objectionable content (1.x)
- Metadata text, screenshots, and previews must be appropriate for the selected age rating.
- No objectionable, defamatory, or discriminatory content in any field (1.1).
- If metadata describes mature themes (gambling, alcohol, violence), the age rating questionnaire must reflect them — inconsistency triggers rejection.

## 10. Support/marketing URLs & misc
- **Support URL** required and must resolve to a real support page (not a homepage placeholder, not a 404).
- Marketing URL optional but, if present, must work and match the app.
- Copyright field should name the actual rights holder.
- App category must match the app's real primary function (2.3.8) — a utility listed under Games, etc., gets flagged.
- Routing app coverage file, if a navigation app, must be valid.

---

## Severity quick-reference
- **Blocker**: character-limit overflow, competing-platform/external-purchase references, pricing in name, placeholder/beta text, non-functional required URL, IAP missing required subscription disclosures, screenshots not showing the app.
- **Risk**: keyword stuffing, superlatives, vague IAP descriptions, trademark terms in keywords, age-rating mismatches, thin What's New for a feature release.
- **Polish**: keyword duplication, weak subtitle, generic release notes, missing marketing URL.
