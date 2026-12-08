# Changelog

## [3.14.0] - Dec 8, 2026

- **Your app must enable core library desugaring.** Without it the build stops with `Dependency 'com.apphud:apphud-pro:3.14.0' requires core library desugaring to be enabled for :app`. Add `isCoreLibraryDesugaringEnabled = true` to `compileOptions` and `coreLibraryDesugaring("com.android.tools:desugar_jdk_libs:2.1.5")` to `dependencies` in your app's `build.gradle.kts` (see Requirements in the README).
- **A small native offer is now 150dp tall, up from 100dp.** Its card gained a 120×120dp media view, which Google requires for full monetization, and it now shows Meta Audience Network and InMobi ads with their impressions counted. If your layout sizes the slot to a fixed 100dp, the card is clipped: size it from the container's height instead.
- An offer flow triggered by one of the SDK's own events now shows its offer. Before, only your own events and screen views could trigger one.
- Native feeds: an offer that fails to load (no fill, an image that didn't download) no longer pushes the rest of the feed down, and pages now arrive in the order they were requested.
- A `null` value in an offer flow's configuration no longer turns off every offer in that flow.
- With logging enabled, the SDK logs each feed offer it planned but couldn't show, with the position and the reason.
- Fewer analytics events are lost: a start without UI (a push, a background job) sends its events before the process is frozen, and an event recorded while the events pipeline opens no longer overtakes earlier ones.
- RudderStack gets no user ID until the person signs in, and receives your user properties as soon as they are set. A logout keeps the installation's properties and drops the person's.
- Events carry the Firebase app instance ID and the AppsFlyer ID.
- To update, change the dependency to `com.apphud:apphud-pro:3.14.0` and enable desugaring.

## [3.13.7] - Dec 3, 2026

- The library is now obfuscated and exposes only its public API. Classes that 3.13.6 made public by mistake, including the bundled core library and debug tools, can no longer be reached from Java or Kotlin, so code that used them stops compiling. Nothing else changes for your app.
- To update, change the dependency to `com.apphud:apphud-pro:3.13.7`.

## [3.13.6] - Dec 1, 2026

First release of Apphud Pro for Android.

- Interstitials, ad pop-ups and native offers from AdMob, AppLovin MAX and LevelPlay, chosen and timed by remote configuration.
- Ad revenue reporting for every ad shown.
- Purchases through the Apphud SDK, which comes with `com.apphud:apphud-pro`, with offers hidden from users who own what the configuration says.
- Started with your Apphud API key alone.
