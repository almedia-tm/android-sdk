# Almedia SDK for Android

[![Maven Central](https://img.shields.io/maven-central/v/co.almedia/almedia-sdk)](https://central.sonatype.com/artifact/co.almedia/almedia-sdk)

The Almedia SDK connects your Android app to Freecash. Players who link a Freecash account earn real cash rewards for playing, which lifts engagement, retention and LTV. The SDK runs linking, the reward hub, offers and boosts in its own screens. Your app decides where the entry points go.

This README is the quick start. The [integration guide](Documentation/integration-guide.md) covers everything else: the Link button, notifications, progress, reward grants, privacy, errors and upgrades.

## Requirements

- App `minSdk` 23 and `compileSdk` 31. The SDK is active from API 25. Below that, the status becomes `NotAvailable`.
- An **integration key** from your Almedia integration manager.

## Installation

Add the dependency from `mavenCentral()`:

```kotlin
dependencies {
    implementation("co.almedia:almedia-sdk:2.0.0")
}
```

Your app needs no ProGuard rules for the SDK. If your app cannot use Maven Central, see [Without Maven Central](Documentation/integration-guide.md#without-maven-central) to add the AAR from the [GitHub release](https://github.com/almedia-tm/android-sdk/releases).

## Quick Start

Initialize once, from `Application.onCreate`:

```kotlin
class MyApp : Application() {
    override fun onCreate() {
        super.onCreate()
        Almedia.initialize(this, AlmediaConfig(integrationKey = "YOUR_INTEGRATION_KEY"))
    }
}
```

Show each entry point only while its `canShow…` flag is true, and pass your current Activity to every screen call:

```kotlin
class MainActivity : AppCompatActivity() {
    private val listener =
        object : AlmediaListener {
            override fun onStatusChanged(status: AlmediaStatus) {
                linkButton.isVisible = status.canShowLink
                rewardHubButton.isVisible = status.canShowRewardHub
            }

            override fun onLinkFailed(error: AlmediaError) {}

            override fun onError(error: AlmediaError) {}
        }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        Almedia.addListener(listener)
        listener.onStatusChanged(Almedia.status)
        linkButton.setOnClickListener { Almedia.startLinking(this, AlmediaPlacementType.BANNER) }
        rewardHubButton.setOnClickListener { Almedia.showRewardHub(this) }
    }

    override fun onDestroy() {
        Almedia.removeListener(listener)
        super.onDestroy()
    }
}
```

`addListener` reports changes only, so read `Almedia.status` once when the Activity opens.

Listener callbacks arrive on the main thread. If Almedia grants in-game rewards in your app, also override `onInGameRewardGrantRequested`: the SDK credits nothing itself.

## Player events

```kotlin
Almedia.track(AlmediaEvent.levelAchieved(level = 12, score = 3400))
```

`track` never throws. Never put personal data in events.

## Test your integration

Point debug builds at Almedia's testing backend, and pass `AlmediaLogger.Debug` to see the SDK's logs in Logcat:

```kotlin
val backend =
    if (BuildConfig.DEBUG) AlmediaBackend.custom("https://<testing-backend-host>") else AlmediaBackend.production

Almedia.initialize(this, AlmediaConfig(integrationKey = "YOUR_INTEGRATION_KEY", backend = backend), AlmediaLogger.Debug)
```

## Upgrades

Versions follow [Semantic Versioning](https://semver.org). Read the [changelog](CHANGELOG.md) before you upgrade. R8 mapping files for each release are on the [GitHub release](https://github.com/almedia-tm/android-sdk/releases).

## Support

Contact your Almedia integration manager.

## License

Use of the SDK is governed by [LICENSE.md](LICENSE.md).
