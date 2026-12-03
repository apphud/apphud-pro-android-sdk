# Changelog

## [3.13.7] - Dec 3, 2026

- The library is now obfuscated and exposes only its public API. Classes that 3.13.6 made public by mistake, including the bundled core library and debug tools, can no longer be reached from Java or Kotlin, so code that used them stops compiling. Nothing else changes for your app.
- To update, change the dependency to `com.apphud:apphud-pro:3.13.7`.

## [3.13.6] - Dec 1, 2026

First release of Apphud Pro for Android.

- Interstitials, ad pop-ups and native offers from AdMob, AppLovin MAX and LevelPlay, chosen and timed by remote configuration.
- Ad revenue reporting for every ad shown.
- Purchases through the Apphud SDK, which comes with `com.apphud:apphud-pro`, with offers hidden from users who own what the configuration says.
- Started with your Apphud API key alone.
