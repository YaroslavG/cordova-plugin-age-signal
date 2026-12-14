# cordova-plugin-age-signal

Asks the operating system for the user's age range:

- iOS 26+: Apple Declared Age Range (`DeclaredAgeRange` framework).
- Android: Google Play Age Signals (`com.google.android.play:age-signals`).

Based on [cordova-plugin-age-check](https://github.com/globules-io/cordova-plugin-age-check),
[cordova-plugin-apple-age-check](https://github.com/globules-io/cordova-plugin-apple-age-check) and
[cordova-plugin-google-play-age](https://github.com/globules-io/cordova-plugin-google-play-age) (MIT),
merged into one plugin and changed to build with cordova-ios 7 and 8 and cordova-android 15.

## Install

```
cordova plugin add https://github.com/YaroslavG/cordova-plugin-age-signal.git#v1.0.0
```

## Usage

```js
AgeSignal.checkAge(18, function (result) {
  // result.allowed: true | false | null
  // result.reason: "meets_age" | "below_age" | "not_shared" |
  //                "verification_required" | "band_overlap" | "unavailable"
  // result.ageLower, result.ageUpper: number | null
}, function (error) {
  // { code, message }
});

AgeSignal.isSupported(function (supported) { /* Android: true; iOS: iOS 26+ */ });
```

`allowed` is `null` when the system did not share an age range. The app decides what to do then.

## iOS

The plugin adds the `com.apple.developer.declared-age-range` entitlement. The App ID needs the
Declared Age Range capability in the Apple Developer account.

## Changes from the original plugins

- One plugin instead of three, with one `AgeSignal` service on both platforms.
- iOS: `import Cordova` only when the module exists (cordova-ios 8); cordova-ios 7 uses the bridging header.
- iOS: entitlements are matched by `*-Debug.plist` / `*-Release.plist`, which cordova-ios 7 resolves.
- Android: removed the Google Play Services availability check, so `play-services-base` is not needed.
- iOS: builds with Xcode 26.2 and later. `ageRangeDeclaration` names only `SELF_DECLARED` and `GUARDIAN_DECLARED`; other methods are `OTHER`. Error codes are `NOT_AVAILABLE`, `INVALID_REQUEST` or `UNKNOWN` (the iOS 27 SDK error cases are not named).
