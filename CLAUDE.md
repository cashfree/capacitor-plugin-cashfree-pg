# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A Capacitor 7 plugin that wraps the Cashfree Payment Gateway SDK for Android and iOS. It exposes three payment methods to TypeScript consumers: Web Checkout, UPI Intent, and Subscription Checkout. The web implementation is a stub that always throws — this plugin is mobile-only.

## Build commands

```bash
# Full plugin build (clean → docgen → tsc → rollup)
npm run build

# Watch TypeScript (no rollup bundling)
npm run watch

# Lint TypeScript + Java (Prettier) + Swift (SwiftLint)
npm run lint

# Auto-fix lint issues
npm run fmt

# Regenerate README API docs from JSDoc + produce dist/docs.json
npm run docgen

# Verify all platforms
npm run verify

# Android only (runs Gradle clean build test)
npm run verify:android

# iOS only (runs pod lib lint — requires CocoaPods)
npm run verify:ios
```

## Verifying a release

- **Android needs JDK 21** (`capacitor-android` compiles at Java 21; JDK 17 fails with `invalid source release: 21`). `.java-version` pins 21.0.8 for jenv. In a non-interactive shell set `JAVA_HOME` yourself. Run `npm ci` first, since Gradle resolves `capacitor-android` from `node_modules`. There are no Android unit tests, so this is a compile and lint check.
- **`npm run verify:ios` fails on Xcode 27**: the simulator SDK rejects any deployment target below iOS 15.0, and the Capacitor pods (14.0) and Cashfree pods (13.0) are below that. It stops at project validation, so it says nothing about the plugin code. To get a real compile, run `pod lib lint CapacitorPluginCashfreePg.podspec --allow-warnings --skip-tests --no-clean`, raise `IPHONEOS_DEPLOYMENT_TARGET` to 15.0 in the generated `Pods.xcodeproj` and `App.xcodeproj`, then `xcodebuild -workspace App.xcworkspace -scheme App -sdk iphonesimulator build`.
- `pod lib lint` also needs to reach `raw.githubusercontent.com`.

## Testing on device

```bash
# After npm run build, sync and run on Android
npx cap sync android && npx cap run android

# After npm run build, sync and run on iOS
npx cap sync ios && npx cap run ios
```

## Architecture

```
src/                         TypeScript layer (compiled to dist/)
  definitions.ts             CFPaymentGatewayPlugin interface + CFPaymentResult type
  index.ts                   registerPlugin call — registers as "CFPaymentGateway"
  web.ts                     Stub WebPlugin — throws on all methods (mobile-only)

android/src/main/java/.../   Java native layer
  CFPaymentGatewayPlugin.java  @CapacitorPlugin wrapping Cashfree Android SDK 2.8.1
                               Implements CFCheckoutResponseCallback + CFSubscriptionResponseCallback

ios/Sources/CFPaymentGatewayPlugin/
  CFPaymentGatewayPlugin.swift  Swift native layer wrapping Cashfree iOS SDK 2.5.3
                                Implements CFResponseDelegate
```

The plugin is registered under the name `"CFPaymentGateway"`. The Capacitor bridge maps JS calls → native methods by matching this name.

## Payment flow contract

All three methods accept a `CheckoutPayment` object from `cashfree-pg-api-contract` (the official API contract package). The object is passed to native as-is via Capacitor's plugin call mechanism. Native code extracts a `session` sub-object and an optional `theme` sub-object.

**Session fields for Web/UPI:**
- `environment`: `"SANDBOX"` | `"PRODUCTION"`
- `orderID`: string
- `payment_session_id`: string

**Session fields for Subscription:**
- `environment`: `"SANDBOX"` | `"PRODUCTION"`
- `subscription_id`: string
- `subscription_session_id`: string

**Result shape (`CFPaymentResult`):**
- `orderID`: string — present on success (or failure with a known order)
- `error`: string (JSON-encoded `CFErrorResponse`) — present on failure

Both fields can appear simultaneously. Check for `error` to determine payment outcome.

## SDK versions

| Platform | SDK | Version |
|----------|-----|---------|
| Android | `com.cashfree.pg:api` | 2.8.1 |
| iOS | `CashfreePG` (CocoaPods) | ~> 2.5.3 |
| Plugin | capacitor-plugin-cashfree-pg | 0.1.1 |

The iOS pod is pinned to the 2.5.x line on purpose. CashfreePG 2.6.0 and later are published on SPM only, and this plugin is not SPM-compatible, so `~> 2.5.3` (`>=2.5.3, <2.6.0`) keeps CocoaPods from resolving past it. Do not loosen the pin until SPM support is added.

When bumping SDKs, diff the public API of the classes the plugin imports before shipping (`javap -public` on the Android `core`/`ui` AARs, the `.swiftinterface` files in the iOS xcframeworks). The plugin version string is hardcoded in three places that must change together with `package.json`: `CF_CAP_SDK_VERSION` in the Java plugin, `versionNumber` in the Swift plugin, and `package-lock.json`.

The platform string embedded in payment objects follows the pattern `icap-{type}-{version}-xx-m-s-x-{platform}-{osVersion}`. Type tokens: `c` (web checkout), `i` (UPI intent), `s` (subscription). Note: subscription was previously `sbc` — changed to `s` in 0.1.0.

## Key constraints

- `minSdkVersion` Android: 23. iOS deployment target: 14.0.
- Capacitor peer dependency: `>=7.0.0`.
- TypeScript is pinned to `~4.1.5` — don't upgrade without checking Capacitor compatibility.
- `npm run docgen` regenerates `README.md` from JSDoc comments in `definitions.ts`. Always run `npm run build` (which includes docgen) before publishing — `prepublishOnly` enforces this.
- `dist/` is gitignored (not committed) but is included in the npm package. `prepublishOnly` rebuilds it, so publish from a clean `npm run build`.
