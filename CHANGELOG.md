# Changelog

All notable changes to the Almedia SDK for Android. Versions follow [Semantic Versioning](https://semver.org) and match the Almedia iOS SDK and Unity package.

## [2.0.1] - 2026-12-18

### Changed
- A listener passed to `addListener` after the first status hears the current status once, through `onStatusChanged`. An app that calls `onStatusChanged(Almedia.status)` itself after registering now gets the status twice: drop that call.
- Docs: the Google Play Data safety answers now list Advertising or marketing for Device or other IDs, and the player events you report under App activity > Other actions instead of App interactions. The SDK sends nothing new. Update your Play Console form. See [Google Play Data safety](Documentation/integration-guide.md#google-play-data-safety).

### Fixed
- Videos with sound on SDK screens waiting for a tap. They now autoplay.

## [2.0.0] - 2026-12-06

### Added
- The Almedia SDK for Android as a Maven artifact for native apps, `co.almedia:almedia-sdk`, and as an AAR on each GitHub release.
  - Account linking with Freecash through `startLinking(activity, placement)`, and the reward hub, offers and boosts through `showRewardHub(activity)`, `showOffer(activity)` and `showBoost(activity, network, revenue, currency, reward)`. Every `AlmediaStatus` says which of them the player can open.
  - Reward notifications through `onNotificationsReceived`, with their actions run by `performAction(activity, notification)`, and in-game reward grants through `onInGameRewardGrantRequested`.
  - The player's balance, earnings and tasks in `Almedia.progress`, with `onProgressUpdated`, `onTaskCompleted` and `onBalanceChanged`.
  - The Link button: `Almedia.buttonState` says what it shows, `onButtonStateChanged` and `onButtonNotificationsReceived` report each change and the button notifications, and `performButtonAction(activity)` and `performAction(activity, buttonNotification)` run a tap on the button or on a button notification. Add `AlmediaFeature.LINK_BUTTON` to `disabledFeatures` when your app has no Link button.
  - Player events through `track(event)`, and Adjust events captured with `Almedia.AdjustAutoCapture.activate()`.
  - Several listeners at once with `addListener(listener)`, features your app hides declared with `disabledFeatures`, and a testing backend for debug builds.
  - A Java-friendly API: every `Almedia` member is a static method.
  - Consumer R8 rules in the AAR, and the R8 mapping file of each release on its GitHub release so crash reports deobfuscate SDK frames.
