# Static checks: the mechanically verifiable surface

Checks that can be decided from files in the repository: build settings, plists,
entitlements, lockfiles, and source. Guideline numbers were verified against the live
guidelines on 2026-11-05 (text dated October 16, 2026); re-verify against the Step 1
fetch when citing them.

Evidence standard for **validator-certain** (defined in SKILL.md Step 6): the upload
validators run against the built product, not the repository. Conditional compilation,
unused targets, files excluded from the shipping target, and packaging-time manifests
can all make source or lockfile evidence wrong about what ships. So a finding reaches
validator-certain only when the evidence reflects the merged shipping target: an
archive, `.app`, or `.ipa`, or build settings resolved for that target. From source and
lockfiles alone, report the same finding with the marked sub-form from SKILL.md Step 6:
`review-risk (validator-blocking if shipped as-is; needs build verification)`. The
sub-form is the review-risk level with a qualifier, not a fourth confidence level.

Contents:

1. [Permission purpose strings](#1-permission-purpose-strings)
2. [Privacy manifest (PrivacyInfo.xcprivacy)](#2-privacy-manifest-privacyinfoxcprivacy)
3. [Entitlements consistency](#3-entitlements-consistency)
4. [Login services (4.8)](#4-login-services-48)
5. [Export compliance](#5-export-compliance)
6. [Payments and IAP wiring (3.1.x)](#6-payments-and-iap-wiring-31x)
7. [Account deletion (5.1.1(v))](#7-account-deletion-511v)
8. [App Tracking Transparency (5.1.2(i))](#8-app-tracking-transparency-512i)
9. [Analytics consent (5.1.1(ii))](#9-analytics-consent-511ii)
10. [Third-party AI data flows (5.1.2(i))](#10-third-party-ai-data-flows-512i)
11. [Web-wrapper fingerprints (4.2)](#11-web-wrapper-fingerprints-42)
12. [Dynamic code and deprecated APIs](#12-dynamic-code-and-deprecated-apis)
13. [Hidden, dormant, and undocumented features (2.5.19)](#13-hidden-dormant-and-undocumented-features-2519)
14. [Ratings prompts (5.6.1, 3.2.2(x))](#14-ratings-prompts-561-322x)
15. [Near-duplicate app targets (4.3(a))](#15-near-duplicate-app-targets-43a)

## 1. Permission purpose strings

Missing purpose strings are rejected by Apple's automated upload validation ("Missing
purpose string" / ITMS-90683). The validation fires even when the triggering API is
reached only through a linked third-party SDK, not the app's own code, so check
dependencies, not just source. A confirmed miss is **validator-certain** only when the
trigger is confirmed in the shipping target (see the evidence standard above); from
source or lockfile evidence alone, report it as review-risk needing build
verification.

Method: list linked frameworks and pods (`Podfile.lock`, `Package.resolved`, project
build phases), grep source for trigger APIs, then confirm the merged Info.plist (the
`Info.plist` files plus any `INFOPLIST_KEY_*` build settings in `project.pbxproj`)
contains a **present and non-empty** matching key. An empty or boilerplate string
("This app needs camera access") passes validation but is a review-risk under 5.1.1:
the string must explain the actual use.

| Info.plist key | Trigger APIs / frameworks |
|---|---|
| `NSCameraUsageDescription` | `AVCaptureDevice`, `UIImagePickerController` (camera source), AVFoundation capture |
| `NSMicrophoneUsageDescription` | `AVAudioSession` recording, `AVCaptureDevice` audio |
| `NSLocationWhenInUseUsageDescription`, `NSLocationAlwaysAndWhenInUseUsageDescription` | CoreLocation, `CLLocationManager` |
| `NSPhotoLibraryUsageDescription` (read), `NSPhotoLibraryAddUsageDescription` (write-only) | direct PhotoKit library access: `PHPhotoLibrary`, `PHAsset` fetches, but **not** `PHPickerViewController` (see note below) |
| `NSContactsUsageDescription` | Contacts, ContactsUI |
| `NSUserTrackingUsageDescription` | AppTrackingTransparency, `ATTrackingManager.requestTrackingAuthorization`, SDKs configured to use the IDFA (SDK presence alone is not proof; check the configuration) |
| `NSHealthShareUsageDescription`, `NSHealthUpdateUsageDescription` | HealthKit, `HKHealthStore` |
| `NSBluetoothAlwaysUsageDescription` | CoreBluetooth, `CBCentralManager`, `CBPeripheralManager` |
| `NSFaceIDUsageDescription` | LocalAuthentication with Face ID biometry |
| `NSSpeechRecognitionUsageDescription` | Speech framework, `SFSpeechRecognizer` |
| `NSCalendarsFullAccessUsageDescription`, `NSRemindersFullAccessUsageDescription` | EventKit |

The table is the common core, not the full list; if the code uses a permission-gated
API not listed here, check Apple's documentation for the matching key.

Picker exemption: `PHPickerViewController` (and the SwiftUI `PhotosPicker`) runs out of
process and requires **no** photo-library purpose string or permission. An app whose
only photo access goes through the picker should not be flagged for a missing
`NSPhotoLibraryUsageDescription`; only direct PhotoKit library access triggers it.
Similarly, `UIImagePickerController` with the photo-library source no longer requires
the key, but its camera source still requires `NSCameraUsageDescription`.

## 2. Privacy manifest (PrivacyInfo.xcprivacy)

Enforced at upload since **May 1, 2024**: apps using "required reason" APIs must declare
an approved reason in a privacy manifest, or App Store Connect refuses the upload
(source: developer.apple.com/news/?id=3d8a9yyh). Findings here are **validator-certain**
only when the API use is confirmed in the shipping target (evidence standard at the top
of this file); use in source or a lockfile dependency alone is review-risk needing
build verification, since the code may not be compiled into the submitted binary.

Manifest structure (root plist keys):

- `NSPrivacyTracking` (bool) and `NSPrivacyTrackingDomains` (array; must be non-empty
  when tracking is true)
- `NSPrivacyCollectedDataTypes` (array of dicts: type, linked, tracking, purposes)
- `NSPrivacyAccessedAPITypes` (array of dicts: category + reason codes)

Required-reason API categories and their triggers:

| Category | Triggered by |
|---|---|
| `NSPrivacyAccessedAPICategoryFileTimestamp` | file creation/modification date APIs on `FileManager`/`NSURL`, `stat` family |
| `NSPrivacyAccessedAPICategoryUserDefaults` | `UserDefaults` / `NSUserDefaults` |
| `NSPrivacyAccessedAPICategorySystemBootTime` | `ProcessInfo.systemUptime`, `mach_absolute_time` |
| `NSPrivacyAccessedAPICategoryDiskSpace` | volume capacity keys, `systemFreeSize`, `statfs` |
| `NSPrivacyAccessedAPICategoryActiveKeyboards` | `UITextInputMode.activeInputModes` |

Checks:

1. Any category's API used but not declared in `NSPrivacyAccessedAPITypes`: upload
   will be flagged (missing API declaration). Scan the app's own source and any
   dependency source actually present in the repo (vendored SDKs, checked-in package
   sources). Linked SDKs usually cannot be scanned from a bare repository: SPM
   checkouts live in DerivedData, and CocoaPods sources may not be committed. For
   those, the check falls to Xcode's archive upload validation; say so in the
   report's "Not checked" section rather than implying the SDK half was scanned.
2. Reason codes: do not validate codes from memory. Fetch the current approved list
   from Apple's "Describing use of required reason API" page
   (developer.apple.com/documentation/bundleresources/describing-use-of-required-reason-api
   and its per-category subpages) and check declared codes against it. Examples of
   currently valid codes: `C56D.1` (UserDefaults), `35F9.1` (SystemBootTime). These
   pages are rendered client-side, so a plain fetch may return an empty shell. When
   it does, fall back to a web search for the code, corroborated by a primary source
   (an Apple page or an Apple staff forum answer); if no corroboration is found,
   state in the report that declared reason codes were not validated this run.
3. Third-party SDKs on Apple's commonly-used-SDKs list must ship their own privacy
   manifest, and the **signature** requirement applies to SDKs added as binary
   dependencies (XCFrameworks), not to those compiled from source. A lockfile entry
   names the dependency but proves nothing about what manifest or signature ends up in
   the bundle; treat it as a prompt to inspect the resolved artifact (the checked-out
   package or downloaded XCFramework, or the built app), not as evidence in itself.
   The list is linked from the same Apple page.
4. `NSPrivacyTracking` true with empty `NSPrivacyTrackingDomains`, or tracking SDKs
   present with `NSPrivacyTracking` false: inconsistency worth flagging (review-risk).

An app with no manifest at all and no required-reason API use is not automatically
rejected; flag it as a gap only when triggers exist.

## 3. Entitlements consistency

Read `*.entitlements` and, when a built product is available,
`codesign -d --entitlements :- <App>.app`.

- `aps-environment` present but no push registration in code
  (`registerForRemoteNotifications`, `UNUserNotificationCenter`), or push code present
  with no entitlement: the latter is flagged by upload validation ("Missing Push
  Notification Entitlement").
- Entitlements that the code never justifies: cleanup findings, low severity. Common
  examples, not an exhaustive list: app groups, iCloud, Sign in with Apple, `siri`
  (justified by SiriKit or App Intents adoption), App Attest. Apply the same
  present-vs-used comparison to other developer-selected capability keys, but not to
  signing-generated ones: code signing injects entitlements no source ever references
  (`application-identifier`, `com.apple.developer.team-identifier`, `get-task-allow`,
  `beta-reports-active`), and flagging those is noise.
- Shared entitlements files in multi-platform projects can carry keys for another
  platform (macOS sandbox keys are the common case). Attribute keys to the right
  target before flagging them, and remember other platforms are out of scope for
  this audit (SKILL.md Step 2).

## 4. Login services (4.8)

If the app uses a third-party or social login service (Facebook Login, Google Sign-In,
Log in with X, Sign In with LinkedIn, Login with Amazon, WeChat Login) to set up or
authenticate the user's **primary** account, guideline 4.8 requires offering another
login service that: limits data collection to name and email, lets users keep their
email private, and does not collect app interactions for advertising without consent.
Sign in with Apple satisfies this but since January 2024 is not the only option; word
findings as "needs a privacy-protecting login option", not "needs Sign in with Apple".

Static signal: social-login SDK in the lockfile plus login UI in code, with no
`com.apple.developer.applesignin` entitlement and no `AuthenticationServices` /
`ASAuthorizationAppleIDProvider` usage and no other qualifying service. That is a
**review-risk** finding. 4.8 lists exemptions (own-account-system-only apps, education
and enterprise apps, government or industry-backed ID, clients for a specific
third-party service); check them before flagging.

## 5. Export compliance

`ITSAppUsesNonExemptEncryption` (Info.plist):

- Absent: App Store Connect asks the export compliance question on every submission.
  A speed bump, not a rejection; flag as low severity.
- Do not infer export status from framework names. CryptoKit, CommonCrypto, and
  HTTPS/TLS are OS-provided cryptography, which is generally exempt; their presence
  does not establish non-exempt encryption, so never flag `false` as a
  misdeclaration on that basis alone. The signal worth flagging is **proprietary or
  bundled** cryptography (a custom algorithm implementation, bundled OpenSSL or
  similar): that is what the developer must answer Apple's export compliance
  questionnaire about. When in doubt, point the developer at the questionnaire and
  the OS-provided vs proprietary distinction rather than asserting a status.

## 6. Payments and IAP wiring (3.1.x)

- **Digital goods sold outside IAP (3.1.1)**: payment SDKs (Stripe, PayPal, Braintree)
  or checkout URLs wired to unlock digital content, features, or subscriptions is the
  classic hard rejection. Physical goods and services consumed outside the app are the
  legitimate use of those SDKs; classify what is actually being sold before flagging.
  3.1.1 also bans unlock mechanisms like license keys, QR codes, or cryptocurrency for
  digital content.
- **External purchase links (3.1.1(a))**: rules for linking out to other purchase
  methods changed repeatedly through 2024-2026 by storefront (US litigation, EU DMA)
  and depend on entitlements and commission terms that shift. Do not assert current
  mechanics from these references: if the app links out to purchase digital goods,
  read the live 3.1.1(a) text and Apple's StoreKit external purchase documentation at
  audit time, and flag the surface as high-attention.
- **Restore purchases (3.1.1)**: non-consumable IAP or subscriptions present (StoreKit
  in code, products configured) with no restore mechanism in the UI: review-risk.
- **Subscription disclosure (3.1.2(c))**: before asking users to subscribe, the app
  must clearly say what the user gets for the price, and the paywall must carry the
  disclosures in the checklist below. Check the paywall screen content, not only the
  product configuration.
- **Loot boxes (3.1.1)**: randomized paid items require disclosing the odds of each
  item type before purchase.

### Paywall disclosure checklist (3.1.2(c), Schedule 2, 2.3.1(a), 5.6)

Live 3.1.2(c) text: "Before asking a customer to subscribe, you should clearly describe
what the user will get for the price. ... Ensure you clearly communicate the
requirements described in Schedule 2 of the Apple Developer Program License
Agreement." The binding detail lives on two other public Apple pages, both fetched
2026-11-05:

- Schedule 2, section 3.8(b) of the Developer Program License Agreement
  (developer.apple.com/support/terms/apple-developer-program-license-agreement/):
  "clearly and conspicuously disclose" the title of the subscription, the "Length of
  subscription", and the "Price of subscription, and price per unit if appropriate";
  "Links to Your Privacy Policy and Terms of Use must be accessible within Your
  Licensed Application."
- Apple's auto-renewable subscriptions page (developer.apple.com/app-store/subscriptions/):
  the sign-up screen must include the "Subscription name and duration, and the content
  or services provided during the subscription period", the "Full renewal price, shown
  clearly and prominently, and localized in available currencies", and "A way for
  current subscribers to sign in or restore purchases". On layout: "In the purchase
  flow, the amount that will be billed must be the most prominent pricing element in
  the layout", and breakdown prices "should be displayed in a subordinate position and
  size to the annual price." On trials: "In the purchase flow for a free trial, clearly
  indicate how long the free trial lasts and the price billed once the free trial is
  over."

Read the paywall view code and its string resources, then check each item. Rejections
in this family quote the subscriptions page back almost word for word; a developer
thread from December 2019 (developer.apple.com/forums/thread/127394) carries the
standard text: the app "offers a free trial or introductory period but does not make
it clear that a payment will be automatically initiated for the next subscription
period."

- **Offer and post-offer price disclosure** (review-risk): when a product carries an
  introductory offer, the screen must state what the offer is and what follows it.
  For a free trial the subscriptions page wants the trial length and "the price
  billed once the free trial is over"; for paid introductory pricing (the page's
  "pay as you go" and "pay up front" types) the discounted price and its period, and
  the standard renewal price after it. Judge the whole presentation, not one
  element: a trial line and the renewal price that sit together and read as one
  statement pass; a trial badge in one corner and a bare price elsewhere, with
  nothing joining them, is the shape the 2019 rejection text above describes. Prefer
  copy rendered from the product's offer data; a hard-coded sentence is not a
  finding on its own, but it goes stale the moment the offer changes in App Store
  Connect, so note it. A product sold with both upfront and monthly 12-month
  commitment billing carries offers per billing plan (StoreKit: offers "are
  specific to each billing plan"), so a trial may exist on one plan and not the
  other. Check each plan's disclosure against that plan's own offers (the
  `subscriptionOffers` of its pricing terms); an upfront plan shown without a trial
  is not a missing disclosure when only the commitment plan has one. The offers
  are configured in App Store Connect, not in the code: take each plan's offers
  from Step 2's answers, and if they are missing, mark the per-plan comparison
  unchecked rather than guessing which plan carries the trial.
- **Billed amount most prominent** (review-risk): a per-month, per-week, or per-day
  breakdown of an annual price rendered larger than the annual amount, a price with
  no period attached, or a primary button that sells the trial ("Try for free",
  "Continue with free trial") while the billed amount sits small or elsewhere. The
  comparison is within each plan: the amount Apple will charge for that plan, with
  its period, outranks that plan's breakdown, savings, and trial elements. A screen
  offering several plans can show each plan's billed total prominently; a monthly
  plan's price set larger than the annual plan's total is not by itself the finding,
  while the annual plan's "per month" figure set larger than its own total is. The
  subscriptions page allows a breakdown "equivalent to or a savings when compared to
  weekly or monthly subscriptions" only "in a subordinate position and size to the
  annual price". The same test covers wording: "/month" or "cancel anytime" copy on
  a plan billed in full upfront, with the full amount absent or smaller, makes a
  yearly charge read as a monthly one. Decide how the plan bills from the purchase
  code, not from the product's period alone: one yearly product can be sold upfront
  (`purchase()`) or as a monthly subscription with a 12-month commitment, chosen
  either in the purchase call (`purchase(options: [.billingPlanType(.monthly)])`)
  or, with StoreKit views, by a `.preferredSubscriptionPricingTerms` modifier on a
  `SubscriptionStoreView` that picks the pricing terms whose `billingPlanType` is
  `.monthly` (WWDC26 session 210). For the commitment plan,
  StoreKit's documentation says "You're required to display both the monthly
  billing price and the total commitment amount to the customer before they
  initiate a purchase" (the product's pricing terms carry both as
  `billingDisplayPrice` and `commitmentInfo.price`), and "A cancellation applies to
  the annual renewal, not to the remaining months in the commitment period". App
  Store Connect's subscription availability help adds that a customer who cancels
  keeps paying until the commitment is complete "(except in certain regions)", so
  the remaining payments are the rule, not universal. "Cancel anytime" with no
  qualifier on a commitment plan sold in any storefront where the remaining
  payments apply is misleading copy. It is not a finding when the copy names the
  regional exception, or when the plan is offered only in storefronts with
  immediate cancellation (Apple's support article on cancelling subscriptions names
  Germany, Israel, South Africa, and Türkiye) and the copy points to that route.
  Judge each storefront's paywall separately: copy pointing to that route, shown
  only to customers in those storefronts, is not a finding even when the same plan
  is sold elsewhere; the paywalls for the other storefronts are checked on their own
  copy. Ask which storefronts the plan is offered in, and which paywall each sees,
  when the repository does not say.
  "Cancel anytime" on an upfront plan is
  not itself a finding; the subscriptions page asks apps to make it "easy for
  people to access the system-provided management UI where they can cancel".
- **Trial copy that depends on an eligibility check** (judgment-call; an inference,
  so give the test): showing trial copy only to customers who are eligible is
  correct, and StoreKit's `isEligibleForIntroOffer` returns a plain Bool, so the
  StoreKit path has no unknown state to mishandle. The risk sits in the code around
  it: a subscription SDK's eligibility call that can return unknown or fail, a
  cached result from another account, or a product fetch that errors, when every
  path other than "eligible" falls through to copy that shows no offer and no
  disclosure. Then the reviewer's fresh sandbox account can see a screen with no
  trial while Apple's purchase sheet offers one: the mismatch the rejection text
  above describes. Flag it only when the code shows that path (an error or unknown
  branch that silently renders the no-offer paywall), never for the eligibility
  check itself. Whether a reviewer hits it cannot be read from the repository, so
  report it with the test: run the paywall on a fresh sandbox tester and compare
  what the screen says with what the purchase sheet shows. Fix: keep the
  eligibility-based presentation and give the unknown and error paths an honest
  fallback that still carries the disclosure ("29.99 a year, renews automatically;
  eligible subscribers get a 7-day free trial"). Avoid fallback copy that limits
  the trial to new subscribers, since a lapsed subscriber who never redeemed an
  introductory offer in the group is eligible too, or that promises it to anyone
  who "has not had one": the subscriptions page says "Customers can redeem one
  introductory offer per subscription group", so a customer who redeemed a paid
  introductory offer in the group is not eligible for the trial either.
- **Trial toggle** (review-risk, reported developer experience): a switch on the
  purchase screen that adds or removes a free trial. Apple published no rule, but
  subscription vendors report 3.1.2 rejections since mid-January 2026 quoting "The
  purchase screen includes a toggle to add or remove a free trial from the
  subscription purchase" (RevenueCat, revenuecat.com/blog/growth/rip-toggle-paywall,
  February 9, 2026, updated April 23, 2026; Adapty,
  adapty.io/blog/your-toggle-paywall-is-about-to-get-rejected/, February 11, 2026).
  Flag the control itself; the fix is separate plans with the trial attached to one of
  them.
- **Terms and privacy links** (review-risk): Schedule 2 requires both to be
  "accessible within Your Licensed Application"; links only on the website or in the
  store listing do not satisfy it. The agreement does not say where in the app. A
  link from the paywall itself is the recommended placement, since that is the
  screen the reviewer judges, not a requirement. The listing needs them too: the
  subscriptions page says "your app and App Store metadata must include links to
  your Terms of Use and Privacy Policy." The privacy policy has its own App Store
  Connect field; the Terms of Use need a link in the description or a custom license
  agreement selected for that storefront (it applies only in the countries or
  regions chosen for it). The listing check, with its citations, is in
  metadata-and-review-notes.md (Metadata checks, privacy policy and Terms of Use
  links); links present in the app but absent from the metadata are a finding of
  their own there.
- **False or tricky prices** (cite 2.3.1(a) and 5.6): 2.3.1(a) makes "promoting a
  false price, whether within or outside of the App Store" grounds for removal "and
  termination of your developer account"; 5.6 says apps should never "trick them
  into making unwanted purchases ... raise prices in a tricky manner". The
  repository cannot show that a price was never charged: a strikethrough may be last
  quarter's real price, a first-launch countdown may back a genuine introductory
  offer, and "save 40%" usually compares the annual plan with twelve months of the
  monthly one, which the subscriptions page allows in a subordinate position. So the
  signals below are questions for the developer, reported as **judgment-call**: a
  strikethrough or "was" price that matches no configured product price (ask for
  the price history); a permanent discount badge (ask what the higher price is and
  when it is in force); "today only" or countdown copy driven by a constant, a
  first-launch timestamp, or a remote flag (ask which configured offer it
  reflects); price text that does not come from the product's own price data; an
  in-app purchase display name or description that carries a discount ("70% OFF
  Yearly", "Sale", "Limited offer") as configured in App Store Connect or in
  fastlane IAP metadata (ask which standing price the discount is against). A local
  `.storekit` file is a lead, not evidence: Xcode's StoreKit testing configuration
  never ships and can drift from App Store Connect, so confirm the live name with
  the developer before reporting it. Display names are listing copy for every
  purchase type (they show in the product page's In-App Purchases list).
  Descriptions are listing copy for every auto-renewable subscription, since the
  subscriptions page says a subscription's name, price, and description display "in
  the Apple In-App Purchases section of your app's product page", and for other
  purchases, non-renewing subscriptions included, only when promoted
  (metadata-and-review-notes.md, IAP disclosure). An auto-renewable subscription
  name with no duration, whether a discount word ("Sale" for an annual plan) or a
  generic label ("Premium Access"), misses the subscriptions page's ask for "a
  user-friendly, self-explanatory name" and Apple's promoting page's guidance, "For
  auto-renewable subscriptions, include the duration", even when any discount is
  real. For a promoted subscription that is a 2.3.2 finding (review-risk): 2.3.2
  requires promoted purchases to "follow the guidance found in Promoting Your
  In-App Purchases". For an unpromoted one, report it as a recommendation with
  those citations, since Apple frames both as guidance there. The duration ask
  covers auto-renewable subscriptions only; a non-renewing subscription's name
  without one is not a 2.3.2 finding on that ground. An
  unanswered question stays a judgment-call, reported as open; missing paperwork is
  not evidence of a false price. The finding becomes **review-risk** and
  account-level only on affirmative evidence that the price itself is false: a
  reference price the developer confirms was never charged, a "save" figure that
  matches no arithmetic on the configured prices, a discount in a product name
  against a price the developer confirms was never in force. Then cite 3.1.2(a) as
  below when the product is a subscription; for a one-time purchase, 2.3.1(a) and
  5.6 alone. A deadline with no offer behind it is the next bullet's finding, not a
  false price. "Outside of the App Store" means screenshots, ads, and creative
  assets count too (metadata-and-review-notes.md). One developer report ties an
  account termination for "misleading auto-renewable subscription practices" to a
  paywall whose owner later found a reference-price strikethrough and a
  hard-to-dismiss win-back screen (developer.apple.com/forums/thread/839800, July
  2026; the developer's own attribution, Apple named no screen).
- **Fake deadline** (cite 5.6): a countdown, "ends today", or "last chance" over a
  price that stays on sale after it. 5.6 bars apps that "trick them into making
  unwanted purchases" and "any other manipulative practices within or outside of
  the app", and its third paragraph says the account "will be terminated" for
  conduct not in accordance with the code; a deadline that is not real is that
  conduct whatever the price behind it, so it is a 5.6 finding, never a false-price
  one, and a real standing price does not cure it. The code can settle one shape: a
  deadline computed from the current launch or view appearance (`Date()` plus a
  fixed interval in `onAppear`, `viewDidLoad`, or app start) with no persisted
  start, or a persisted start the code resets on launch, while the same product and
  price stay offered after zero and on the next launch. That is **review-risk** and
  account-level on the code alone. A locally started timer is not enough by itself:
  when the offer behind it disappears at zero and stays gone (a session-only price
  the code withdraws, or eligibility the server enforces), the deadline is real;
  read what happens at zero before reporting, and ask when a server decides it. A
  countdown anchored to a configured offer's end date, or to a first-launch time
  stored once and never reset, is the question in the previous bullet: judgment-call
  until the developer says which offer it reflects, review-risk and account-level
  when they confirm none.
- **Free features sold as paid** (judgment-call; review-risk when the code settles
  it; account-level only on affirmative evidence, as below): a paywall bullet or lock icon that presents a feature every user already
  gets as something the purchase adds. Compare each paywall bullet and
  locked-looking control with the entitlement checks in code. The finding is the
  claim of exclusivity, not the overlap: a comparison table that ticks the same
  feature under both Free and Pro describes it accurately, and a bullet list of
  everything Pro includes is not misleading when the screen does not say those
  features are Pro-only. A "Pro" badge on a screen with no entitlement check
  behind it, or a "Unlock X" bullet for an X every user has, tells the customer
  they must pay for what is free. For a subscription, 3.1.2(c) asks the app to
  "clearly describe what the user will get for the price"; for any purchase, 5.6
  bars tricking customers "into making unwanted purchases". One mislabeled bullet
  among real paid features is an ordinary finding. It reaches the account-level
  label (5.6's third paragraph, rejection-taxonomy.md) only on affirmative
  evidence: the code shows that everything the purchase lists is free to every
  user (a lifetime unlock that unlocks nothing), or the developer confirms the
  claim. Gating that lives on a server cannot be read from the repo;
  ask before calling a bullet free. The fix is to remove or reword the claim and say
  plainly what stays free. Do not recommend gating the feature without checking
  that it may be sold: 4.10 bars charging for built-in capabilities ("such as Push
  Notifications, the camera, or the gyroscope"), and, when the gate would move the
  feature into a subscription, 3.1.2(a) says an app moving to subscriptions "should
  not take away the primary functionality existing users have already paid for".
- **Scam and bait-and-switch language in 3.1.2(a)**: the live sentence reads "This
  includes apps that attempt to trick users into purchasing a subscription under
  false pretenses or engage in bait-and-switch and scam practices; these will be
  removed from the App Store and you may be removed from the Apple Developer
  Program." 3.1.2 covers auto-renewable subscriptions only: cite it with 5.6 on a
  subscription finding (false price, fake deadline, or free features sold as paid)
  that has the affirmative evidence above, where it adds Program removal to the
  paywall finding. For a one-time purchase, 2.3.1(a) and 5.6 carry the finding
  alone.

Calibration: a hard paywall with no free tier is not a finding; nothing in the live
3.1.x text requires a free tier. A close control that is hard to find is a 5.6
"trick" signal only in combination with the pricing patterns above; on its own it is
a usability note, not a guideline finding.

## 7. Account deletion (5.1.1(v))

Live text: "If your app supports account creation, you must also offer account deletion
within the app." In force since June 30, 2022. Deactivation-only is explicitly not
enough; deletion cannot be limited by region; routing through a support call or email
is only acceptable for apps in highly regulated industries (5.1.1(ix)). Source:
developer.apple.com/support/offering-account-deletion-in-your-app/.

Static signal: auth SDK or signup flow present (Firebase Auth, Supabase, Cognito,
custom register endpoints) with no deletion code path (search for delete-account UI,
`deleteUser`, account-deletion endpoints). Account creation with no deletion path is a
**review-risk** finding with high real-world frequency; scaffolded auth without a
delete flow is a known failure mode of generated codebases.

## 8. App Tracking Transparency (5.1.2(i))

Live text: "You must receive explicit permission from users via the App Tracking
Transparency APIs to track their activity."

Static signals:

- Ad, attribution, or analytics SDKs configured to use the IDFA with no
  `ATTrackingManager.requestTrackingAuthorization` call and no
  `NSUserTrackingUsageDescription`: review-risk needing build verification. Apple
  documents the key as required when the ATT API is called, but a linked SDK's API
  reference alone is not a deterministic upload block, so the missing key stays
  review-risk rather than validator-certain.
  SDK presence alone is not proof of tracking; check whether the SDK is actually
  configured to use the IDFA.
- Tracking initialized before the ATT prompt result is known: review-risk.
- Gating app functionality or rewards on enabling tracking (or push or location):
  prohibited; judgment on the flow, evidence from code.

## 9. Analytics consent (5.1.1(ii))

Live text: "Apps that collect user or usage data must secure user consent for the
collection, even if such data is considered to be anonymous at the time of or
immediately following collection." The same subsection requires "an easily accessible
and understandable way to withdraw consent," and then carves out a lawful-basis
exception: "Apps that collect data for a legitimate interest without consent by
relying on the terms of the European Union's General Data Protection Regulation
("GDPR") or similar statute must comply with all terms of that law."

Distinct from section 8: ATT governs cross-app tracking via the IDFA; 5.1.1(ii)
covers plain analytics collection with no IDFA involved, which is why an app can
pass every ATT check and still fail here. The common indie-app shape is an analytics
SDK that starts collecting at launch with no consent step. Static signals, each
verifiable from source:

- An analytics SDK initialized with collection on by default (Firebase Analytics,
  Mixpanel, Amplitude, PostHog, or similar), and
- no consent gate on the init or send path (no stored consent flag checked before
  initializing the SDK or sending events), and
- no consent surface in onboarding or first-run UI.

Calibration: first check for a declared lawful basis. The exception quoted above
conditions on complying "with all terms of that law", and this audit cannot
adjudicate GDPR compliance. So a declaration of legitimate interest per GDPR or a
similar statute (typically stated in the privacy policy) moves the finding out of
missing-consent territory but never earns a silent pass: still note the declared
basis in the report, state that its GDPR compliance was not and cannot be verified
here, and flag any inconsistency between the declared basis and the actual data
flows (for example, a policy declaring legitimate-interest analytics while the SDK
sends identifying or sensitive events). Absent a declared basis: collection on by default with a
Settings opt-out is extremely common in shipping apps, and Apple rarely enforces
this sentence against anonymous first-party analytics; enforcement attention goes to
ATT and IDFA tracking (section 8). So all three signals together land at
**judgment-call** by default: the guideline text is real and the finding is worth
reporting, but a default review-risk rating here would flag most real apps. Raise to
review-risk only with aggravating factors: the analytics carry sensitive or
identifying data, the privacy labels or policy claim no collection happens, or the
UI misrepresents the actual behavior to the user.

That misrepresentation signal needs verification before it can be claimed. A
settings toggle that reads as off while the SDK collects is a misreport only if the
stored default the toggle actually reads is false. Before concluding that, check
`register(defaults:)` calls (often in an analytics manager's initializer), defaulted
property wrappers such as `@AppStorage` with a default value, and SDK-side defaults.
A `bool(forKey:)` read that falls back to false is not evidence on its own;
registered defaults commonly set the key to true, in which case the toggle agrees
with the SDK. Also check withdrawal, scoped to the basis of collection: where the
app collects on the strength of consent, the withdraw-consent sentence binds
regardless of the finding's rating, and a consent or opt-out surface with no way to
turn collection off afterwards is incomplete under the same subsection. Under a
declared no-consent lawful basis there is no consent to withdraw; the equivalent
check is whether the app honors the opt-out or objection mechanism its own privacy
policy describes.

## 10. Third-party AI data flows (5.1.2(i))

Live text (added November 2025): "You must clearly disclose where personal data will be
shared with third parties, including with third-party AI, and obtain explicit
permission before doing so."

The third-party-AI sentence triggers on **personal data shared with a third-party AI
service**, not any user content sent to any LLM. But 5.1.2(i) is broader than that
sentence: its opening line bars using, transmitting, or sharing personal data without
permission, so first-party or self-hosted model processing of personal data still
needs consent and privacy-policy coverage under the same guideline; it just isn't a
third-party-sharing finding. Flows whose input carries no personal data fall outside
5.1.2(i); judge, don't auto-flag. Static signals:
third-party AI API clients or endpoints in code (api.openai.com, api.anthropic.com,
generativelanguage.googleapis.com, openrouter.ai, and similar, or their SDKs) carrying
data that identifies or relates to the user: free-form user text, photos, audio,
health data, contacts. For those flows verify: is the sharing disclosed in-app before
it happens, is there an explicit consent step, and do the privacy policy and App Store
privacy labels cover it? Absent consent flow: **review-risk**, rising, since the
wording is new and explicit.

If AI features can produce sensitive content, also check the age rating answer set
(see metadata-and-review-notes.md): the questionnaire asks about AI assistant and
chatbot impact on sensitive-content frequency.

Privacy labels follow the provider's retention, not the app's intent. Apple's privacy
details page (developer.apple.com/app-store/app-privacy-details/) defines "collect" as
"transmitting data off the device in a way that allows you and/or your third-party
partners to access it for a period longer than what is necessary to service the
transmitted request in real time." An AI provider that retains inputs under its
default terms (common, for abuse monitoring, for days or longer) makes the photos,
audio, or text the app sends "collected" data. So a "Data Not Collected" label, or a
label missing the sent data type, next to a third-party AI call is a 2.3 accuracy
finding at **judgment-call**: the audit cannot see which retention terms the developer
has with the provider. Ask, and point at the provider's retention page and any
zero-retention option. The definition covers "you and/or your third-party
partners", so the provider's terms settle only half of it: a proxy or backend of the
developer's own that logs or stores the prompts or files collects them too. The
page's additional guidance narrows "collect" to storing the data "in a readable
form" beyond the time needed to service the request, so data kept only in a form
neither the developer nor the provider can read (an encrypted backup whose keys
never leave the device, for example) does not count. The label can stay narrow
only when the developer confirms that neither their own servers nor the provider
keep the data in readable form beyond servicing the request; the page's separate
optional-disclosure criteria (all of which must be met) are the only other way out.

## 11. Web-wrapper fingerprints (4.2)

Guideline 4.2: the app should include "features, content, and UI that elevate it beyond
a repackaged website." The recurring rejection sentence developers report is that the
app "is not sufficiently different from a mobile browsing experience."

Static fingerprint, each element adds weight:

- A single `WKWebView` filling the root view controller or root SwiftUI view
- App content loaded from one remote URL; navigation happens inside the web view
- No native navigation (tab bar, navigation stack), no push handling, no offline or
  connection-error handling, no meaningful use of any native framework beyond WebKit

A full fingerprint is a strong **review-risk**; report which native capabilities exist
and which are missing so the fix is actionable. The judgment side (is the native layer
substantial enough) belongs to the semantic pass.

## 12. Dynamic code and deprecated APIs

- **2.5.2**: apps may not download, install, or execute code that introduces or changes
  features, including other apps. Flags: hot-patching frameworks, `dlopen` on
  downloaded files, JavaScript bridges that alter app behavior post-review. Distinguish
  three cases: ordinary web content rendered in a web view is fine; downloaded code
  that changes the app's own features post-review is the 2.5.2 violation; and embedded
  or streamed software such as mini-apps and mini-games (chatbot plugins included) is
  governed by 4.7 and its conditions, not exempted by being web-delivered.
- **UIWebView**: Apple stopped accepting apps containing UIWebView references; a
  reference in the submitted binary blocks upload (ITMS-90809). Only the binary is
  determinative: a match in source or an old dependency is review-risk needing build
  verification (the code may not compile into the shipping target), while a reference
  confirmed in the built product is validator-certain. Replace with `WKWebView`.
- **Private API use**: symbols from private frameworks or selector-string obfuscation
  patterns are a hard rejection surface (2.5.1); a reliable static scan needs the
  compiled binary, so from source alone flag only clear cases.

## 13. Hidden, dormant, and undocumented features (2.5.19)

Live text (new guideline, October 16, 2026; the first sentence moved here from
2.3.1(a), the second is new): "Don't include any hidden, dormant, or undocumented
features in your app; your app's functionality should be clear to end users and App
Review. Attempting to hide undocumented features in your app binary, such as through
code obfuscation or other methods, is grounds for removal of your app from the App
Store and termination of your developer account." Apple's announcement frames it as
the rule against apps that misrepresent what they do during review and change after
approval ("bait-and-switch"). 2.3.1(a) still requires every new feature to be
"described with specificity in the Notes for Review" and "accessible for review";
the Introduction still says trying "to trick the review process" gets the developer
expelled. Cite 2.5.19 for hidden-feature findings and 2.3.1(a) for the missing
disclosure.

What the text does not say: it names neither remote configuration, nor feature
flags, nor A/B testing, in either direction. The test it sets is whether
functionality is "clear to end users and App Review" and whether anything is hidden
"in your app binary". So the audit question is not "does this app use remote config"
but "is there functionality in the binary the reviewer cannot see or was not told
about, and is any of it concealed on purpose". Remote changes to data (paywall copy,
price display, layout order) for code that shipped in the reviewed binary read as
outside the sentence; a screen, tab, or capability that exists only after a
server-side switch reads as inside it. That reading is an inference from the text plus Apple's "features
that weren't included in the version submitted" framing, not a quoted rule; say so
when a finding depends on it.

Static signals, each from source, lockfiles, or build settings:

- **Reviewer detection** (review-risk): code that changes what the app offers when it
  believes App Review is looking. Account-level exposure when the detected state
  changes what the reviewer sees compared with users (a plan, price, purchase option,
  feature, or content shown to one and not the other): that reads as one of 2.5.19's
  "other methods", and the Introduction names trying "to trick the review process" as
  grounds for expulsion. Detection whose UI effect leaves plans, prices, and
  functionality identical (a "Sandbox" badge, a test-environment banner, extra
  logging) conceals nothing and is not this finding. Grep for identifiers like
  `isReview`, `reviewMode`, `appReview`, `isAppleReviewer`, `underReview`; Apple IP
  ranges or ASN strings (`17.0.0.0/8`); geo checks against Cupertino; date gates that
  unlock a feature after a planned review window; and StoreKit environment checks
  (`appStoreReceiptURL` ending in `sandboxReceipt`, `AppTransaction.environment`)
  whose result reaches view or feature branches rather than receipt validation or
  server selection. Sandbox detection for purchase validation is legitimate; the
  finding is a data flow into UI that changes what is offered. The most common real
  shape is a paywall that
  hides a plan, price, or purchase option when the receipt is a sandbox receipt, so
  the reviewer sees a different paywall from users; 2.1(b) separately requires IAPs
  to be "visible to the reviewer". Beyond the guidelines, the Developer Program
  License Agreement's termination section (11.2, as fetched 2026-11-05) lists
  "hiding or trying to hide functionality from Apple's review" in item 7; the
  section's lead-in makes termination "effective immediately upon notice from
  Apple" for every condition it lists, and item 7, unlike ordinary breaches under
  item 1, builds in no 30-day cure period. Cite the agreement clause in the
  finding; it is what turns reviewer detection from a rejection into account
  exposure.
- **Dormant code** (the text's own word): user-facing functionality compiled into
  the shipping target with no path to reach it. The rule is about screens and
  behaviors, not symbols: a dead helper function or an unreferenced type is not a
  feature, and the linker may strip it anyway. Two shapes, rated differently:
  - *Test and override switches readable in Release* (review-risk): mock purchases,
    screenshot mode, entitlement overrides, slow-network or region toggles read from
    `UserDefaults`, launch arguments, or the environment without `#if DEBUG`. A user
    or reviewer can trigger them, they change what the app does, and they are what
    the Apple engineer's reply under hidden entry points says a submitted app should
    not contain.
  - *Unreachable screens and flows* (judgment-call): a view, tab, or flow whose
    presentation or navigation call is commented out or never made while the
    implementation stays in the target; in-development features with the UI
    disconnected. Evidence to correlate, since no single check settles it from
    source: the file's membership in the shipping target (Compile Sources, or the
    package product the target links); any runtime registration (a route or
    deep-link table, a tab or scene registration, a storyboard or SwiftUI
    navigation destination) that could reach the view; and, when an archive is
    available, the feature's type names or user-facing strings in the built
    executable (`strings` or `nm`). The archive search is supporting evidence
    only: symbol stripping removes names without removing code, and a surviving
    name does not show an executable, reachable feature. When the evidence is
    inconclusive, keep the judgment-call label and say which check is missing.
    Fix: delete the code, or finish and document the feature.

  That users cannot reach it is not a defense: the rule is about what the binary
  contains. Neither shape earns the account-level label on its own: 2.5.19's
  termination sentence is about attempting to hide, so the label needs a
  concealment signal (obfuscation, reviewer detection, a switch that unhides the
  feature after approval). One developer report: a pending termination notice was
  withdrawn after a second appeal self-reported leftover unreleased code
  (experimental features with the UI commented out but still compiled) in an
  unreleased app's binary; that app was then rejected under 2.3.1 (Hidden Features,
  the rule's home before October 2026), and its resubmission with the code removed
  was still awaiting review when the thread was posted
  (developer.apple.com/forums/thread/818150, thread dated March 8, 2026, about
  notices received in February 2026; the developer's own attribution, not
  confirmed by Apple in the thread).
- **Dark-shipped features** (review-risk): a remote flag (Firebase Remote Config,
  LaunchDarkly, Statsig, GrowthBook, ConfigCat, Optimizely, custom JSON) or a local
  default gating a whole screen, tab, or capability with the default off, and no
  entry in the review notes explaining how to reach it. Read the flag defaults
  (`setDefaults`, bundled defaults plist, `@AppStorage` defaults) and trace which
  flags feed navigation or feature registration. A flag that only reorders
  onboarding or swaps paywall copy is not this finding. If review notes were not
  supplied, report the flag inventory as a review-notes to-do (judgment-call), not
  as a hidden-feature finding.
- **Hidden entry points** (review-risk): debug or developer menus reachable in
  Release builds (shake handlers in `motionEnded`, secret tap-count gestures,
  long-press easter eggs) and URL-scheme or deep-link handlers that flip feature
  flags. `#if DEBUG` around the surface is the fix; its absence is the signal. The
  closest Apple statement is an Apple DTS engineer's forum reply (December 2025,
  developer.apple.com/forums/thread/810549, a secondary source): submitted apps
  "should not contain hidden features or debugging options that alter the intended
  user experience for the general public". Role-gated admin screens (`isAdmin`, role
  checks) are a different case: a production admin area is legitimate, but the
  reviewer needs demo credentials for that role, since Apple's help page on
  completing a review asks for credentials for each account type, administrative
  accounts included; a review-notes description alone does not substitute. Flag
  missing per-role credentials (review-risk, 2.1(a); demo account checklist in
  metadata-and-review-notes.md), not the screen.
- **Obfuscated feature code** (review-risk; the one method the text names): selectors and
  class names assembled from decoded strings (`NSClassFromString`,
  `NSSelectorFromString`, `performSelector` with runtime-built names), base64 or XOR
  blobs decoded into symbol names, `dlopen`/`dlsym` on bundled or downloaded paths,
  and obfuscator build phases. Ordinary string encryption of API keys is not feature
  hiding; the finding needs a feature behind the obfuscation. Overlaps section 12
  (2.5.1, 2.5.2); cite both where both apply.
- **Post-review payment swaps** (review-risk; cite 3.1.1 as well): a remote toggle
  that replaces IAP with a web checkout or external SDK after approval, or a hard
  paywall that can be switched on remotely after a freemium submission. Signals:
  network-sourced checkout URLs opened from paywall code, or a payment SDK reached
  from paywall code behind a remote toggle. Calibrate by storefront: 3.1.1(a) says
  the entitlements "are not required" for links in United States storefront apps,
  so a US-only checkout link shown next to IAP is not this finding; outside the US
  the external-purchase CTA needs the entitlement (section 6), and the 2.5.19 side
  is the toggle that changes the purchase path after approval.
- **Undisclosed experiments** (judgment-call): paywall or onboarding variants
  configured in a paywall SDK (RevenueCat, Superwall, Adapty) or an experimentation
  SDK that the default flow never shows. The text does not name experiments, and a
  variant the reviewer never sees could still be read as undocumented; each variant
  the reviewer may land on must itself pass 3.1.2 and 2.1(b), and 2.3.1(a) wants it
  described. The fix is a review-notes line naming the variants and what
  each shows, plus confirming every variant is reachable in the submitted build.
- **Leftover config from ended experiments** (judgment-call, as cleanup; review-risk
  only when the key gates a whole screen, tab, or capability that the reviewer
  cannot reach or that the review notes do not disclose, per the dark-shipped
  features check above; a key that only reordered onboarding or swapped copy stays
  a cleanup judgment-call, and with no review notes supplied it is a review-notes
  to-do): a remote-config key, experiment name, or config fetch still in the
  binary, or still served by the backend, after the test it belonged to ended.
  Signals: keys in the defaults (`setDefaults`, bundled defaults plist) or
  `configValue(forKey:)` / `getValue` calls whose names mark a finished test
  (`onboarding_ab_v2`, `exp_`, `test_`, `variant_`); a config URL or endpoint
  fetched at launch whose result no code path reads; flags whose every branch but
  one is unreachable. Ask the developer which experiments are live and compare. A
  key served only by the backend leaves no trace in the repo: ask for the
  backend's current key list (names only, values redacted) or mark that half "not
  audited". The text says nothing about leftover config; the case for removing it
  is that 2.5.19 asks for functionality "clear to end users and App Review", and a
  developer reported in November 2026 that Apple's appeal questions asked what a
  "suspicious remote config" the app pulled was, after the experiment had ended
  (recent-changes.md, October 16, 2026 revision). Fix: first confirm the key is
  truly unused. An ended experiment whose winning variant was rolled out to all
  users is now the live configuration, not leftover: keep its value (or move it
  into code) and describe it if it gates a feature. For a truly unused key, delete
  it, its defaults, and the dead branches in the binary, and stop serving it from
  the backend; remove the fetch itself only when it carries nothing else, since one
  fetch often loads live settings too. Unused config is removed, not left switched
  off.
- **Regional or account gating** (judgment-call; review-risk when the gated branch
  is a whole screen or capability the reviewer cannot reach): feature branches on
  `Storefront.current`, `SKStorefront.countryCode`, `Locale.current.region`, or the
  signed-in user's plan, with no review-notes explanation. Apple's help page on
  completing a review
  (developer.apple.com/help/app-review/before-submitting-for-review/complete-review)
  asks for regional differences to be described or ruled out.

Calibration: remote-config SDK presence alone is not a finding; list it in the
report's "Not checked" section (anything driven by remote configuration is outside
what a repository audit can see). Reviewer detection that changes what is offered
and obfuscated feature code are the two patterns to report at the top of the
findings regardless of frequency: the
live text names obfuscation as grounds for termination, reviewer detection falls
under its "or other methods", and the license agreement names hiding functionality
from review outright. Dormant code with no concealment signal is an ordinary 2.5.19
finding, not account-level.

## 14. Ratings prompts (5.6.1, 3.2.2(x))

Live text, 5.6.1: "Use the provided API to prompt users to review your app; this
functionality allows customers to provide an App Store rating and review without the
inconvenience of leaving your app, and we will disallow custom review prompts."
3.2.2(x): "Apps must not force users to rate the app, review the app, download other
apps, or other store-related actions in order to access functionality, content, or
use of the app." Section 3's introduction adds that attempts to "inflate your chart
rankings with paid, incentivized, filtered, or fake feedback" may end in expulsion
from the Developer Program, and 5.6.3 bars "Manipulating any element of the App Store
customer experience such as charts, search, reviews, or referrals".

Static signals, each from source:

- **Custom prompt UI** (review-risk, ranked below the account-level findings):
  5.6.1 itself names no Program consequence, but 5.6's third paragraph says the account "will
  be terminated" for conduct "not in accordance with the Developer Code of
  Conduct", and Apple publishes no exemption for a plain custom prompt. Placing it
  below the filtered and incentivized cases, without the "account-level" title
  label (SKILL.md Step 6), is this skill's judgment, not Apple's rule. The signal: a hand-built "rate us" alert, sheet, or star control shown
  proactively, or a prompt that opens the store's write-review URL (`itms-apps://`
  with `action=write-review`). A custom pre-prompt whose "Rate" button then calls
  the system request (`SKStoreReviewController.requestReview`,
  `AppStore.requestReview`, SwiftUI's `requestReview` environment action) is still
  a custom review prompt; the system call behind it does not cure it. A Settings
  row that opens the store's review page on the user's own tap is not a prompt and
  not this finding. Note for the fix: the system prompt may show nothing and is
  rate-limited by the OS, so no flow may depend on it appearing.
- **Review gating** (review-risk; can reach account-level): a satisfaction question
  ("Enjoying the app?") whose positive branch calls the system prompt and whose
  negative branch opens a feedback form or does nothing. That is the "filtered"
  feedback the Section 3 introduction names, with expulsion as the stated outcome,
  so code that shows the filter is the clause's condition, not only its subject.
  The pattern that stays inside the rule is triggering the system prompt on an
  in-app signal (a completed task, a streak) with no question deciding who sees it.
- **Access or rewards gated on rating** (review-risk; 3.2.2(x)): an unlock, currency,
  or feature conditioned on tapping a rate action, or a flow that cannot be dismissed
  without one. A reward for rating is the "incentivized" feedback of the Section 3
  introduction and can reach account-level; a forced rate action with no reward is
  a 3.2.2(x) finding, which names no Program consequence.
- **Prompt timing** (advice, not a guideline finding): a system request on first
  launch, during onboarding, or on a launch counter of one passes every check above,
  but Apple's Human Interface Guidelines
  (developer.apple.com/design/human-interface-guidelines/ratings-and-reviews) say to
  "Avoid asking for a rating on first launch or during onboarding, because people
  haven't had enough time to gain a clear understanding of your app's value or form
  an opinion", and "Ask for a rating only after people have demonstrated engagement
  with your app or game." Put it in the report as a one-line recommendation with
  that citation, never as a rejection risk.

The circulating citation "5.6.3" for the prompt rule is wrong; the prompt sentence is
in 5.6.1, and 5.6.3 is Discovery Fraud. Cite 5.6.1 for custom prompts, the Section 3
introduction plus 5.6.3 for filtering, and 3.2.2(x) for forced actions.

## 15. Near-duplicate app targets (4.3(a))

Live text, 4.3(a): "Don't create multiple Bundle IDs of the same app (for example,
submitting a separate map app for every city in the world instead of a single
worldwide map that allows users to search any city)." It goes on: "If your app has
different versions for specific locations, sports teams, universities, etc.,
consider submitting a single app and providing the variations using in-app
purchase."

Static signal (review-risk): several app targets or schemes that compile the same
sources and differ only in bundle identifier, display name, icon, or a
configuration constant (a city, a niche, a keyword theme), each meant for its own
App Store record. Look across every project the repository holds, not one: a
workspace (`*.xcworkspace`) can tie several `.xcodeproj` files that share app
sources and each ship one bundle identifier, and a `Package.swift` or shared folder
can feed several thin app projects. Read each target's Compile Sources and build
settings (`PRODUCT_BUNDLE_IDENTIFIER`, `INFOPLIST_KEY_CFBundleDisplayName`,
per-target `.xcconfig` files). Not this finding: an app with its extensions,
targets for other platforms, and environment variants (Dev, Staging, Beta, QA, or
internal builds) that never ship to the App Store under their own record; when a
target's name or bundle identifier suffix does not settle that, ask which targets
ship. Template apps built for clients also meet 4.2.6, which rejects them "unless
they are submitted directly by the provider of the app's content" and names a single
"picker" app as the alternative; 4.2.6 does not displace 4.3(a), so a portfolio of
near-identical template apps under one account can meet both. A repository rarely
holds every app an account ships, so ask whether the developer runs other
near-identical apps under separate records. 4.3(a) itself names no Program
consequence. 4.3(b)'s "Repeated submissions of this kind may lead to removal from
the Apple Developer Program" follows its own examples (apps "indistinguishable
from what's already widely available" and "mediocre, low-quality, or low-effort"
categories), so cite it only when the duplicates also fit that description, not
for distinct, well-made variants such as one map app per city; the general
pattern-of-submissions exposure (metadata-and-review-notes.md, repeated
rejections section) depends on a history a repository cannot show. One developer reports 66 apps removed
at once under 4.3 (metadata-and-review-notes.md, repeated rejections section); the
developer calls them "Different products with different purposes" and says Apple
named no comparison apps, so the report shows that 4.3 removals can arrive in bulk,
not what Apple counted as a duplicate. The fix is one app with the variations
inside it.
