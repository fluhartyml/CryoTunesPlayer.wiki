<p align="center">
  <img src="cryotunes-icon.png" width="240" alt="CryoTunes Player app icon">
</p>

<h1 align="center">CryoTunes Player</h1>

<p align="center"><em>iPhone retro music player &mdash; ice blue motif, 80+ streaming stations, MusicKit-powered.</em></p>

<p align="center">
  <a href="https://apps.apple.com/app/id6761222456"><img src="https://developer.apple.com/assets/elements/badges/download-on-the-app-store.svg" alt="Download on the App Store"></a>
</p>

<p align="center"><img src="cryotunes-preview.gif" alt="CryoTunes Player Preview" width="340"></p>

CryoTunes Player brings the nostalgia of 90s-era music software to your iPhone. Inspired by Winamp, Napster, LimeWire, and the golden age of digital music, CryoTunes delivers a beautifully retro listening experience powered by Apple Music's modern streaming catalog.

---

# User's Manual

## About

CryoTunes is a "fidget spinner" app — simple, focused, and satisfying. No social features, no playlists to manage, no accounts to create. Pick a station, pick a decade, and listen. The retro UI isn't just nostalgia — it's a deliberate rejection of modern app complexity.

## Key features

- **Retro 90s player UI** — ice blue motif inspired by the golden age of MP3 players
- **80+ streaming stations** — Popular Hits by decade (1958–2025), genre stations, Apple Radio (Flagship / Genre / Mood / Artist), nature sounds, focus frequencies
- **Custom backgrounds** — set your own background image, change it anytime
- **Sleep timer** — 30 min, 1 hour, 2 hour, 4 hour auto-stop
- **AirPlay 2** — stream to any AirPlay speaker or TV
- **Album art and track info** — song title, artist, and artwork display
- **Decade picker** — three-level navigation: Category → Decade → Year
- **Genre stations** — Big Band, Jazz Age, Ragtime, and more
- **My Music** — browse and play your Apple Music playlists, albums, and artists
- **Shuffle and repeat** — Shuffle, Repeat All, Repeat One playback controls
- **Shazam** — identify songs via the microphone
- **LCD ticker** — time, date, and local weather across the top
- **Thumbs-up / thumbs-down** — wired to Apple Music's personal ratings; thumbs-up adds to your station playlist, thumbs-down sends a "less like this" signal
- **MusicKit-powered** — streams directly from Apple Music

## How to use CryoTunes

Launch the app. On first run, iOS asks for Apple Music access — grant it. The retro player loads. The LCD ticker across the top shows time, date, and local weather. Tap the **station name** in the center to open the station picker. Pick a decade or station and music starts playing.

### Playback controls

- **Play / Pause** — center button on the transport bar
- **Skip forward / back** — arrow buttons either side of Play
- **Shuffle** — tap to toggle; the icon highlights when on
- **Repeat** — tap to cycle through Off → Repeat All → Repeat One
- **Thumbs-up** — adds the current song to your station's playlist in Apple Music
- **Thumbs-down** — sends "suggest less like this" to Apple Music's recommendation engine
- **Shazam** — listens via microphone for ~10 seconds and identifies the playing song

### Station picker

The picker is divided into Apple Radio (sub-bucketed by Flagship / Genre / Mood / Artist / Personal), Popular Hits by decade (1958–2025), Genre stations (Big Band, Jazz Age, Ragtime, etc.), Nature, Focus Frequencies, and ASMR. Tap a station to start it.

Three stations (Bossa Lounge Radio, My Personal Station, Tibetan Singing Bowls) are intentionally hidden because Apple Music's third-party API doesn't reliably play them. The catalog entry stays in the shared CryoKit data, but the picker doesn't show them.

### Sleep timer

Open Settings (gear icon) → Sleep Timer. Pick 30 min, 1 hour, 2 hour, 4 hour, or Off. The timer counts down on screen; playback stops when it hits zero. If the app launches with an expired timer from a previous session, it resets to Off automatically.

### My Music

Settings → My Music. Browse your Apple Music playlists, albums, and artists. Tap any playlist to reveal its tracks. Tap any track to start playing from there, or tap Play All.

### AirPlay

Settings → AirPlay. The standard iOS AirPlay route picker appears. Pick a speaker or TV. Audio routes through. Disconnect the AirPlay device and audio routes back to the iPhone speaker.

### Custom background

Settings → Background Image. The PhotosPicker opens; pick any photo. Tap Save. The image becomes the app's background, persists across launches, and can be changed or removed at any time.

### Send feedback

Settings → About → Send Feedback or Suggest a Station. The Mail composer pre-fills with a welcoming opener; describe what you want to see and send. The message lands in Michael's inbox.

If a station you tap doesn't play within 3 seconds, an alert offers to send a "this station broke" report (with diagnostic info). Tap "Send Report" and Mail composes the email for you. This only fires when network is reachable, Apple Music is authorized, Mail.app has an account, and you haven't already reported a station this session.

## Troubleshooting

- **Tap a station and nothing plays.** Most likely the station's catalog entry is stale (Apple Music removed it or renamed it). The auto-report alert should appear; send it and Michael will replace the station in a future update. If no alert appears, check Settings → CryoTunes Player → Apple Music is allowed, and your Apple Music subscription is active.
- **Music stops when the screen locks.** Background Audio mode should keep music playing. If it doesn't, force-quit and relaunch.
- **Album art doesn't update on track change.** Known race condition; usually resolves within a few seconds.
- **Sleep timer says "1h" when nothing has been playing for hours.** Reset by tapping Off in the Sleep Timer picker.
- **Shazam button does nothing.** Check Settings → CryoTunes Player → Microphone is granted. Apple's Shazam servers can rate-limit; try again in a few minutes.
- **"Suggest a Station" or "Send Feedback" doesn't open Mail.** You need a mail account configured in Apple Mail. Settings → Mail → Accounts.

## Privacy

No ads. No tracking. CryoTunes stores nothing about you on a server. Custom background images are saved locally on your device. Dislikes (per-station "less like this" choices) are kept in iCloud Key-Value Store so they sync across your own devices when signed in to the same Apple ID; if iCloud is off, dislikes still work via local storage. See [fluharty.me/privacy](https://fluharty.me/privacy).

## Send feedback

Issues, requests, and station suggestions: open an issue on the [CryoTunesPlayer GitHub repo](https://github.com/fluhartyml/CryoTunesPlayer/issues), or use the in-app **Send Feedback** button which composes an email to [michael.fluharty@mac.com](mailto:michael.fluharty@mac.com).

---

# Developer's Manual

## Identification

| Field | Value |
|---|---|
| App Name | CryoTunes Player |
| App Apple ID | 6761222456 |
| Bundle ID | `com.Tangerine.CryoTunes-Player` |
| Category | Music |
| App Store URL | https://apps.apple.com/us/app/cryotunes-player/id6761222456 |
| Repository | https://github.com/fluhartyml/CryoTunesPlayer |
| Wiki | https://github.com/fluhartyml/CryoTunesPlayer/wiki |
| License | GPL v3 |
| Developer | Michael Lee Fluharty |
| Engineered with | Claude by Anthropic |
| Privacy URL | https://fluharty.me/privacy |
| Feedback contact | michael.fluharty@mac.com |

**Current shipping version:** 2.5.0 build 5 — approved 2026-05-02.

## Quick reference

When something breaks, check these first:

1. **Wi-Fi / cellular up?** No network = MusicKit returns nothing = silent failures.
2. **Apple Music subscription active?** No subscription = `MusicAuthorization.currentStatus` ≠ `.authorized` = no playback.
3. **iCloud signed in?** Required for dislike sync. Local UserDefaults still works as fallback.
4. **CryoKit package version?** Open `Package.resolved`. Should be at the latest commit on `main` of `fluhartyml/CryoKit`. Out-of-date CryoKit explains most station-catalog issues.
5. **Xcode and iOS versions?** Currently built with Xcode 26.x targeting iOS 18.0+.

**Most common silent-failure cause:** the user tapped one of the three known-broken catalog entries (Bossa Lounge Radio, My Personal Station, Tibetan Singing Bowls — hidden in the picker by default).

## Architecture

```
┌──────────────────────────────────────────────────┐
│  CryoTunes_PlayerApp.swift  (@main, 17 lines)    │
│   └─> ContentView  (the player UI, 663 lines)    │
└──────────────────────────────────────────────────┘
           │
   ┌───────┼─────────────────┐
   ▼       ▼                 ▼
┌──────┐ ┌──────┐         ┌──────┐
│Mgrs* │ │Views │         │Helprs│
└──────┘ └──────┘         └──────┘
* = lives in CryoKit (shared package), not in CryoTunes target itself
```

### CryoKit dependency

CryoTunes Player depends on the **CryoKit** Swift Package (separate repo: https://github.com/fluhartyml/CryoKit). CryoKit provides:

- `MusicPlaybackManager` — the actual player state + transport
- `MusicStationCatalog` (`MusicStationOption` enum + `searchTerm` / `stationID` / etc.)
- `CryoWeatherManager` — WeatherKit wrapper for the LCD ticker
- `CryoTransportControls`, `CryoStationPicker`, `CryoSleepTimerPicker` views
- `MailComposeView` — UIKit `MFMailComposeViewController` bridge

**CryoKit is data-only.** It owns the station catalog, the playback engine, the weather data, and shared transport-control views. It does not own presentation. Each app (CryoTunes Player, Tally Matrix Clock, future Cryo-family apps) is the presentation layer over the same shared data.

**Additions to CryoKit are safe; removals are not.** Adding new data is clean. Removing or renaming existing data may break a dependent app you weren't thinking about. Verify across every consuming app before touching it.

## Source file index

### App target — `CryoTunes Player/`

| File | Lines | Responsibility |
|---|---|---|
| `CryoTunes_PlayerApp.swift` | 17 | `@main` entry. Single `WindowGroup { ContentView() }`. |
| `ContentView.swift` | 663 | The full player UI. Hosts `StationFailureMonitor` alert and mail composer. |
| `DeveloperNotes.swift` | 189 | Legacy in-project notes (superseded by this wiki). Surfaced inside the app via "Under the Hood." |
| `DislikeManager.swift` | 128 | Per-station song dislikes. Persists to `NSUbiquitousKeyValueStore` (iCloud KVS) AND `UserDefaults`. |
| `FavoriteManager.swift` | 51 | Wraps Apple Music's personal song rating API (`PUT /v1/me/ratings/songs/{id}`). |
| `FeedbackView.swift` | 217 | "Send Feedback" / "Suggest a Station" sheet. Pre-populates `MFMailComposeViewController`. |
| `LCDTickerView.swift` | 147 | Top-of-screen LCD (time, date, temperature, conditions, location). Uses CryoKit's `CryoWeatherManager`. |
| `PlaylistManager.swift` | 86 | Per-station thumbs-up playlists + "Shazamed Songs" playlist. Find-or-create idempotency. |
| `SettingsView.swift` | 276 | Settings sheet. Includes `AirPlayButton` (UIKit `AVRoutePickerView` bridge). |
| `ShazamManager.swift` | 124 | Wraps ShazamKit. Updates `matchedTitle` / `matchedArtist` / `noMatch`. |
| `StationFailureMonitor.swift` | 151 | 3-second post-tap playback check. Four preflight gates → email-report alert. |
| `StationGrouping.swift` | 76 | Sub-buckets Apple Radio. Defines `hiddenInPicker` set. |

### Views — `CryoTunes Player/Views/`

| File | Responsibility |
|---|---|
| `AlbumDetailView.swift` | Album sheet — list tracks, play whole album. |
| `CryoSleepTimerPicker.swift` | Sleep timer picker (Off / 30m / 1h / 2h / 4h). Resets to Off if expired. |
| `CryoStationPicker.swift` | Station picker. Sub-sections Apple Radio. Filters `isHiddenInPicker` stations. |
| `CryoTransportControls.swift` | Play / pause / skip / shuffle / repeat / thumbs-up / thumbs-down. |

### Configuration

| File | Purpose |
|---|---|
| `Info.plist` | Permission usage descriptions + Background Modes (audio). |
| `CryoTunes_Player.entitlements` | iCloud Container, CloudKit, KVS, APS development. |
| `Assets.xcassets/` | App icon (light + dark), placeholder, accent colors. |

## Frameworks and APIs

| Framework | Used for | Key calls / types |
|---|---|---|
| **SwiftUI** | All UI | `@State`, `@Bindable`, `@Observable`, `View`, `Sheet`, `Alert`, `AsyncImage` |
| **MusicKit** | Stations, playback, library, ratings | `ApplicationMusicPlayer.shared`, `MusicCatalogResourceRequest<Station>`, `MusicLibrary.shared`, `MusicAuthorization.currentStatus`, `MusicDataRequest` |
| **ShazamKit** | Song identification | `SHManagedSession` (in `ShazamManager.swift`) |
| **WeatherKit** | LCD ticker (via CryoKit) | `WeatherService` |
| **CoreLocation** | Weather lookup needs user location | `CLLocationManager` (in CryoKit) |
| **AVKit** | AirPlay route picker | `AVRoutePickerView` |
| **MessageUI** | Email composer | `MFMailComposeViewController` |
| **Network** | Reachability preflight | `NWPathMonitor`, `NWPath.Status` |
| **Foundation** | Persistence, JSON, dates | `UserDefaults`, `NSUbiquitousKeyValueStore`, `JSONEncoder/Decoder` |
| **UIKit** (selectively) | Bridges + system info | `UIDevice`, `UIApplication.shared.open(_:)`, `UIViewRepresentable` |
| **CryoKit** | Shared player + catalog + weather + reusable views | See Architecture |

### API contract notes

- **Apple Music personal ratings** (`FavoriteManager.swift`): `PUT https://api.music.apple.com/v1/me/ratings/songs/{songID}`, body `{ "type": "ratings", "attributes": { "value": 1 | -1 } }`. Auth handled automatically by `MusicDataRequest`.
- **Side effect of `value: 1`**: song added to "Favorite Songs" + station playlist.
- **Side effect of `value: -1`**: removed from "Favorite Songs" + global "less like this" signal.
- **MusicKit station-by-ID lookup**: `MusicCatalogResourceRequest<Station>(matching: \.id, equalTo: MusicItemID("ra.<digits>"))`. Returns nil for invalid station IDs (no thrown error).
- **Critical limitation:** third-party apps can play Apple-curated radio (`ra.` IDs) but **not** Apple Music's relayed terrestrial broadcasts. Same `ra.` IDs that play in Apple's first-party Music app return nil here.

## Entitlements and permissions

### `Info.plist` usage descriptions

| Key | Value |
|---|---|
| `NSLocationWhenInUseUsageDescription` | "CryoTunes Player uses your location to display local weather conditions." |
| `NSAppleMusicUsageDescription` | "CryoTunes Player needs access to Apple Music to stream stations and display album art." |
| `NSMicrophoneUsageDescription` | "CryoTunes Player uses the microphone to identify songs with Shazam." |
| `UIBackgroundModes` | `["audio"]` — required for music to keep playing when app is backgrounded |

### `.entitlements`

| Key | Why |
|---|---|
| `aps-environment` (development) | Push (development cert) — required for some MusicKit features |
| `com.apple.developer.icloud-services` (CloudKit) | Future use for cross-device sync |
| `com.apple.developer.ubiquity-kvstore-identifier` | iCloud KVS for `DislikeManager` cross-device sync |

### Capabilities to enable in Xcode

1. **iCloud** — Key-value storage checked
2. **Background Modes** — Audio, AirPlay, Picture in Picture
3. **Push Notifications** — checked

## Build, archive, and distribute

### Local debug build

1. Open `CryoTunes Player.xcodeproj` in Xcode.
2. Wait for Swift Package resolution (CryoKit + dependencies). If "No such module 'CryoKit'", do **File → Packages → Reset Package Caches**.
3. Pick a real iPhone or simulator destination.
4. ⌘R to build + run.
5. On first launch on a real device, MusicKit prompts for Apple Music access — grant it.

### Archive + submit

1. Bump version + build (both monotonic past previous submission).
2. Verify CryoKit version: File → Packages → Update to Latest Package Versions.
3. Archive: Product → Destination = Any iOS Device (arm64) → Archive.
4. Distribute: Window → Organizer → Distribute App → App Store Connect → Upload.
5. Wait ~5–30 minutes for processing.
6. In App Store Connect: select build, fill in What's New, submit for review.

### What's New text style

- 3 short bullets, user-facing language
- Avoid the word "demo" (App Store rejects demo-framed apps)
- Sign-on at top, sign-off at bottom (radio-announcer analogy)

### Common archive failures

| Failure | Cause | Fix |
|---|---|---|
| "No such module 'CryoKit'" | Package not resolved | File → Packages → Reset Package Caches |
| "Provisioning profile doesn't include push notifications" | Capabilities tab missing Push | Signing & Capabilities → + Capability → Push Notifications |
| `name` capture warning | Pre-existing in `MusicPlaybackManager.swift:168` | Unrelated to current change; leave alone |
| Archive missing iCloud entitlement | Both `.entitlements` files out of sync | Make sure both files have identical iCloud KVS entries |

## Symptom → recovery troubleshooting

### User taps a station, nothing plays, no error visible

- **Cause:** Station's catalog entry is stale. Silent-fail is intentional UX (per design decision 2026-04-29 — see Decision Log).
- **Diagnostics:** Search the station name in Apple Music app. If dead there too, the catalog entry is dead. The `StationFailureMonitor` should pop an alert.
- **Recovery:** Add the station to `hiddenInPicker` in `StationGrouping.swift`. Don't remove the catalog entry from CryoKit.

### Album art doesn't update on track change

- **Cause:** `playerManager.currentArtworkURL` published timing race.
- **Recovery:** Usually a CryoKit fix. Per CryoKit consent rule, get express written consent before editing.

### Music stops when the screen locks

- **Cause:** Background Audio mode missing from Info.plist.
- **Recovery:** Verify `UIBackgroundModes = ["audio"]`.

### iCloud KVS dislikes don't sync across devices

- **Diagnostics:** Both devices same iCloud account? iCloud Drive on? KVS identifier matches?
- **Recovery:** Settings → Apple ID → iCloud → CryoTunes Player enabled. Local UserDefaults still works as fallback.

### Sleep timer reads "1h" with nothing playing

- **Cause:** Old timer state persisted across launches.
- **Recovery:** Fixed in commit `623e156`. Check `CryoSleepTimerPicker.swift` if it reappears.

### Shazam button does nothing

- **Diagnostics:** Microphone permission granted? Apple's Shazam servers rate-limit batch use.
- **Recovery:** Re-prompt for mic permission. Check `ShazamManager.swift` if chronic.

### "Suggest a Station" / "Send Feedback" doesn't open mail composer

- **Cause:** `MFMailComposeViewController.canSendMail()` returns false.
- **Recovery:** User must add a mail account to Apple Mail.

### App rejected for screenshots showing third-party album art

- **Cause:** Guideline 5.2.1 — third-party IP in screenshots.
- **Recovery:** Replace screenshots with overlays/placeholders. Withdraw + resubmit fresh build.

## Decision log

### Why does silent-fail-on-station-tap exist?

Original behavior (pre-2026-04-29): CryoKit set an `errorMessage` for both **cosmetic** failures (failed metadata-name search to label the station) AND real ones. False-positive banners every few minutes.

Decision (2026-04-29 commit `06a1852`): CryoTunes Player **stops reading `errorMessage` entirely**. CryoKit's data layer keeps the field, but presentation ignores it.

Bona-fide signal layer added later (commit `5ec7f84`, 2026-05-01): `StationFailureMonitor` checks the actual `ApplicationMusicPlayer.shared.state.playbackStatus` 3 seconds after a tap. Four preflight gates → email-report alert. Restores user feedback on REAL catalog failures.

### Why are some stations hidden?

Three confirmed broken on real-device test 2026-05-01: **Bossa Lounge Radio** (`ra.882820073`), **My Personal Station**, **Tibetan Singing Bowls**. Catalog entries stay in CryoKit (data is canonical, never destroyed). Presentation hides them via `hiddenInPicker`.

### Why no terrestrial broadcasts (KROQ, KIIS-FM, etc.)?

Tried 2026-05-01 — added 12 terrestrial broadcasts to CryoKit, all silently failed. **Root cause: MusicKit limitation.** Apple Music's first-party app plays broadcast FM streams via licensed terrestrial-radio partnerships. MusicKit's third-party API doesn't expose those streams. Same-day reverted (CryoKit commit `472736b`).

### Why is Apple Radio sub-bucketed?

Without bucketing, the 32-entry list becomes scroll fatigue. Sub-bucketing matches Apple Music's own organization. Decision lives in CryoTunes Player's `StationGrouping.swift` (presentation layer), not CryoKit (data layer) — Tally Matrix Clock chooses its own grouping.

### Why iCloud KVS, not CloudKit, for dislikes?

KVS is much simpler (key-value, max 1MB total per app). Dislikes are a small set of strings keyed by station name — fits trivially. UserDefaults is kept as offline cache.

### Why the welcoming opener + "— Michael" sign-off in feedback emails?

Per direct user request 2026-05-01: "thank you for using CryoTunes Player and helping me make it the best app it can be" — genuine, humble voice, sign-off so user knows a person reads these.

## Version history

| Version | Build | Date | Notes |
|---|---|---|---|
| 1.0 | 1 | 2026-03-26 | Initial release. Retro UI, 80+ stations, MusicKit, LCD ticker, settings. |
| 2.1 | — | 2026-03-31 | CryoKit shared engine. Shuffle / Repeat All / Repeat One. My Music browse. |
| 2.2 | — | 2026-03-31 | CryoKit shared views consolidated. Submitted. |
| 2.3 | — | 2026-04-01 | Track progress bar. Next/prev track icons. |
| 2.4 | 2.5 | 2026-04-02 | Playlist reveal. Song counts. Play All. 18pt fonts in My Music. |
| 2.4.6 | 3 | 2026-04-29 | Apple Music thumbs-up/down ratings. iCloud KVS for dislikes. errorOverlay binding stripped (silent-fail-by-design). |
| 2.5.0 | 5 | 2026-05-01/02 | 19 new Apple Radio stations. Sub-bucketed picker. Hidden-station filter. Broken-station auto-report alert. Suggest a Station button. Welcoming opener + sign-off. |

## Future work

### Pending

- Custom background image (PhotosPicker) — z-order issue blocks ship
- AirPlay 2 picker — partially in via `AirPlayButton`, needs polish
- Now Playing info on lock screen
- Graceful error messages (no subscription, no network) — currently silent

### Future enhancements

- Tally Matrix Clock leader/follower sync via CloudKit
- iCloud sync for settings + background image across devices
- Dark/light automatic icon switching (iOS 18+)
- Additional color themes beyond ice blue
- Landscape mode
- iPad support
- Widget for home screen
- Easter egg
- Queue position persistence

### Known issues

- Pre-existing `name` capture warning in `MusicPlaybackManager.swift:168`. Predates current code; left untouched per scope discipline.
- Bossa Lounge / My Personal / Tibetan Singing Bowls hidden in picker; flip the hidden flag if a future CryoKit update fixes them.

---

[Portfolio](https://fluharty.me) • [GitHub](https://github.com/fluhartyml) • [Email](mailto:michael.fluharty@mac.com) • [EULA](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

Licensed under GPL v3 — share and share alike with attribution required.
