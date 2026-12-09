# Almedia SDK for Android - Integration Guide

This guide walks through integrating the Almedia SDK into an Android app, from adding the dependency to a working linking flow, reward notifications and player events. It covers when each callback fires and in what order, and what to do when something goes wrong. The [README](../README.md) is the quick start. The [Reference](#reference) at the end collects the rules in one place.

---

## Contents

1. [Overview](#overview) — what the SDK does, and which screens it owns.
2. [Threading](#threading) — call the SDK from any thread; every listener callback arrives on the main thread.
3. [Requirements](#requirements) — `minSdk`, `compileSdk`, and the API level the SDK activates on.
4. [Get your integration key](#get-your-integration-key) — who issues it, and what it is not.
5. [Add the dependency](#add-the-dependency) — the Maven Central coordinate, and what to do without it.
6. [Initialize the SDK](#initialize-the-sdk) — the one call in `Application.onCreate`, and every field of `AlmediaConfig`.
7. [Listen to SDK events](#listen-to-sdk-events) — the three `AlmediaListener` methods you must implement.
8. [Disabled features](#disabled-features) — hiding part of the Freecash experience from some or all players.
9. [Status and lifecycle](#status-and-lifecycle) — the state machine, and which flag gates which screen.
10. [Show the link entry point](#show-the-link-entry-point) — your own button, or the Link button the SDK draws.
11. [The linking flow](#the-linking-flow) — where the player goes to link, and what fires when they come back.
12. [Reward hub](#reward-hub) — the screen showing what the player has earned and what comes next.
13. [Offers](#offers) — an extra way to earn, in its own screen, available only some of the time.
14. [Boosts](#boosts) — rewarding the player on Freecash for something they did in your app.
15. [SDK screens over your app](#sdk-screens-over-your-app) — every screen opens in the Activity you pass; pause and resume around it.
16. [Reward notifications](#reward-notifications) — fetching reward notifications, delivering them, and acting on one.
17. [In-game reward grants](#in-game-reward-grants) — crediting rewards the backend asks for, exactly once.
18. [Progress and rewards](#progress-and-rewards) — the snapshot of what a linked player has earned so far.
19. [Player events](#player-events) — reporting what the player did, so the backend can attribute it to the install.
20. [Advertising ID](#advertising-id) — what the SDK reads, and the permission it never asks for.
21. [Google Play Data safety](#google-play-data-safety) — what to declare in Play Console.
22. [Logging](#logging) — passing a logger, and what the SDK writes to Logcat.
23. [Error handling](#error-handling) — which failures reach you, and why none of them is fatal.
24. [Crash deobfuscation](#crash-deobfuscation) — the R8 mapping file attached to each release.
25. [Java](#java) — calling the SDK from Java rather than Kotlin.
26. [Compatibility and upgrades](#compatibility-and-upgrades) — pinning a version, and the types that can gain values.
27. [Test your integration](#test-your-integration) — pointing a debug build at the testing backend.
28. [Troubleshooting](#troubleshooting) — symptoms, and what to check for each.
29. [Reference](#reference) — every member, callback order, limit and error in one place.

---

## Overview

The SDK connects your app to Freecash. A player who links a Freecash account earns rewards for playing. A player who came to your app from Freecash sees their balance, progress and reward notifications without the linking step.

| The SDK does | Your app does |
|---|---|
| Linking, in its own web view, in the default browser or in the Freecash app, as the backend decides | Decides where the entry points go and shows them while the status allows |
| The reward hub, offers and boosts, in its own screens | Draws the Link button from the state the SDK gives |
| Fetches notifications, reward grants and progress | Shows notifications and progress, and credits in-game rewards |
| Validates, batches and delivers player events | Reports player events with `track` |

The backend decides what each player can open, and every `AlmediaStatus` says so. Outside its own screens, the SDK has no UI.

---

## Threading

Call the SDK from any thread. Every listener callback arrives on the main thread.

- Every call returns at once. The SDK queues the work and runs calls in the order your app made them. Calls made after `initialize` wait for it to finish.
- A listener callback can call the SDK. The call is queued and runs after the callback returns.
- Callbacks of other SDKs, such as an ad network's, can run on a background thread. Call the SDK from there directly, with no switch to the main thread.
- Listeners run in the order they were added. A listener that throws is logged, and the listeners after it still run.

The logger is called on a thread of the SDK's own, see [Logging](#logging).

---

## Requirements

| Item | Minimum | Tested on |
|---|---|---|
| `minSdk` of your app | API 23 (Android 6.0) | |
| Android the SDK runs on | API 25 (Android 7.1) | API 25 to 37 |
| `compileSdk` of your app | API 31 | |

- An app with `minSdk` 23 or 24 builds and launches with the SDK. Below API 25 the SDK stays inactive, see [Status and lifecycle](#status-and-lifecycle). The compiler does not warn about it.
- The API works from Kotlin and Java, see [Java](#java).
- An integration key, see [Get your integration key](#get-your-integration-key).

---

## Get your integration key

Your Almedia integration manager issues the integration key for your Android app. It is not a cryptographic secret, but keep it out of public repositories.

Debug builds use the same key, on the testing backend, see [Test your integration](#test-your-integration).

---

## Add the dependency

The SDK is on Maven Central as `co.almedia:almedia-sdk`. Make sure `mavenCentral()` is in your repositories, then add the dependency to your app module with an exact version:

```kotlin
dependencies {
    implementation("co.almedia:almedia-sdk:2.0.0")
}
```

- Kotlin coroutines and kotlinx serialization come in transitively. The SDK uses no AndroidX library and no Google Play services library.
- The AAR is already minified, and its consumer R8 rules keep the public API, so your app needs no ProGuard rules for it.
- Its manifest merges `INTERNET`, `ACCESS_NETWORK_STATE` and `com.google.android.gms.permission.AD_ID` into yours. All three are granted at install, without a prompt. To leave the advertising ID out, see [Advertising ID](#advertising-id).
- Pin an exact version, see [Compatibility and upgrades](#compatibility-and-upgrades).

### Without Maven Central

Each version's [GitHub release](https://github.com/almedia-tm/android-sdk/releases) carries the same AAR as `AlmediaSDK-android-<version>.aar`, with its SHA-256 checksum. Copy it into your app module, for example to `libs/`, and add it with its dependencies. A bare AAR has no POM, so Gradle does not bring them in:

```kotlin
dependencies {
    implementation(files("libs/AlmediaSDK-android-2.0.0.aar"))
    implementation("org.jetbrains.kotlin:kotlin-stdlib:1.8.22")
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.7.3")
    implementation("org.jetbrains.kotlinx:kotlinx-serialization-json:1.5.1")
}
```

- These are the minimum versions. Newer versions work too, and Gradle picks the newest one in your build.
- Everything else above holds: the consumer R8 rules and the manifest entries are inside the AAR.
- Never add the AAR and the Maven dependency together: the classes would be duplicated.

---

## Initialize the SDK

Call `initialize` once, from `Application.onCreate`. Add your listener first, so it receives the first status.

```kotlin
class MyApp : Application() {
    override fun onCreate() {
        super.onCreate()
        Almedia.addListener(appListener)
        Almedia.initialize(this, AlmediaConfig(integrationKey = "YOUR_INTEGRATION_KEY"))
    }
}
```

- The call returns at once. The SDK fetches its configuration and the player's status in the background, and reports the result through `onStatusChanged`.
- Add listeners before `initialize`, and make every other call after it. A call made before `initialize` is dropped, and `onError` reports `InvalidState`.
- `initialize` finishes once the configuration is in, and the status follows. A call that opens a screen needs the status, so make it from the first `onStatusChanged` on.
- The SDK keeps the application context, never an Activity.

### Configuration

Everything except the integration key is optional.

```kotlin
val config =
    AlmediaConfig(
        integrationKey = "YOUR_INTEGRATION_KEY",
        appsFlyerId = appsFlyerUid,
        accountId = player.id,
        trafficSource = mediaSource,
    )
Almedia.initialize(this, config)
```

| Parameter | Default | What it is |
|---|---|---|
| `integrationKey` | - | Your integration key. A blank key fails `initialize` with `InvalidConfiguration`. |
| `gaid`, `asid` | `null` | Only if your app already reads them. The SDK resolves the Google Advertising ID and the App Set ID itself, and a value you pass wins, see [Advertising ID](#advertising-id). |
| `oaid` | `null` | The Huawei Open Advertising ID, on devices without Google Play services. |
| `adjustDeviceId`, `appsFlyerId`, `tenjinAnalyticsInstallationId` | `null` | Your attribution SDK's device ID, which improves attribution. |
| `accountId` | `null` | The player's ID in your app. Opaque to the SDK: keep its format stable, so the same player is recognized across sessions. |
| `notificationsPollingIntervalSeconds` | `30` | Seconds between notification polls, used only while the backend sets no interval. At least 5, at most an hour. |
| `trafficSource` | `null` | Where the player was acquired: your attribution SDK's media source as is, such as `applovin_int`. Sent only on the linking link. |
| `meta1` to `meta4` | `null` | Your own values for server-to-server reporting, sent only on the linking link. |
| `disabledFeatures` | empty | Features your app hides, see [Disabled features](#disabled-features). |
| `backend` | `AlmediaBackend.production` | Leave it in store builds, see [Test your integration](#test-your-integration). |

`trafficSource` and each `meta` value hold up to 250 UTF-8 bytes. A longer value is left off the link, with a warning in the log.

### Calling initialize again

- **The same config** changes nothing.
- **A different config**, such as another `accountId` after the player switches accounts, ends the session and starts a new one. An SDK screen that is still open closes, with its `onScreenDismissed`. `Almedia.status` returns to `NotInitialized` without a callback, and the new session's first status arrives through `onStatusChanged`. A progress snapshot belonged to the old session, so `onProgressUpdated` fires with `null`.
- **An invalid config** reports `InvalidConfiguration` and changes nothing else: a running session keeps going.
- **The logger** of the latest call is the one the SDK uses, and a call without one silences it.

---

## Listen to SDK events

The SDK reports everything through `AlmediaListener`. Three methods are required: `onStatusChanged`, `onLinkFailed` and `onError`. The others have empty defaults.

```kotlin
class AlmediaModel : AlmediaListener {
    private val _status = MutableStateFlow(Almedia.status)
    val status: StateFlow<AlmediaStatus> = _status

    private val _progress = MutableStateFlow(Almedia.progress)
    val progress: StateFlow<AlmediaProgress?> = _progress

    init {
        Almedia.addListener(this)
    }

    override fun onStatusChanged(status: AlmediaStatus) {
        _status.value = status
    }

    override fun onProgressUpdated(progress: AlmediaProgress?) {
        _progress.value = progress
    }

    override fun onLinkFailed(error: AlmediaError) {
        Log.w("MyApp", "Almedia linking failed: ${error.message}")
    }

    override fun onError(error: AlmediaError) {
        Log.w("MyApp", "Almedia error: ${error.message}")
    }
}
```

- **Several listeners.** Each object calls `addListener`. Events reach listeners in the order they were added. Adding an object twice still delivers each event once.
- **Strong references.** The SDK holds every listener until `removeListener`. A listener that belongs to an Activity or a Fragment must remove itself, in `onDestroy` for example, or it leaks.
- **Catching up.** An object that registers after launch reads `Almedia.status`, `Almedia.progress` and `Almedia.buttonState` first, as `AlmediaModel` does. Each property is current before its callback fires.
- **Do not call `super`** from an override of `onInGameRewardGrantRequested`, `onProgressUpdated`, `onTaskCompleted` or `onBalanceChanged`. The default marks the call as unhandled, so Almedia cannot see that it reached your app. Android Studio's "Override members" adds that call: remove it.

---

## Disabled features

If your app hides part of the Freecash experience from some or all of its players, such as an A/B test of the entry point, a staged rollout of the reward hub or offers in one region only, declare it. To Almedia, an undeclared rollout looks like a broken integration: players who saw nothing and did not convert. Declaring it makes the backend do the hiding for you, so no entry point leads to a screen that will not open.

```kotlin
val config =
    AlmediaConfig(
        integrationKey = "YOUR_INTEGRATION_KEY",
        disabledFeatures = setOf(AlmediaFeature.OFFER, AlmediaFeature.NOTIFICATIONS),
    )
```

| Feature | What the player does not get |
|---|---|
| `LINKING` | The link entry point: the status reads `NotAvailable` with reason `DISABLED`. A player who is already linked is unaffected. |
| `REWARD_HUB` | The reward hub: `canShowRewardHub` is false. |
| `OFFER` | Offers: `canShowOffer` is false. |
| `NOTIFICATIONS` | Notifications. Grants, progress and button notifications still arrive. |
| `MESSAGES` | Everything the SDK fetches: notifications, grants, progress, task completions, balance changes and button notifications. No polling, and `fetchNotifications()` reports `InvalidState`. |
| `LINK_BUTTON` | The Link button: `buttonState` stays `null` and button notifications are dropped. |

The set is declared at initialization only. There is no runtime call: to change it, initialize with a new config, which starts a new session.

---

## Status and lifecycle

After `initialize`, the status moves through a small state machine. `Almedia.status` holds the current status, and `onStatusChanged` fires on every change.

```
NotInitialized
      │  initialize(context, config)
      ▼
  ┌── Eligible ────── the player can link
  ├── Linked ──────── linked at launch, or just now
  ├── NotAvailable ── linking is not offered to this player
  ├── Blocked ─────── the backend blocked the player
  └── Disabled ────── the SDK is off for this app
```

`AlmediaStatus` is a sealed class: its type is where the player stands with Link. Every status also says which SDK screens can open right now, in four flags: `canShowLink`, `canShowRewardHub`, `canShowOffer` and `canShowBoost`. Drive your entry points from the flags, and check the type only when you need the Link state itself:

```kotlin
override fun onStatusChanged(status: AlmediaStatus) = render(status)

private fun render(status: AlmediaStatus) {
    linkButton.isVisible = status.canShowLink
    rewardHubButton.isVisible = status.canShowRewardHub
    offerButton.isVisible = status.canShowOffer
    boostButton.isVisible = status.canShowBoost
}
```

| Status | Meaning |
|---|---|
| `NotInitialized` | Before the first status. |
| `Disabled` | The SDK is off for this app: the integration killswitch is on, or the configuration could not be fetched at launch. The SDK tries again on the next launch. |
| `Eligible` | The player can link. |
| `Linked(linkedAt)` | The player has linked. `linkedAt` is in milliseconds since the epoch, or `null` if the backend's time did not parse. |
| `NotAvailable(reason, rawReason, isRetryable)` | Linking is not available for this player, see [Why linking is not available](#why-linking-is-not-available). |
| `Blocked(reason, rawReason, isRetryable)` | The player is blocked: `BANNED`, `REVOKED` or `UNKNOWN`. |

- The SDK refreshes the status after `initialize`, when your app returns to the foreground, after its screens close and when the player comes back from linking outside your app. Only a change fires the callback, and `Almedia.status` already holds the new value when it fires.
- A `when` over the status, or over any other SDK type that can grow, needs an `else` branch, see [Types that can grow](#types-that-can-grow).
- Below API 25 the status becomes `NotAvailable` with reason `UNKNOWN`, `onError` reports `InvalidState`, and every later call reports `InvalidState` too. Pass a logger to see why.

### Why linking is not available

`NotAvailable` covers several backend decisions, and `reason` tells you which one. `HOLDOUT`: an experiment holds a share of players out of linking, to measure its effect. `DISABLED`: your app declared `LINKING` in its [disabled features](#disabled-features), or linking is off for your integration. `UNKNOWN`: anything else, including reasons this SDK version does not know. `Blocked` has its own reasons: `BANNED`, `REVOKED` and `UNKNOWN`.

**The reason does not change what your UI does.** Hide the link entry point whatever the reason. Use the reason for analytics and support. `rawReason` is what the backend sent, and `isRetryable` says whether the SDK checks again on its own: there is nothing for your app to retry.

### What can be shown

The type does not tell you whether a screen will open. The backend decides that per entry point: a linked player can have no reward hub, a player who is not linked can have one, and an offer can appear or disappear during a session. The four flags answer it on every status. A change to a flag alone is a status change, so `onStatusChanged` keeps every entry point current. The flags do not promise that a screen loads or that linking succeeds.

---

## Show the link entry point

Players link from an entry point in your app: a button of your own, or the Link button, whose look the backend decides.

### Your own entry point

Show it while `status.canShowLink` is true, and call `startLinking` when the player taps it, with the current Activity.

```kotlin
linkButton.setOnClickListener {
    Almedia.startLinking(this, AlmediaPlacementType.BANNER)
}
```

`placement` tells the backend which surface the player tapped. It does not change the flow. It defaults to `POPUP`.

| Placement | The player tapped |
|---|---|
| `POPUP` | A dialog in your app |
| `BANNER` | A banner in your app |
| `REWARD_HUB` | Your rewards or store screen |
| `NOTIFICATION` | A notification. The SDK passes it itself when a notification's action starts linking. |

- When linking cannot start, an eligible player gets `onLinkFailed`. Any other status gets `onError` with `InvalidState`, or `Disabled` while the SDK is off.

### The Link button

If your app has a Link button, the backend decides what it shows and what a tap opens, and your app draws it. `Almedia.buttonState` holds the current state, or `null` to hide the button. `onButtonStateChanged` fires on every change, with `Almedia.buttonState` already updated.

```kotlin
override fun onButtonStateChanged(state: AlmediaButtonState?) = render(state)

private fun render(state: AlmediaButtonState?) {
    linkButton.isVisible = state != null
    if (state == null) return
    badgeView.text = state.badge
    cornerIcon.setImageResource(
        when (state.indicator) {
            AlmediaButtonState.Indicator.LOCK -> R.drawable.almedia_lock
            AlmediaButtonState.Indicator.CHECK -> R.drawable.almedia_check
            AlmediaButtonState.Indicator.PENDING -> R.drawable.almedia_pending
            else -> 0
        },
    )
}

linkButton.setOnClickListener { Almedia.performButtonAction(this) }
```

| Property | What to show |
|---|---|
| `indicator` | An icon in the corner: `Indicator.LOCK`, `CHECK` or `PENDING`. Leave the corner empty for `null` or a value your app has no image for. |
| `badge` | A text badge, or none. |
| `countdown` | A countdown to `endsAt`, in milliseconds since the epoch, or none. Reaching zero changes nothing until the next state arrives. |
| `progress` | Progress toward a goal, or none. Show the ratio of `value` to `target`, not the numbers. |
| `action` | What a tap opens, or `null` for the default: linking while the player can link, else the reward hub. Pass every tap to `performButtonAction` either way. |

Render the state as given rather than deriving it from the status: the backend decides it per Link status. If your app has no Link button, add `AlmediaFeature.LINK_BUTTON` to `disabledFeatures`.

#### Button notifications

Button notifications are messages to show with the Link button. `onButtonNotificationsReceived` delivers them in server order.

- `display` is `Display.BUBBLE`, next to the button, or `Display.BANNER`, at the top of the screen. `null` or a value your app does not know means a bubble.
- `icon` names a bundled icon, such as `Icon.LINK` or `Icon.COIN`. `null` or a value your app has no image for means your default icon.
- `headline` is the first line. `bodyTemplate` is the optional second line, where `{reward}` stands for `reward` and `{inGameReward}` for `inGameReward`. Render a placeholder without its value, or one your app does not know, as nothing.
- `effect` names a one-off animation, such as `Effect.COINS`, or `null` for none.
- Pass a tap to `Almedia.performAction(activity, buttonNotification)`. Without an `action`, it opens the Link button's default: linking while the player can link, else the reward hub.
- A message can arrive twice: deduplicate on `id`.

---

## The linking flow

The backend picks the route: the SDK's own web view, the Freecash app when it is installed (with the web view as the fallback), or the player's default browser. On the browser route, Android can open the link in the Freecash app instead, when the app is installed and claims the link.

| Route | What your app gets |
|---|---|
| Web view | `onScreenPresented` and `onScreenDismissed` with `LINKING`. After the dismissal: `onStatusChanged` if the status changed, then `onLinkCompleted` if the player linked. Without a link, `onLinkCancelled` follows when the player closed the screen, and `onLinkFailed` when it failed to load. |
| Freecash app or browser | Your app goes to the background. When the player comes back, the SDK checks the status: a new link brings `onStatusChanged` and `onLinkCompleted`. Coming back without linking brings no cancel callback. |

The SDK declares no `<queries>` element and needs none in your manifest.

### `onLinkCompleted`

It fires only when the player links during the current session. A player who was already linked at launch gets `Linked` through `onStatusChanged` instead. Use it for what should happen on the link itself, such as a celebration or a one-time analytics event:

```kotlin
override fun onLinkCompleted(linkedAt: Long?) {
    showThanksForLinking()
}
```

- After the web view, it comes after `onScreenDismissed`, so your app has already resumed when you show the celebration.
- To know whether the player is linked right now, check `status is AlmediaStatus.Linked` in `onStatusChanged`. That covers fresh links and players linked at launch alike.
- When linking in the web view fails or the player closes it, `onLinkFailed` or `onLinkCancelled` fires, and the player can try again.

---

## Reward hub

The reward hub shows the player what they have earned and what comes next. Open it while `status.canShowRewardHub` is true, with the current Activity:

```kotlin
Almedia.showRewardHub(this)
```

- Show the entry point from `canShowRewardHub`, see [What can be shown](#what-can-be-shown). Availability does not follow the Link state, and it can change during a session.
- A call while the flag is false only logs the reason, and no callback fires.
- One SDK screen shows at a time. A call while another is open only logs.

### Screen lifecycle

The reward hub reports `REWARD_HUB` through `onScreenPresented` and `onScreenDismissed`, see [SDK screens over your app](#sdk-screens-over-your-app). The result says how the screen closed:

```kotlin
override fun onScreenDismissed(
    screen: AlmediaScreen,
    result: AlmediaInAppScreenResult,
) {
    if (screen == AlmediaScreen.REWARD_HUB && result is AlmediaInAppScreenResult.Failed) {
        Log.w("MyApp", "The reward hub did not load: ${result.reason}")
    }
}
```

---

## Offers

An offer gives the player another way to earn, in its own screen. Open it while `status.canShowOffer` is true:

```kotlin
Almedia.showOffer(this)
```

A link on the offer page that leads outside Freecash, such as the offered app's Google Play listing, opens in the app that handles it.

### Availability comes and goes

The player has an offer only some of the time: an offer available at launch can be gone an hour later, and one that was absent can appear. Do not keep a "this player has an offer" flag of your own, since it goes stale. Show the entry point from the status instead:

```kotlin
override fun onStatusChanged(status: AlmediaStatus) {
    offerButton.isVisible = status.canShowOffer
}
```

A tap that lands after the offer went away does nothing but log.

### Offer lifecycle

The offer screen reports `OFFER` through `onScreenPresented` and `onScreenDismissed`, with the same results as the reward hub. One SDK screen shows at a time.

---

## Boosts

A boost rewards the player on Freecash for something they completed in your app, such as watching a rewarded ad. The backend decides who can get one, and that includes players who have not linked. When the player has finished, open the boost screen with what they completed:

```kotlin
fun onRewardedAdClosed(
    network: String,
    revenue: Double,
) {
    if (!Almedia.status.canShowBoost) return
    Almedia.showBoost(this, network, revenue, currency = "USD", reward = "50 gems")
}
```

Call it once the ad has closed, not from the ad's reward callback, or the screen can open behind the ad. The page grants the boost and shows the result.

### What to send

| Parameter | Required | What to pass |
|---|---|---|
| `network` | Yes | The ad network that served the impression, such as `"applovin"`. |
| `revenue` | Yes | What the impression earned you, in `currency`. A negative value, such as AppLovin MAX's `-1` for an unknown amount, is sent as is. |
| `currency` | No | The currency of `revenue`, sent as is. Defaults to `"USD"`. |
| `reward` | No | What the player got in your app, such as `"50 gems"`. |

When the boost could open, a blank `network` or `currency`, or a `revenue` that is not finite, reports `InvalidState` and opens nothing.

### Show the entry point only while a boost is available

Show a boost placement from `canShowBoost`, as for offers. A call while the flag is false, or while another SDK screen is open, only logs the reason.

### Boost lifecycle

The boost screen reports `BOOST` through `onScreenPresented` and `onScreenDismissed`, with the same results as the other screens. The SDK does not stop a second call for the same ad: whether the page grants a second boost is up to the backend.

---

## SDK screens over your app

Every SDK screen opens as a full-screen dialog inside the Activity you pass: the linking web view, the reward hub, offers, the boost screen and a notification's page. Your Activity is not paused or resized, and it keeps drawing behind the page. `onScreenPresented` and `onScreenDismissed` tell you when to pause what should not run behind the page, such as gameplay, audio or video, and when to resume it:

```kotlin
override fun onScreenPresented(screen: AlmediaScreen) {
    pause()
}

override fun onScreenDismissed(
    screen: AlmediaScreen,
    result: AlmediaInAppScreenResult,
) {
    resume()
}
```

What makes it safe to wire them straight to pause and resume:

- **Matched pairs.** A screen that appears fires exactly one `onScreenPresented` and, later, exactly one `onScreenDismissed`.
- **No-ops fire nothing.** A call that opens nothing fires neither, so your app never pauses for a screen that never appeared.
- **`onScreenPresented` fires early.** It fires once the SDK commits to the screen, before the page loads.
- **`onScreenDismissed` fires first.** It fires as soon as the screen is gone, and opening another SDK screen from it works. The status refresh that follows lands after it: read the new status in `onStatusChanged`, because in `onScreenDismissed` the `Almedia.status` property still holds the value from before the screen closed.
- **Linking outside your app is excluded.** When linking runs in the browser or the Freecash app, your app goes to the background instead. Handle it with your app's usual lifecycle.
- **Browser actions are excluded.** A notification's `OpenBrowser` action also sends your app to the background, and fires neither.

`screen` says which screen it was, for analytics or per-screen behavior. `result` is `Completed` when the page closed itself, `Cancelled` when the player closed it, and `Failed(reason)` when it could not load.

### The Activity you pass

- Pass the Activity on screen. With an application context, the SDK uses the Activity it last saw in the foreground. With no visible Activity, the call does nothing and `onError` reports `InvalidState`.
- The SDK draws one control of its own: a close button in the top-right corner. Back goes back in the page first, then closes the screen.
- While a screen is up, your Activity receives no touches. If your app hides the status or navigation bar, the screen hides it too. `FLAG_SECURE` on your window carries over to the screen.
- An Activity recreated by a configuration change, such as a rotation, takes the screen down. The SDK reopens it in the new Activity if one appears within two seconds, with the page reloaded; otherwise the screen closes as `Cancelled`. An Activity that handles `orientation|screenSize|screenLayout|smallestScreenSize|keyboardHidden|uiMode` in `android:configChanges` keeps the screen as it is.
- If the system kills the web view's renderer, the screen closes as `Failed` and your app keeps running.

---

## Reward notifications

The SDK fetches reward notifications and delivers them through `onNotificationsReceived`. It has no UI for them: your app shows them, and passes a tap to `performAction`.

```kotlin
override fun onNotificationsReceived(notifications: List<AlmediaNotification>) {
    notifications
        .filter { shownIds.add(it.id) }
        .forEach { notification ->
            if (notification.display == AlmediaNotificationDisplay.TRAY) {
                inbox.add(notification)
            } else {
                showToast(notification)
            }
        }
}

fun onNotificationTapped(notification: AlmediaNotification) {
    Almedia.performAction(this, notification)
}
```

| Property | What it is |
|---|---|
| `id` | Unique per notification. A notification can arrive twice: deduplicate on it. |
| `timestamp` | When the backend created it, in milliseconds since the epoch, or `null` if its time did not parse. |
| `title`, `body` | The text to show. |
| `iconUrl` | An icon to show, or `null`. |
| `display` | `POPUP` for a toast or dialog, `TRAY` for a list. A value this SDK does not know arrives as `POPUP`. |
| `action` | What a tap does, or `null` for an informational notification. |

### Actions

`performAction` runs the notification's action:

| Action | What happens |
|---|---|
| `OpenWebview(url)` | Opens the page in an SDK screen, with `onScreenPresented` and `onScreenDismissed` for `NOTIFICATION`. |
| `OpenBrowser(url)` | Hands the URL to the system: the default browser, the app that claims the link, or a mail or SMS composer. No screen callbacks. |
| `ShowRewardHub`, `ShowOffer` | Opens the screen as `showRewardHub` and `showOffer` do, with the same flags and callbacks. |
| `ShowLink` | Starts linking as `startLinking(activity, AlmediaPlacementType.NOTIFICATION)` does, while the player is eligible and can link. |

- The two page actions work in every status but `Disabled`: the backend decides who gets them.
- A tap that cannot act only logs: no action, a screen whose flag is false, another SDK screen open, or a second tap within a second of opening the browser.

### Polling

- Polling is on by default. The SDK polls only while the backend asks for it, which it decides per player, and only while your app is in the foreground.
- The interval comes from the backend, or from `notificationsPollingIntervalSeconds` while the backend sets none.
- `stopNotificationPolling()` stops polling for this player. The choice is stored: it holds across launches and SDK updates until `startNotificationPolling()`.
- `startNotificationPolling()` cannot start polling the backend has not asked for, or that `disabledFeatures` turns off.

### Manual fetch

`fetchNotifications()` fetches once, now, for a pull to refresh or right after a reward.

- It works with polling stopped, and restarts the timer while polling runs.
- It needs the backend to deliver messages to this player, and reports `InvalidState` otherwise.
- The backend can hold a fetch for up to a minute, until a message arrives. A fetch that brings no notification fires nothing, so clear a "new" badge when you start the fetch, not in the callback.

---

## In-game reward grants

The backend can ask your app to credit in-game rewards. The SDK credits nothing itself: crediting, and any animation or sound with it, is your app's job.

```kotlin
override fun onInGameRewardGrantRequested(grant: AlmediaInGameRewardGrant) {
    if (grant.id in grantedIds) return
    grant.rewards.forEach { reward -> inventory.add(reward.amount, reward.code) }
    grantedIds.add(grant.id)
    save()
}
```

There is nothing extra to start. Grants travel with notifications, so `fetchNotifications()` fetches them and `stopNotificationPolling()` suspends them. Overriding this method, without calling `super`, lets Almedia see that grants reach your app.

### One event per grant

A grant is one bundle: "250 gems and 3 spins for finishing the chapter" arrives as one call, with one `id` and two items in `rewards`. Show one celebration for it.

`amount` is a `Double` and can carry fractions, so do not truncate it. `code` is the reward code agreed with Almedia, such as `"gems"`. Treat a code your app does not know as nothing to credit rather than an error.

### Delivery is at-least-once

The same grant can arrive more than once, for example after a crash. Deduplicate on `id`, and store the IDs you granted together with what you credited. The server-to-server reward postback stays the authoritative record of what was granted: reconcile against it if your economy needs certainty.

---

## Progress and rewards

A linked player earns coins on Freecash for tasks in your app. The SDK keeps the latest view of that progress, and tells you when the backend reports a completed task or a balance change. There is nothing to start: progress travels with notifications.

### The snapshot

`Almedia.progress` holds the latest snapshot, or `null` when there is none. `onProgressUpdated` fires for each newer snapshot, with `Almedia.progress` already updated, and with `null` when the snapshot is dropped:

```kotlin
override fun onProgressUpdated(progress: AlmediaProgress?) {
    progressPanel.isVisible = progress != null
    if (progress == null) return
    balanceView.text = format(progress.balance.inPlayerCurrency)
    render(progress.pending)
}
```

- A snapshot replaces the previous one whole.
- `null` means the snapshot was dropped: the SDK was initialized again, or the player's account changed.
- Progress lives in memory only, so it is `null` at every launch until the first snapshot arrives.

| Property | What it is |
|---|---|
| `username` | The player's Freecash username, or `null`. |
| `balance` | The player's total Freecash balance. |
| `earned` | What the player has earned in your app, lifetime. |
| `pending` | Tasks still to do. |
| `completed` | Completions, newest first. The same task can be completed more than once. |
| `expired` | Tasks that can no longer be achieved. |

Each `AlmediaTask` has a `title`, the `reward` one completion pays and an optional `progress`, a `value` toward a `target`. `kind` groups similar tasks, such as `AlmediaTaskKind.DAILY` or `AlmediaTaskKind.TIME_LIMITED`. The set is open: show a kind your app does not know as `MAIN`.

### Rewards that change

The reward of a burning task (`BURNING` or `BURNING_PURCHASE_BONUS`) decreases on a schedule. `rewardDropsAt` is the time of the next decrease, in milliseconds since the epoch, or `null` when none is scheduled. Show a countdown from it, without checking `kind`:

```kotlin
val dropsAt = task.rewardDropsAt
val now = System.currentTimeMillis()
if (dropsAt != null && dropsAt > now) {
    val left = DateUtils.getRelativeTimeSpanString(dropsAt, now, DateUtils.MINUTE_IN_MILLIS)
    countdownView.text = "Reward drops $left"
}
```

After a decrease, the task keeps its `id`, and the next snapshot carries the lower `reward`. A completion pays the reward at the time of completion: `AlmediaCompletedTask.actualReward` reports it, so it can be lower than the reward your app showed earlier.

### Task completions and balance changes

Use these two callbacks for moments to celebrate, such as an animation or a sound:

```kotlin
override fun onTaskCompleted(completion: AlmediaTaskCompletion) {
    if (!celebratedIds.add(completion.id)) return
    celebrate(completion.task.task.title, completion.task.actualReward.coins)
}
```

- `onTaskCompleted` carries the completion and what it paid. `onBalanceChanged` carries the balance after the change and the change itself, negative on a reversal.
- Both are historical: a completed task need not be in `Almedia.progress`, and a balance change can disagree with it.
- Both can arrive twice: deduplicate on `id`.

### AlmediaMoney

Every amount is an `AlmediaRewardPoints`: `coins`, plus `inPlayerCurrency` and `inUsd` as `AlmediaMoney`, an exact `BigDecimal` with its currency code. `inPlayerCurrency` falls back to USD when this SDK version does not support the player's currency. All three are signed. The SDK formats nothing:

```kotlin
fun format(money: AlmediaMoney): String =
    NumberFormat
        .getCurrencyInstance()
        .apply { currency = Currency.getInstance(money.currency) }
        .format(money.amount)
```

`AlmediaMoney` equality keeps the scale the backend sent, so `1.5` and `1.50` are not equal. Compare `amount` with `compareTo` where only the number matters.

---

## Player events

Report player events so the backend can attribute them to the install. `track` is the one way to send one: build it with an `AlmediaEvent` factory, whose arguments are the fields that event needs.

```kotlin
Almedia.track(AlmediaEvent.levelAchieved(level = 12, score = 3400))
Almedia.track(AlmediaEvent.adImpression(network = "applovin", revenue = 0.012, currency = "USD"))
Almedia.track(AlmediaEvent.custom("boss_defeated").param("boss", "hydra").dedupId(runId))
```

A purchase made with Google Play Billing, with the purchase token and signature for server-side verification:

```kotlin
override fun onPurchasesUpdated(
    result: BillingResult,
    purchases: List<Purchase>?,
) {
    purchases.orEmpty().filter { it.purchaseState == Purchase.PurchaseState.PURCHASED }.forEach { purchase ->
        val details = productDetails.getValue(purchase.products.first()).oneTimePurchaseOfferDetails ?: return@forEach
        Almedia.track(
            AlmediaEvent.purchase(
                sku = purchase.products.first(),
                revenue = details.priceAmountMicros / 1_000_000.0,
                currency = details.priceCurrencyCode,
                transactionId = purchase.orderId ?: purchase.purchaseToken,
                quantity = purchase.quantity,
                receipt = AlmediaStoreReceipt(token = purchase.purchaseToken, signature = purchase.signature),
            ),
        )
    }
}
```

| Factory | Notes |
|---|---|
| `levelAchieved(level, score)` | `level` from 0. |
| `tutorialCompleted(tutorialId, success)` | |
| `achievementUnlocked(achievementId)` | |
| `purchase(sku, revenue, currency, transactionId, quantity, receipt)` | `quantity` from 1 to 1,000. |
| `refund(sku, revenue, currency, transactionId)` | Pass the refunded amount as a positive number: the SDK sends it as negative revenue. |
| `subscriptionStarted(sku, revenue, currency, transactionId, receipt)` | |
| `trialStarted(sku)` | |
| `adImpression(network, revenue, currency, ...)` | One per impression, from your mediation SDK's impression callback. `revenue` above 0. |
| `virtualCurrencyEarned(currencyName, amount, itemId)`, `virtualCurrencySpent(currencyName, amount, itemId)` | `amount` from 0. |
| `registration(method)`, `login()` | |
| `custom(name)`, `custom(name, revenue, currency)` | Anything else. The name must not be a standard event's name or start with `alm_`. |

- `param(key, value)` adds a custom parameter and `dedupId(id)` an ID the backend counts once. Both return a copy, so an event can be kept and reused.
- `setGlobalEventParam(key, value)` adds a parameter to every later event, and keeps it across launches. A parameter set on the event wins.
- `track` never throws. An invalid event is logged as a warning and dropped. An invalid parameter or dedup ID is dropped with a warning, and the event is still sent. The limits are in the [Reference](#limits).
- If your app reports events to Adjust, `Almedia.AdjustAutoCapture.activate()` records each Adjust event as a player event too, with no Adjust dependency in the SDK. Call it once, before or after Adjust starts.
- Events ship dark until Almedia enables them for your integration.

**Never put personal data in events**: no emails, names, player IDs tied to a person, or text the player typed.

---

## Advertising ID

The SDK never asks the player for a permission.

- **Google Advertising ID.** The SDK reads it at initialization, with no Google Play services dependency, and only while the player has not opted out of ad personalization. The opt-out is read again at every `initialize`, so a change applies from the next launch. On a device without Google Play services there is none: pass `oaid` where you have it.
- **`AD_ID` permission.** The SDK's manifest declares it. If your app removes it with `tools:node="remove"`, Android hands out a zeroed advertising ID from API 33, which the SDK treats as none.
- **App Set ID.** The SDK reads it whatever the ad personalization setting.
- **Attribution IDs.** The backend can let the SDK read the Adjust, AppsFlyer and Tenjin IDs that those SDKs store on the device, without calling them.
- **Install ID.** Where the backend allows it, the SDK stores an ID of its own for the install, which identifies the device when nothing else does.

A `gaid`, `asid`, `oaid` or attribution ID you pass in `AlmediaConfig` always wins.

---

## Google Play Data safety

Declare what the SDK collects in **Play Console > App content > Data safety**, next to your app's own data. Every request goes over HTTPS.

| Data type | What the SDK sends | Purposes |
|---|---|---|
| Device or other IDs | The advertising ID while the player has not opted out, the App Set ID, the SDK's install ID, and the attribution IDs you pass or it reads | App functionality, Analytics, Fraud prevention |
| Personal info > User IDs | The `accountId` you pass | App functionality |
| App activity > App interactions | The SDK's own analytics events, such as sessions, linking and notifications, and the player events you report | Analytics |
| Financial info > Purchase history | The purchases and refunds you report, with their Google Play purchase tokens | Analytics, App functionality, Fraud prevention |
| App info and performance > Diagnostics | Device checks that prevent fraud, such as emulator, root and debugger checks, and the install source | Fraud prevention |

- Skip purchase history if you do not report purchases.
- If your app already declares one of these for its own reasons, make sure the entry includes the purposes above.

---

## Logging

The SDK says nothing unless you pass a logger to `initialize`. `AlmediaLogger.Debug` writes to Logcat:

```kotlin
Almedia.initialize(this, config, AlmediaLogger.Debug)
```

To route the logs elsewhere, implement `AlmediaLogger`:

```kotlin
object AppLogger : AlmediaLogger {
    override fun log(
        level: AlmediaLogLevel,
        tag: String,
        message: String,
    ) {
        if (level >= AlmediaLogLevel.INFO) Log.println(Log.INFO, tag, "$level: $message")
    }
}

Almedia.initialize(this, config, AppLogger)
```

Levels, from the most detailed: `VERBOSE`, `DEBUG`, `INFO`, `WARNING`, `ERROR`. They compare, so `level >= AlmediaLogLevel.WARNING` filters. The levels are chosen so that `ERROR` is safe to route to a crash reporter:

| Level | What it means |
|---|---|
| `ERROR` | Something worth a look: the backend rejected a request, a response could not be decoded, the SDK turned itself off, one of your listeners threw, or an internal fault. |
| `WARNING` | The SDK handled it: lost connectivity, or a call, a config or an event it could not take. It retries what it can. |
| `INFO` | The lifecycle: initialization, status changes, screens and the calls that did nothing. |
| `DEBUG`, `VERBOSE` | Requests, retries and details, for development. |

- `tag` names the part of the SDK, such as `Almedia.Lifecycle`, `Almedia.Linking`, `Almedia.Network`, `Almedia.Poll` or `Almedia.Tracking`.
- The SDK calls the logger on a thread of its own, one message at a time and in order, so your logger need not be thread-safe, and a slow one does not hold up the SDK. Messages still queued when the process dies are lost.
- Pass a logger at least in debug builds: most "nothing happens" questions are answered by an `INFO` line.

---

## Error handling

`onError` reports errors, and `onLinkFailed` reports a failed linking attempt. Errors are not fatal: the SDK keeps running and can recover on the next status refresh.

```kotlin
override fun onError(error: AlmediaError) {
    Log.w("MyApp", "Almedia: ${error.message}")
}
```

- Offline failures in work the SDK does on its own, such as polling, status refreshes and event delivery, are logged as warnings and retried, never reported.
- `initialize` reports offline, because your app is waiting for the first status: `Disabled` when the configuration cannot be fetched, `NetworkFailure` when the status that follows cannot.
- `message` gives a text for your logs.
- Do not retry from `onError` in a loop. The SDK retries its own requests, and refreshes the status when your app returns to the foreground.
- No exception from the SDK reaches your app. An exception your listener throws is logged, and the SDK carries on.

The [Reference](#errors) lists every error and when it fires.

---

## Crash deobfuscation

The AAR is obfuscated, apart from its public API. Each release's R8 mapping file is attached to the [GitHub release](https://github.com/almedia-tm/android-sdk/releases) as `AlmediaSDK-android-sdk-mapping-<version>.txt`. Upload it to your crash reporter next to your app's own mapping file, and SDK frames deobfuscate.

---

## Java

Every member of `Almedia` is a static method, and the optional parameters have Java overloads:

```java
public final class MyApp extends Application {
    @Override
    public void onCreate() {
        super.onCreate();
        Almedia.addListener(new AlmediaListener() {
            @Override
            public void onStatusChanged(AlmediaStatus status) {
                render(status);
            }

            @Override
            public void onLinkFailed(AlmediaError error) {
            }

            @Override
            public void onError(AlmediaError error) {
            }
        });
        Almedia.initialize(this, new AlmediaConfig("YOUR_INTEGRATION_KEY"), AlmediaLogger.Debug);
    }
}
```

- A Java listener implements the same three required methods. The others have defaults.
- Factories are static too: `AlmediaEvent.levelAchieved(12)`, `AlmediaBackend.custom(url)`, `Almedia.AdjustAutoCapture.activate()`.
- Constants are static fields: `AlmediaLogger.Debug`, `AlmediaBackend.production`, `AlmediaTaskKind.DAILY`.
- Properties are getters: `Almedia.getStatus()`, `Almedia.getProgress()`, `Almedia.getButtonState()`.

---

## Compatibility and upgrades

- Versions follow [Semantic Versioning](https://semver.org) and match the Almedia iOS SDK and Unity package. Breaking changes come only with a new major version. A version published on Maven Central never changes.
- Pin an exact version and read the [changelog](../CHANGELOG.md) before you move to a new one.

### Types that can grow

The SDK's enums and sealed classes can gain values in a minor version: `AlmediaStatus`, `AlmediaNotAvailableReason`, `AlmediaBlockedReason`, `AlmediaError`, `AlmediaScreen`, `AlmediaInAppScreenResult`, `AlmediaNotificationAction`, `AlmediaNotificationDisplay`, `AlmediaFeature`, `AlmediaPlacementType`, `AlmediaLogLevel` and `AlmediaButtonState.Source`. Give every `when` over one an `else` branch: an exhaustive `when` without one stops compiling when a value is added.

```kotlin
linkedBadge.isVisible =
    when (status) {
        is AlmediaStatus.Linked -> true
        else -> false
    }
```

Some values are open sets instead: `AlmediaTaskKind`, `AlmediaButtonState.Indicator`, and `AlmediaButtonNotification.Display`, `Icon` and `Effect`. A value this SDK does not name still arrives, with the backend's name in `value`. Compare with the named constants, such as `task.kind == AlmediaTaskKind.DAILY`, and give everything else a fallback.

---

## Test your integration

Point debug builds at Almedia's testing backend, so test sessions and events stay out of production. Your Almedia integration manager gives you its address. Keep your usual integration key.

```kotlin
val backend =
    if (BuildConfig.DEBUG) AlmediaBackend.custom("https://<testing-backend-host>") else AlmediaBackend.production

Almedia.initialize(this, AlmediaConfig(integrationKey = "YOUR_INTEGRATION_KEY", backend = backend))
```

- **URL rules.** An origin only, such as `https://host` or `https://host:port`, with no path, query or credentials. `http://` works only for `localhost`, `127.0.0.1` and private IPv4 addresses, and needs your app's own cleartext permission for that host, such as a debug-only `network_security_config`. A production host is rejected: use `AlmediaBackend.production`. An invalid URL fails `initialize` with `InvalidConfiguration`, and the SDK never falls back to production.
- **Switching backends** drops the stored message position and the queued events: they belong to the backend that produced them.
- Every session on a custom backend logs a warning that names it.
- **Builds for testers.** The SDK allows the testing backend in a debuggable build, and in a build installed over adb or by Firebase App Distribution.

**Before you release.** A build from Google Play, internal testing tracks included, or from an installer the SDK does not know, that still has the testing backend talks to production, and reports `InvalidConfiguration` at every launch so you notice.

---

## Troubleshooting

**The status stays `NotInitialized`.**
Check that `initialize` runs, and that `onError` reports nothing first: `InvalidConfiguration` for the config, `NetworkFailure` when the device is offline. With a logger, look for `Initialization started` and `Status resolved` lines. The SDK asks again when your app returns to the foreground.

**The status is `Disabled` right after launch.**
The configuration could not be fetched: the device was offline, or the backend refused the integration key. The log says `Config fetch failed`. The SDK tries again on the next launch.

**The status is `NotAvailable` on one device.**
Below API 25 the SDK does not run. On a device with no identifier at all, such as one without Google Play services where the backend does not allow the SDK's install ID, the SDK does not run either. Otherwise the backend decided, and `reason` and `rawReason` say why.

**An entry point never shows.**
Show it from its flag, not from the status type. Check that `disabledFeatures` does not hide it.

**A screen does not open, and `onError` reports `InvalidState`.**
No Activity was on screen. Pass the Activity the player is looking at, not one that is finishing or in the background.

**`onScreenPresented` does not fire when the player links.**
The backend sent the player to the browser or the Freecash app, and your app went to the background instead. Handle it with your app's usual lifecycle.

**An Activity keeps receiving events after it is gone, or leaks.**
The SDK holds listeners until `removeListener`. Remove an Activity's listener in its `onDestroy`.

**Notifications never arrive.**
The backend decides which players get messages. Check `disabledFeatures` for `NOTIFICATIONS` and `MESSAGES`, and whether your app called `stopNotificationPolling()` in an earlier launch: the choice is stored. Polling runs only in the foreground.

**Events do not show up.**
Look for warnings with the `Almedia.Tracking` tag: an invalid event is dropped. A `track` call before `initialize` reports `InvalidState`. Events ship dark until Almedia enables them for your integration.

**A build from Google Play reports `InvalidConfiguration`.**
The build still sets the testing backend. Keep `AlmediaBackend.custom` out of release builds.

**A `when` over an SDK type stops compiling after an upgrade.**
Add an `else` branch, see [Types that can grow](#types-that-can-grow).

For anything not covered here, contact your Almedia integration manager.

---

## Reference

### Almedia

| Member | What it does |
|---|---|
| `initialize(context, config, logger)` | Starts the SDK, see [Initialize the SDK](#initialize-the-sdk). |
| `addListener(listener)`, `removeListener(listener)` | Listeners, held until removed and called in the order added. |
| `status` | Where the player stands with Link, and which screens can open. |
| `progress` | The latest progress snapshot, or `null`. |
| `buttonState` | What the Link button shows, or `null` to hide it. |
| `logger` | The logger in use. |
| `startLinking(activity, placement)` | Starts linking while `canShowLink` is true. |
| `showRewardHub(activity)`, `showOffer(activity)`, `showBoost(activity, network, revenue, currency, reward)` | Open an SDK screen while its flag is true, else only log. |
| `performAction(activity, notification)` with an `AlmediaNotification` | Runs a notification's action. |
| `performButtonAction(activity)` | Runs a tap on the Link button. |
| `performAction(activity, notification)` with an `AlmediaButtonNotification` | Runs a tap on a button notification. |
| `startNotificationPolling()`, `stopNotificationPolling()` | The player's polling switch, stored across launches. |
| `fetchNotifications()` | Fetches once, now. |
| `track(event)` | Reports a player event. |
| `setGlobalEventParam(key, value)`, `removeGlobalEventParam(key)`, `clearGlobalEventParams()` | Parameters added to every later event, kept across launches. |
| `Almedia.AdjustAutoCapture.activate()` | Records each Adjust event as a player event. |

### AlmediaListener

| Callback | Required | Fires when |
|---|---|---|
| `onStatusChanged(status)` | Yes | The status changed, the first status after `initialize` included. |
| `onLinkFailed(error)` | Yes | A linking attempt failed. |
| `onError(error)` | Yes | Any other error. |
| `onLinkCompleted(linkedAt)` | No | The player linked during this session. |
| `onLinkCancelled()` | No | The player closed the linking web view without linking. |
| `onScreenPresented(screen)` | No | An SDK screen is about to show. |
| `onScreenDismissed(screen, result)` | No | That screen is gone. |
| `onNotificationsReceived(notifications)` | No | A batch of notifications arrived. |
| `onInGameRewardGrantRequested(grant)` | No | The backend asks your app to credit in-game rewards. |
| `onProgressUpdated(progress)` | No | A newer progress snapshot arrived, or `null` when the snapshot was dropped. |
| `onTaskCompleted(completion)` | No | The backend reported a completed task. |
| `onBalanceChanged(change)` | No | The backend reported a balance change. |
| `onButtonStateChanged(state)` | No | What the Link button shows changed. |
| `onButtonNotificationsReceived(notifications)` | No | A batch of Link button messages arrived. |

### Callback order around an SDK screen

1. `onScreenPresented`
2. `onScreenDismissed`, as soon as the screen is gone.
3. `onStatusChanged`, if the status refresh after the screen changed the status.
4. `onLinkCompleted`, if the player linked during the screen.
5. For the linking screen only, if the player did not link: `onLinkCancelled` when the player closed it, or `onLinkFailed` when it failed to load. They wait for the status refresh, because the outcome depends on it.

A link detected while the screen is still up updates the status at once, and holds `onLinkCompleted` until right after `onScreenDismissed`.

### Delivery

- `onStatusChanged` fires only for a change.
- `onProgressUpdated` fires only for a newer snapshot, or with `null` when the snapshot is dropped.
- Notifications, grants, task completions, balance changes and button notifications can arrive more than once, for example after a crash. Deduplicate on `id`.
- A message that belongs to a previous account or session is dropped, never delivered.

### Errors

| Error | Delivered by | When |
|---|---|---|
| `InvalidConfiguration` | `onError` | `initialize` with a blank integration key, a polling interval below 5 seconds, or an invalid custom backend. Also a Google Play build with the testing backend, which keeps running on production. |
| `NetworkFailure` | `onError` | A request your app is waiting on did not reach the backend: offline, DNS, timeout or TLS. The SDK retries before it reports. |
| `ServerError` | `onError` | The backend answered with a 5xx error. |
| `RateLimited` | `onError` | The backend answered 429. Try later. |
| `Disabled` | `onError` | The killswitch is on for your app, or the configuration could not be fetched at launch. Also `startLinking` while the SDK is off. |
| `Unexpected` | `onError` | A request the backend rejected, a response the SDK could not read, or an internal SDK error. Send the logs to your Almedia integration manager. |
| `LinkingFailed` | `onLinkFailed` | No linking URL for an eligible player, the system did not open the link, or the linking page failed to load. |
| `InvalidState` | `onError` | A call the current state does not allow: any call before `initialize`, `startLinking` while the player cannot link, a screen call with no visible Activity, `fetchNotifications()` while messages are off, `showBoost` with invalid input, or Android below API 25. |

### Limits

| Value | Limit | Outside the limit |
|---|---|---|
| `notificationsPollingIntervalSeconds` | 5 seconds to an hour | Below 5: `InvalidConfiguration`. Above an hour: an hour. |
| `trafficSource`, `meta1` to `meta4` | 250 UTF-8 bytes each | Left off the linking link, with a warning |
| Custom event name | 1 to 100 characters, not a standard name, no `alm_` prefix | Event dropped |
| Text fields of standard events, such as `sku` and `transactionId` | 1 to 256 characters | Event dropped |
| `revenue` | A finite number from 0 to 1,000,000,000. Above 0 for `adImpression`. | Event dropped |
| `currency` | Three letters, such as `USD`. Lower case is upper-cased. | Event dropped |
| Parameter key | 1 to 40 characters | Parameter dropped |
| Parameter string value | Up to 1,000 characters | Parameter dropped |
| Parameters per event | 25. Over 25, the alphabetically first keys stay. | The rest dropped |
| Global parameters | 10 | A new key is ignored |
| `dedupId` | 1 to 256 characters | Dedup ID dropped, event sent |

### Coming from the Unity package

- The native package draws nothing outside its own screens: no Link button, link popup, offer popup, notification card or list. Your app draws them from `buttonState`, the notification callbacks and `status`, and `showOffer` opens the offer screen directly.
- Callbacks are listener methods instead of C# events. A cancelled or failed linking attempt has its own callback.
- Times arrive as milliseconds since the epoch, as `Long`.
- One integration key per platform: pass the Android key.
- Screen calls take the Activity the screen opens in.
- A release build with the testing backend still builds. The SDK switches a Google Play build to production at runtime and reports `InvalidConfiguration`.
