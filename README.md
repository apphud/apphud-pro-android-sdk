# Apphud Pro SDK for Android

Apphud Pro adds ad monetization and offers to an app that sells subscriptions with Apphud. It shows interstitials and
other offers at the right moments, fills native ad slots in your screens, and reports ad revenue, while Apphud keeps
handling purchases. Which offers a user sees, and when, is configured remotely by the Apphud team, so your code only
starts the SDK and tells it which screen the user is on.

Apphud Pro brings the Apphud SDK with it. Your Apphud API key is the only credential it needs; downloading the SDK
needs no token.

## Requirements

- `minSdk` 26 or later, which the Apphud SDK requires.
- Core library desugaring, which the SDK requires from 3.14.0. Without it the build stops with `Dependency
  'com.apphud:apphud-pro:3.14.0' requires core library desugaring to be enabled`. In your app module's
  `build.gradle.kts`:

  ```kotlin
  android {
      compileOptions {
          isCoreLibraryDesugaringEnabled = true
      }
  }

  dependencies {
      coreLibraryDesugaring("com.android.tools:desugar_jdk_libs:2.1.5")
  }
  ```
- Your app's own `google-services.json` with the Google Services Gradle plugin applied, as for any Firebase app. The
  SDK reports analytics through Firebase.

## Installation

Add the Apphud Pro repository, and the four repositories the included ad networks are published to (LevelPlay,
Pangle, BidMachine and Mintegral), to `settings.gradle.kts`. Gradle can't take repositories from a dependency, so the
app declares them:

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven("https://apphud.github.io/apphud-pro-android-sdk/")
        maven("https://android-sdk.is.com/")
        maven("https://artifact.bytedance.com/repository/pangle/") {
            content { includeGroup("com.pangle.global") }
        }
        maven("https://artifactory.bidmachine.io/bidmachine") {
            content {
                includeGroupByRegex("io\\.bidmachine.*")
                includeGroup("com.explorestack")
            }
        }
        maven("https://dl-maven-android.mintegral.com/repository/mbridge_android_sdk_oversea") {
            content { includeGroup("com.mbridge.msdk.oversea") }
        }
    }
}
```

Then add the dependency to your app module:

```kotlin
dependencies {
    implementation("com.apphud:apphud-pro:3.14.0")
}
```

The Apphud SDK (`com.apphud:ApphudSDK-Android`) comes with it from Maven Central, so `com.apphud.sdk.Apphud` is
available in your code without another dependency line.

## Setup

Start the SDK once, from `Application.onCreate()`:

```kotlin
import com.apphud.pro.ApphudPro
import com.apphud.pro.ads.AdmobConfiguration
import com.apphud.pro.ads.AppLovinConfiguration
import com.apphud.pro.ads.IronSourceConfiguration

class App : Application() {
    override fun onCreate() {
        super.onCreate()
        ApphudPro.Builder()
            .setContext(this)
            .setApiKey("<your Apphud API key>")
            .setAdmobConfiguration(AdmobConfiguration(isEnabled = true))
            .setAppLovinConfiguration(AppLovinConfiguration(sdkKey = "<your AppLovin SDK key>"))
            .setIronSourceConfiguration(IronSourceConfiguration(key = "<your LevelPlay app key>"))
            .build()
    }
}
```

Configure only the ad networks you use. Each one still needs its own setup in `AndroidManifest.xml` as its
documentation describes, such as the AdMob `com.google.android.gms.ads.APPLICATION_ID` meta-data.

## Don't start Apphud yourself

Apphud Pro starts the Apphud SDK with your API key. Remove any `Apphud.start(...)` call from your app: Apphud accepts
one start per launch, so a second one is ignored and whichever runs first decides how Apphud is configured.

## Purchases

Sell and check access through Apphud, exactly as before. Apphud runs in its normal mode: it makes and acknowledges
purchases.

```kotlin
import com.apphud.sdk.Apphud

Apphud.purchase(activity, product) { result -> /* ... */ }
val isPremium = Apphud.hasPremiumAccess()
```

Apphud Pro reads what the user owns from Apphud, so offers set up to be hidden from subscribers stay hidden from them.
A purchase made during a session is picked up the next time the SDK refreshes its configuration or the user signs in,
and at the latest on the next launch.

## Telling the SDK where the user is

Offers are triggered by screens. Report each screen as the user reaches it:

```kotlin
ApphudPro.screenViewed("home")
```

Use the screen names agreed with the Apphud team. Custom events go through `ApphudPro.trackEvent(name, parameters)`.

## Native offers

To fill a slot in your own layout, load an offer for its placement and add the returned view:

```kotlin
ApphudPro.loadStaticOffer(
    placementId = "<placement id>",
    activity = this,
    onOfferLoaded = { container -> slot.addView(container.view) },
)
```

Size the slot to `container.heightDp`; the offer's height depends on its size in the configuration.

For feeds, `ApphudPro.loadRepeatingOffers(...)` returns one offer per position the configuration assigns, and
`loadNextRepeatingOffers(...)` continues as the user scrolls. Placement ids come from the Apphud team.

## Users

If your app has accounts, identify the user after sign-in and log them out on sign-out. Apphud is identified with the
same id.

```kotlin
ApphudPro.setUserId("<your user id>")
ApphudPro.logoutUser()
```

## Privacy

If the user refuses analytics in your consent flow, call `ApphudPro.optOutAnalytics()`; `ApphudPro.optInAnalytics()`
turns it back on.

## Release notes

See [CHANGELOG.md](CHANGELOG.md) and the [releases](https://github.com/apphud/apphud-pro-android-sdk/releases).
