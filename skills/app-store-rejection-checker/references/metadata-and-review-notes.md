# App Store Connect metadata, review notes, and process mechanics

The store-listing and submission-form surface: what reviewers cross-check against the
binary, and how the review process behaves when something is rejected. Guideline
numbers verified against the live guidelines on 2026-10-17.

Contents:

1. [Metadata checks (2.3.x)](#metadata-checks-23x)
2. [Review notes checklist (2.3.1)](#review-notes-checklist-231)
3. [Demo account checklist (2.1)](#demo-account-checklist-21)
4. [Metadata Rejected vs binary rejection](#metadata-rejected-vs-binary-rejection)
5. [Review timing, expedited review, appeals](#review-timing-expedited-review-appeals)

## Metadata checks (2.3.x)

- **Accuracy (2.3, 2.3.1)**: the description, screenshots, and previews must match what
  the binary does. Cross-check every feature claim in the description against the code
  inventory from Step 2; flag claims with no implementation ("AI-powered" with no model
  or API call in the code, "community" with no UGC surface). Hidden, dormant, or
  undocumented features in the build are a 2.5.19 violation since October 2026
  (previously 2.3.1), with account termination named in the text; see
  static-checks.md section 13. 2.3.1(a) itself still makes misleading marketing,
  "whether within or outside of the App Store", grounds for removal.
- **IAP disclosure (2.3.2)**: if items, levels, or subscriptions require additional
  purchases, the description, screenshots, and previews must say so.
- **Screenshots (2.3.3)**: must show the app in use, not splash screens, login walls,
  or pure marketing art. Apple's 2.3.3 help page (linked from the guideline since
  October 2026) says App Review approves only submissions "where more than half of
  screenshots show the app in use" per device set; its best practices also ask that
  screenshots be updated with each version to match the current interface. Starting
  April 2027, submissions must also include iPhone Duo screenshots (Apple news,
  October 5, 2026).
- **Creative assets (2.3.14, since October 16, 2026)**: promotional assets for the
  product page header and search results (Asset Library in App Store Connect) are a
  separate surface from screenshots. Live text: they "must pertain to your app's
  content and functionality or overarching brand, follow standard metadata
  guidelines, and be appropriate for all audiences" and "should not include
  inappropriate content, references to other apps with an intent to mislead,
  unverifiable product claims, or specific or discounted pricing information."
  Apple's asset best practices page adds: no website URLs or copyright symbols, no
  Apple-designated recognitions (Editor's Choice, App of the Day, Apple Design Award),
  no logos or references to other platforms or marketplaces, and a 4+ rating for
  every asset regardless of the app's rating. Flag assets that show prices or
  discounts, award or ranking claims the developer cannot verify, competitor or
  other-platform names, or content above 4+. Rules:
  developer.apple.com/app-store/asset-best-practices/. If the developer confirms no
  creative assets are configured, say so in one line; if they were simply not
  supplied, mark 2.3.14 "not audited", since assets can exist in App Store Connect
  without being in the repo.
- **Age rating (2.3.6)**: answers must match the app's actual content and features.
  The questionnaire was overhauled in 2025 (see recent-changes.md): tiers are now 4+,
  9+, 13+, 16+, 18+ (displayed on OS 26 and later; older OS versions show the old
  tiers), answers were due by January 31, 2026, and the questionnaire asks how AI
  assistant and chatbot features affect the frequency of sensitive content. When
  checking answers, remember Messaging and Chat, User-Generated Content, and Social
  Media are separate questionnaire capabilities; chat without a UGC declaration is
  not automatically a mismatch. Real mismatch flags: a capability clearly present in
  the code but not declared (a social feed with no Social Media answer), or ad SDKs
  with no matching content descriptors.
- **Name and keywords (2.3.7)**: app name at most 30 characters; no pricing or
  irrelevant phrases in name, subtitle, or keywords. On trademarks, the rule targets
  **unauthorized** or discovery-gaming use (other developers' trademarks or popular
  app names used without permission or with no relevant content in the app), not
  every trademark reference. Naming a service the app legitimately integrates with
  is not itself a violation in the description; in the name, subtitle, and
  keywords, third-party names follow the per-field rule in the next bullet, in
  every locale including the primary one.
- **Localized names, subtitles, and keywords (2.3, 2.3.7, 4.1(c))**: run this for
  every locale, not only the primary one. Sources: one `fastlane/metadata/<locale>/`
  folder per locale (`name.txt`, `subtitle.txt`, `keywords.txt`), plus any `name`,
  `subtitle`, or `keywords` set in the `Deliverfile` or `Fastfile`; or the pasted
  per-locale fields from Step 2. A value set in config for a specific locale
  overrides that locale's file; a `default` value, from config or `default/`, fills
  every locale with no local file or config value for that field, so it never
  replaces a localized file but does replace text that exists only in App Store
  Connect. When a `default` value exists for a field, audit it as that field's value
  in every App Store Connect locale without its own local file or config value.
  Otherwise, locales that exist in App Store Connect but not in the repo are "not
  audited" unless the developer pastes them. A localized name is normal: App Store Connect's field description is "The
  localized name of your app", and nothing in the guidelines requires the same name
  in every storefront. A translation or a generic descriptor ("Budget Tracker" in
  the locale's language) is fine, and so is a brand the developer owns. Two passes.
  First, apply the per-field rules below to every locale on its own, so a problem
  shared by all locales is caught too. Second, compare each locale's name,
  subtitle, and keywords against the primary locale and list any word or phrase
  that is neither a translation, a generic description of what the app does, nor
  the developer's own brand; the finding asks the developer to look it up (is it a
  company, a product, a registered trademark?) and to trace where it came from. ASO
  tool keyword suggestions are one source of such phrases. Citations, from the live
  text: 2.3.7 says not to "pack any of your metadata with trademarked terms,
  popular app names, pricing information, or other irrelevant phrases just to game
  the system" and that subtitles should not "reference other apps"; 4.1(c): "You
  cannot use another developer's icon, brand, or product name in your app's icon
  or name, without approval from the developer"; 2.3.1(a) makes marketing an app
  "in a misleading way" grounds for removal. (5.2.1's "misleading, false, or
  copycat representations, names, or metadata" clause is limited to the "app
  bundle or developer name", so it does not reach a store-only localized title.)
  Ask three separate questions for each third-party name: is it relevant to what
  the app does; does the developer have permission to use it; and what does that
  field's own rule say. Per field, integration or not: name, another developer's
  brand needs that developer's approval (4.1(c)), and any other company's or
  product's name that has nothing to do with the app is an irrelevant phrase under
  2.3.7; subtitle, no reference to another app (2.3.7), and another company's
  name is held to the same irrelevance test as in the name; keywords, App Store
  Connect's keyword field help says "Names of other apps or companies aren't
  allowed", and localized keywords are searchable in every country or region where
  the App Store supports that language (localize-app-information help page).
  Permission settles 4.1(c) only: a name that makes the app read as a different
  kind of app (a trading or investing name on a budgeting app) is a 2.3 accuracy
  finding with or without a brand in it, and with or without the brand owner's
  approval. Confidence: name, review-risk for another developer's brand without
  stated approval, judgment-call with it, so ask the developer about permission
  before scoring; review-risk for an unrelated company's name or a name that
  describes a different kind of app; subtitle, review-risk for any reference to
  another app, permission or not, and for an unrelated company's name;
  keywords, review-risk for any other app's or company's name; judgment-call for a
  related, permitted company or product name in the subtitle that is not an app,
  and for a descriptor that may overstate the app. Rank these by the report's usual severity
  order; do not rank one down because it sits in a single secondary locale. One
  developer reported in November 2026 that a localized name carrying an unrelated
  trading company's name was the reason Apple gave for upholding an account
  termination (recent-changes.md, October 16, 2026 revision); that is one report,
  not a stated rule.
- **All-audiences metadata (2.3.8)**: icons, screenshots, and previews must be
  appropriate for a 4+ audience even when the app is rated higher; "for kids" wording
  is reserved for the Kids Category.
- **Rights to metadata materials (2.3.9, 5.2.1)**: no borrowed screenshots, brands, or
  celebrity imagery without permission.

## Review notes checklist (2.3.1)

Live text: "All new features, functionality, and product changes must be described with
specificity in the Notes for Review section." Good notes cover everything a reviewer
cannot infer from the binary:

- Demo credentials (below), including for each account tier if roles differ
- Setup steps to reach core functionality quickly
- Region-locked or geo-dependent content, and how to see it from the review location
- Required hardware or peripherals, and what happens without them
- Server-driven or remote-config behavior, explained rather than discovered: name
  the flags and experiments the reviewer may hit, what each variant shows, and
  confirm every variant is reachable in the submitted build (2.5.19 wants
  functionality "clear to end users and App Review"; a variant the reviewer cannot
  reach reads as undocumented)
- For medical apps with regulatory clearance: the link to that documentation (1.4.1)
- For VPN or licensed categories: license information where a territory requires it

## Demo account checklist (2.1)

A broken login for the reviewer is functionally a completeness rejection. Verify:

- A demo account exists for every login-gated flow, is filled with realistic content
  (not a blank state), and its credentials are in App Review Information
- Credentials tested on a clean device shortly before submission
- 2FA or OTP flows: the code or bypass is supplied in the notes; a code sent to a
  phone the reviewer does not have is a rejection generator
- The backing server and staging environment stay up for the whole review window
- If credentials legally cannot be provided, a demo mode needs prior arrangement with
  Apple; do not assume it silently substitutes

## Metadata Rejected vs binary rejection

- **Metadata Rejected** concerns only the store listing (text, images, review
  information). Fix the flagged fields and resubmit; the same binary is reused, no new
  upload needed.
- A general **Rejected** verdict does not by itself require a new build; the
  remediation determines that. Rejections resolved by fixing metadata, App Review
  Information, demo access, or a backend issue can be resubmitted on the same binary;
  a new upload is required when the fix is in the binary itself (crashes, missing
  features, code-level violations) or when the upload was refused as **Invalid
  Binary**.
- Either way the submission lands in an "Unresolved Issues" state: remove the rejected
  item to let the rest proceed, or fix and resubmit, and reply in the same App Store
  Connect message thread.
- **A hidden-functionality warning is not an ordinary rejection.** Developers in
  2026 quote a Guideline 5.6 message saying "the app contains features that appear
  to have been intentionally hidden during the review process", framed as "a pattern
  of unusual behavior with the app that is commonly associated with fraudulent
  activity" (developer.apple.com/forums/thread/848576, September 2026, the
  developer's quotation). 5.6's live text says the account "will be terminated" for
  conduct outside the Code of Conduct, and the guidelines' "After You Submit"
  section says to "use App Store Connect to communicate directly with the App
  Review team" about a rejection. Advice, not Apple policy: start right away by
  auditing every locale's metadata as well as the binary and preparing fixes for
  what you find; that work does not wait on Apple. When the message does not name
  the feature, reply in the message thread and ask which feature, screen, or
  configuration Apple means, but do not hold the fixes on the answer: the developer
  in that thread reports asking directly and getting the same templated text back.
  When the message does name it, fix it. Either way, whether a fix needs a new
  build follows the rule above: a change in the binary needs a new upload, while a
  fix to metadata, App Review Information, demo account access, or server-side
  configuration (a demo account missing the role that unlocks a feature) can go
  back on the same binary. Say in the reply what changed and why. In the case a developer reported in November 2026, a fix-and-resubmit
  (remote config removed, new build sent) was followed two to three days later by
  a termination notice. That sequence does not show the resubmission caused the
  termination, and the same account also had misleading metadata. The developer's
  view that pushing the update was the mistake is their own guess; Apple's later
  questions were about the localized metadata and the config. Details:
  recent-changes.md, October 16, 2026 revision.

## Review timing, expedited review, appeals

- Apple's published figure (developer.apple.com/distribute/app-review/): "90% of
  submissions are reviewed in less than 24 hours." Treat it as a target, not a
  promise: 2026 community reports show wide variance (multi-day waits, especially for
  Mac apps and new accounts). Never present a guaranteed turnaround.
- **Expedited review** can be requested (developer.apple.com/contact/app-store/,
  expedite topic) for a critical bug fix in the live version (with repro steps) or a
  genuinely time-sensitive event. Routine releases do not qualify, and repeated
  misuse gets future requests denied.
- **On rejection**: reply in the Resolution Center first; a phone call can be
  requested. An App Review Board appeal must argue specific compliance and is limited
  to one appeal per rejected submission. If unrelated new issues surface during a
  bug-fix review, Apple may offer to let the current submission through and defer the
  new issues to the next one; that offer arrives in the message thread.
