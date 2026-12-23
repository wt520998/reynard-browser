# Muse for iOS 16 (based on Reynard Browser)

Personal-use fork of [minh-ton/reynard-browser](https://github.com/minh-ton/reynard-browser)
(GPL-3.0; Gecko patches MPL-2.0) for devices stuck on iOS 16.x, where Safari's
bundled WebKit can no longer sign in to https://muse.ai. Reynard's Gecko
engine can, so this build turns Reynard into a dedicated Muse app.

## Changes vs upstream

- App display name: `Muse` (`browser/Configuration/Reynard.xcconfig`), custom icon.
- Launch always lands on https://muse.ai, reusing a restored Muse tab when
  present (`TabManager.createInitialTab`).
- New-tab default: custom URL `https://muse.ai`; opening screen default:
  last tab (`BrowserPreferences` defaults; only applies to fresh installs).
- Fullscreen client mode: browser toolbar/address bar hidden at launch and
  automatic reset/expand calls suppressed (`ToolbarController`); tap the
  bottom edge of the screen to bring the toolbar back temporarily.
- Bundle ID intentionally unchanged (`com.minh-ton.Reynard`) so TrollStore
  install replaces the existing Reynard and keeps its data/login session.
- Added `.github/workflows/build-muse.yml`: upstream release/nightly workflows
  only run for `repository_owner == 'minh-ton'`. This workflow builds the
  standard Gecko variant (3 checkpoint jobs) and packages
  `Reynard-TrollStore.tipa` via the existing `build-app.yml`.

## Build & install

1. Push branch `muse-ios16` (or run the workflow manually) on the fork.
2. Download the `Reynard-TrollStore.tipa` artifact from the workflow run.
3. Install with TrollStore on iOS 14 - 16.6.1 (tested target: iOS 16.3).
   Keep app extensions if prompted.
