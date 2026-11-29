# Platform parity

Which platform implements which requirement from
[`business-requirements.md`](business-requirements.md), and in what shape.
Update the row in the same change that alters a platform's behaviour.

✓ implemented · ◐ implemented differently or partly · ○ open/deferred ·
– not applicable

- **iOS** column: taken as implemented — the requirements were written
  alongside the iOS app; not re-verified against the code, except FR10 and
  FR14a.
- **Android** column: derived from `Hissi-Android/docs/android-plan.md`,
  `CLAUDE.md` and spot checks in the code (2026-11-29).

## Functional

| # | iOS | Android |
|---|-----|---------|
| FR1 | ✓ | ✓ |
| FR2 | ✓ | ✓ `SearchGrouping` ported to `:core` |
| FR3 | ✓ | ✓ two-phase search |
| FR4 | ✓ iPhone, iPad, Mac Catalyst manage; widget, watch, complications mirror | ✓ app manages; Glance widgets mirror |
| FR4a | ✓ iCloud | ○ deferred, no `allowBackup` yet; no OS storage chosen |
| FR4b | ✓ share sheet (Files, AirDrop, Mail) | ○ deferred |
| FR5 | ✓ | ✓ on resume, pull-to-refresh, 30-min widget `updatePeriodMillis`; WorkManager only with alerts on |
| FR6 | ✓ App Group + watch sync | ✓ `AppContainer.reloadWidgets`; no watch |
| FR7 | ✓ | ✓ |
| FR8 | ✓ | ✓ reason field on the detail screen |
| FR9 | ✓ | ✓ "Geprüft"/"Datenstand", `STALE_AFTER_DAYS = 14` |
| FR10 | ◐ previous values kept, failure shown and announced once for the list; no per-elevator mark | ◐ same |
| FR11 | ✓ | ✓ bundled seed; stored favorites as cache |
| FR12 | ✓ Apple Maps, Look Around preview | ✓ `geo:` intent, Street View preview |
| FR13 | ✓ complications, lock screen widgets, StandBy, Smart Stack | ✓ small widget tile (icon, count, word); no watch or lock screen surface exists |
| FR14 | ✓ | ✓ small tile shows no time |
| FR14a | ✓ `StatusExpiry`; both timeline providers schedule an entry at the expiry, so widgets, Lock Screen and complications flip without a reload. Rows in the larger widgets expire with the verdict | ◐ `StatusExpiry` in the favorites widget, all sizes; flips on the next render only (Glance has no scheduled entries) |
| FR17 | ✓ | ✓ two-phase search with stale-snapshot banner; seed preview on first launch |
| FR18 | ✓ | ✓ `WelcomeGate`, onboarding sheets |
| FR19 | ✓ | ✓ |
| FR19a | ✓ | ✓ pinned action |
| FR19b | ✓ | ○ Wear OS undecided |
| FR19c | ✓ | ✓ `NearbyWidget` |
| FR20 | ✓ App Shortcuts (Shortcuts app, Spotlight, Siri) | ◐ static launcher shortcuts open nearby/favorites, they report nothing; Assistant App Actions deferred ("effectively dead", `android-plan.md`) |
| FR21a | ✓ local, inside a user-started live status (FR21) | ✓ local notifications from standing opt-in alerts: WorkManager every 30 min, one channel |

## Platform-specific

| # | iOS / watchOS | Android |
|---|---------------|---------|
| FR15 | ✓ | – Wear OS undecided |
| FR15a | ✓ | – |
| FR15b | ✓ | – |
| FR16, FR16a | ✓ | – |
| FR20a | ✓ | – |
| FR21, FR21b, FR21c | ✓ | – replaced by standing alerts (FR21a); a startable Live-Update surface is deferred |

## Quality

| # | iOS | Android |
|---|-----|---------|
| Q1 | ✓ Settings → Hissi → Language | ✓ `LocaleConfig`, Android 13+ |
| Q2 | ✓ VoiceOver | ✓ TalkBack; see the repo's `ACCESSIBILITY.md` for known barriers |
| Q3 | ✓ | ✓ nothing leaves the device (FR4a open) |
| Q4 | ✓ | ✓ same client logic in `:core` |
| Q5 | ✓ | ✓ WorkManager; OEM battery killers are the main reliability risk |
| Q6 | ✓ `PaletteTests` | ◐ contrast guarded by `PaletteTest`; targets 48 dp or 44 dp on the listed controls, 24 dp floor elsewhere |

Data requirements (D1–D4) hold for both apps: same source, same seed (generated
in Hissi-iOS, copied to Hissi-Android per release).

## Deliberate divergences

| Topic | iOS | Android | Why |
|---|---|---|---|
| Disruption monitoring | user-started live status, 2 h or until repaired | standing alerts | both alert locally, no push server; the iOS session model follows from what Live Activities allow without one, Android's background work can watch permanently |
| Watch | watchOS app + complications | none | Wear OS: decide after v1; notification mirroring covers the basic need |
| Voice/shortcut answers | App Intents | launcher shortcuts only | Assistant App Actions are effectively dead (`android-plan.md`); the widget covers the unopened answer |
