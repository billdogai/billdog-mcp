---
name: billdog-integration
description: Wire the BillDog SDK into an iOS, Android, Flutter, React Native, Expo, or Web app, or diagnose an existing integration (StoreKit, Google Play Billing, Stripe). Use when the user asks to add BillDog, set up paywalls or in-app subscriptions with BillDog, add BillDog analytics/surveys/messaging, fix a BillDog integration that shows nothing, or asks why a BillDog paywall is not appearing.
---

# Integrating BillDog

BillDog is paywalls, analytics, messaging, surveys, journeys and auth behind one
SDK and one dashboard.

The exhaustive per-platform reference — every install line, every docs URL — is
served at **https://billdog.io/SKILL.md**. Fetch it when you need a platform this
file does not cover. What follows is the procedure and the things that are easy
to get wrong.

## Diagnose before you change anything

A project is already wired if any of these exist: `@billdog.io/*` in
`package.json`, `io.billdog:billdog-*` in a Gradle file, `billdog-ios-spm` in
`Package.resolved`, or `billdog_flutter` in `pubspec.yaml`.

If it is wired, the problem is usually a placement with no linked offering, a
paywall that isn't published, or a missing `logIn` call, not a missing install. Diagnose first: call the MCP tool
`get_setup_status`, which returns exactly what is missing with dashboard links.

The CLI is `@billdog.io/cli` on npm (`npx -y @billdog.io/cli init -y -k <bd_public_key>`,
or `npx -y @billdog.io/cli doctor`); `npx billdog` will fail. For paywalls in a
React, Next.js, or Vue web app, pass `-p web` — without it the CLI installs the
engagement-only package, which has no paywalls. `doctor` checks the key and the
dependency, not the placement, so a pass does not replace the checklist at the end.

## Identifiers

Getting these wrong is the single most common failure, because neither fails
until install or compile time:

| | Correct | Does not exist |
|---|---|---|
| npm scope | `@billdog.io/…` | `@billdog/…` |
| Maven group | `io.billdog:…` | `com.billdog:…` |

Only pre-release versions exist. Take the exact version for each install line from
https://billdog.io/SKILL.md, and keep every BillDog package at the same one.

- **Web** — `npm install @billdog.io/web`
- **React Native** — `npm install @billdog.io/react-native @react-native-async-storage/async-storage@^1.19.0 react-native-fs@^2.20.0 react-native-svg react-native-webview@^13.0.0` (on React Native 0.74–0.79, `react-native-svg@15.12.1`: the newest needs 0.80+)
- **Expo** — `npx expo install @billdog.io/expo @billdog.io/react-native @react-native-async-storage/async-storage react-native-fs@^2.20.0 react-native-svg react-native-webview` (no versions on async-storage, svg, webview: Expo picks the releases its SDK was tested with)
  (all by name: they carry native code, and autolinking links only the app's own dependencies)
- **iOS** — SPM `https://github.com/billdogai/billdog-ios-spm`, products
  `BillDogFull` (everything) or `BillDogEng` (engagement only). Different
  modules, different public surfaces — pick one and import only that.
- **Android** — `io.billdog:billdog-compose` (paywalls), `io.billdog:billdog-paywall`
  (Google Play Billing; without it every purchase fails) and
  `io.billdog:billdog-analytics`. Entry point `io.billdog.core.BillDog`, a Kotlin
  `object`.
- **Flutter** — `billdog_flutter` on pub.dev.

## Configure

The web SDK is a **default-exported singleton**. There is no `new BillDog(...)`
and no `init()`:

```ts
import BillDog from '@billdog.io/web';

BillDog.configure({
  apiKey: import.meta.env.VITE_BILLDOG_PUBLIC_KEY, // Vite. Next.js: process.env.NEXT_PUBLIC_…
});

// When your user signs in. `user.id` is your app's own id for this person.
await BillDog.logIn(user.id);
```

Leave `environment` out: the key decides sandbox or production.

On Android, `configure` registers no module. Without these lines in
`Application.onCreate()` every event is dropped with no error:

```kotlin
BillDog.configure(this, "<bd_public_ key>")
val analytics = BillDogAnalytics()
BillDog.use(analytics)
analytics.initializeAutoTracking(this) // opens the event queue
```

## Placements

A placement is the named spot where a paywall can appear. Code references the
**placement identifier**, never a paywall id — that is what lets the paywall
change without a release. Placements are at https://billdog.io/dashboard/placements.

**A new placement is empty**: it shows no paywall, and a feature opened through it
is free for everyone. That is the most common "it doesn't work". It needs all of
this:

1. Products, each attached to an entitlement such as `premium`. Without the
   entitlement a customer pays and gets no access.
2. An offering with those products.
3. A published paywall that uses the offering.
4. The placement, linked to the offering.
5. If it guards a paid feature, **Requires access** on, with the entitlement. It is
   off by default, and then subscribers see the paywall too.

Show the placement with `register`. Unlock only when the entitlement is active in
customer info, not because `register` or a restore returned.

## Critical rules

- **Public keys in client code. Never a secret key.** If the user offers a
  secret key for a mobile or web app, say so and ask for the public one.
- **Test key while building, live key in the release.** With a `bd_public_test_`
  key in a release build, customers are charged and get no access. Tell the user
  where the key is set.
- **Never commit a `bd_secret_` or `bd_mcp_` key.** If there is no ignored env file,
  create one and add it to `.gitignore` in the same change. A `bd_public_` key
  ships inside the app, so it may be in source.
- **Configure once, early** — before any other SDK call.
- **Call `logIn` when the user signs in**, with the id your app already has for
  them. Never a fixed string (every user would share one customer and its
  purchases), an email address or a sequential number. Before sign-in the SDK acts
  for a guest, and paywalls work.
- **Do not invent identifiers.** If a package, class or method is not in this
  file or at https://billdog.io/SKILL.md, look it up. A plausible guess here
  costs a failed build in someone else's repo.

## Verify before reporting success

1. The SDK package is in the dependency manifest.
2. `configure` runs before any other BillDog call.
3. If the app has accounts, `logIn` runs with the app's own user id at sign-in.
4. The placement identifier in code matches one in the dashboard, and
   `resolve_placement_preview` shows a paywall for it.
5. A test purchase makes the entitlement active.
6. Events appear in the **Event Stream** tab of Analytics → Event Tracking. With a
   test key, turn on the **Sandbox** switch in the dashboard header first.
7. The release build uses a `bd_public_live_` key.

## Reading and setting up the project over MCP

This plugin ships the BillDog MCP server (`https://api.billdog.io/mcp`). The
first call opens "Sign in with BillDog" in the browser; the user picks one
project and whether you may only read, or also create and publish.

- **Look up docs & platform snippets first:** use `search_docs` for SDK APIs,
  store setup (App Store Server Notifications V2, Google RTDN, Stripe), webhooks,
  error codes, and troubleshooting, and `get_sdk_integration_guide` for
  project-keyed setup code instead of writing SDK calls from memory.
- **New user? Start with onboarding:** call `get_onboarding` to see where they
  are in setup and the next step for their stage. If it asks for their stage,
  ask where their app is today (idea, building, live in the stores, or web) and
  record the answer with `set_onboarding_stage`. A tool result may carry an
  `onboarding_welcome` note: welcome them briefly and ask that question.
- **Stuck, or they want a person:** use `contact_support` with their question in
  their own words (plus any error, platform and SDK version). Support checks
  their project and replies in the chat and by email; replying "human" to that
  email reaches a person.
- **Inspect instead of asking:** `get_setup_status`, `list_products`,
  `list_entitlements`, `list_offerings`, `list_paywalls`, `list_placements`,
  `resolve_placement_preview`, `get_recent_sdk_activity`.
- **Record the app first:** ask the user for the exact iOS bundle ID (Xcode →
  target → Bundle Identifier) and Android package name (`applicationId` in
  Gradle), never guess one, then record each with `add_app`. One app per
  platform; an app already recorded is changed on the dashboard's Apps tab. Store
  keys (App Store Connect, Google Play) are entered only in the dashboard, under
  Project Settings → Store; that also verifies the app and imports its products.
- **Set up the catalog:** prefer one `apply_setup_plan` call over many single
  writes, with a dry run first. A new offering is not current and a new placement
  is unlinked. Changes to existing products, entitlements and packages apply at
  once on a project that is not live. `create_entitlement` with `product_ids`
  applies at once on a live project too, and gives the entitlement to everyone who
  already bought those products. Ask the user before any of these. A paywall in the plan with no template or recipe is a plain starter
  with no feature claims; design it with `design_paywall`.
- **Paywalls:** `list_templates` → `create_paywall_from_template` or
  `design_paywall` → `update_paywall` → `preview_paywall` → `publish_paywall`.
  Publishing and anything that changes what live users see needs the publish
  permission; ask the user before you do it.
- **Approvals:** on a live project (or one set to always require approval), a
  change that reaches users is not applied. The result says
  `awaiting_approval` with an `approve_url`: give the user that link, say the
  project's owners and admins were emailed, and do not call the tool again.
  Approving applies exactly what was asked.

Customer contact details are never returned.

