# Platform parity

Which platform implements which requirement from
[`business-requirements.md`](business-requirements.md), and in what shape.
Update the row in the same change that alters a platform's behavior.

✓ implemented · ◐ implemented differently or partly · ○ open/deferred ·
– not applicable

Both columns were checked row by row against the code on each app's `main`
(2026-12-05), by reading it: what only shows on a device (StandBy, Smart
Stack, iCloud and backup restore, screen reader behavior, background budgets,
rendered target sizes) is not verified. FR14a was checked on the iOS
status-expiry branch ([#25]) and on Android's `main`, where it has landed.

A gap with an open issue links to it; one without is deferred or has none yet.

## Functional

| # | iOS | Android |
|---|-----|---------|
| FR1 | ✓ | ✓ |
| FR2 | ✓ | ✓ `SearchGrouping` ported to `:core` |
| FR3 | ✓ | ✓ two-phase search |
| FR4 | ✓ iPhone, iPad, Mac Catalyst manage; widget, watch, complications mirror | ✓ app manages; Glance widgets mirror |
| FR4a | ✓ iCloud | ○ deferred, no OS storage chosen; `allowBackup` is unset, so the platform's Auto Backup may carry the favorites — by default, not by design |
| FR4b | ○ export format and `Transferable` exist (`FavoritesExport`), but nothing in the UI offers them since 2026-11-03 ([#24]) | ○ deferred |
| FR5 | ✓ | ✓ on resume, pull-to-refresh, 30-min widget `updatePeriodMillis`; WorkManager only with alerts on |
| FR6 | ✓ App Group + watch sync | ✓ `AppContainer.reloadWidgets`; no watch |
| FR7 | ✓ | ✓ |
| FR8 | ✓ | ✓ reason field on the detail screen |
| FR9 | ✓ | ✓ "Geprüft"/"Datenstand", `STALE_AFTER_DAYS = 14` |
| FR10 | ◐ the bundled seed answers a failed request: favorites it knows turn unknown with a fresh check time, no failure shown. Only the rest keep their values, with one failure notice (shown and announced) for the list; no per-elevator mark ([#19]) | ◐ every favorite keeps its values and check time; a card above the list says how many were not refreshed and how old their status is, announced when it appears and after a manual refresh; no per-elevator mark ([#19]) |
| FR11 | ◐ offline search from the seed; status surfaces show the cache until a refresh fails, then unknown (FR10); watch complications have no seed and keep the cache ([#19]) | ✓ offline search from the seed; after a failed refresh favorites, their widget and the alert baseline keep the cache; nearby rows (no check time shown) turn unknown |
| FR12 | ✓ Apple Maps, Look Around preview | ✓ `geo:` intent, Street View preview |
| FR13 | ✓ complications, lock screen widgets, StandBy, Smart Stack | ✓ small widget tile (icon, count, word); no watch or lock screen surface exists |
| FR14 | ✓ | ✓ small tile shows no time |
| FR14a | ✓ `StatusExpiry`; both timeline providers schedule an entry at the expiry, so widgets, Lock Screen and complications flip without a reload. Rows in the larger widgets expire with the verdict | ◐ `StatusExpiry` in the favorites widget, all sizes; flips on the next render only (Glance has no scheduled entries), so not at all while the app is force-stopped |
| FR17 | ✓ | ✓ two-phase search with stale-snapshot banner; seed preview on first launch |
| FR18 | ✓ | ✓ `WelcomeGate`, onboarding sheets |
| FR19 | ✓ | ✓ |
| FR19a | ✓ | ◐ `PinnedAction` above the search field instead of the toolbar, with and without favorites ([#21]) |
| FR19b | ✓ | ○ Wear OS undecided ([#13]) |
| FR19c | ◐ `NearbyWidget` lists only stations with a broken or unknown elevator (small: the nearest such), otherwise one all-clear line ([#22]) | ✓ Glance `NearbyWidget`: the nearest station when small, the nearest three when wide, eight when tall, by distance only; reuses the app's location permission and says so without it |
| FR20 | ✓ App Shortcuts (Shortcuts app, Spotlight, Siri) | ◐ static launcher shortcuts open nearby/favorites, they report nothing; Assistant App Actions deferred ("effectively dead", [`android-plan.md`][android-plan]) |
| FR21a | ◐ local, inside a user-started live status (FR21); after a failed refresh (FR10) a standing disruption alerts again (broken → unknown → broken) ([#19]) | ✓ local notifications from standing opt-in alerts: WorkManager every 30 min, one channel; a failed refresh keeps the baseline, so nothing re-announces |

## Platform-specific

| # | iOS / watchOS | Android |
|---|---------------|---------|
| FR15 | ✓ | – Wear OS undecided ([#13]) |
| FR15a | ✓ | – |
| FR15b | ✓ | – |
| FR16, FR16a | ◐ watch complications as specified, except the nearby inline family (location glyph, no logo); the iPhone Lock Screen widgets name the app ("Hissi" in rectangular, "Hissi: …" inline and in VoiceOver) ([#20]) | – |
| FR20a | ✓ | – |
| FR21, FR21b, FR21c | ◐ ends at the first refresh after the 2 h or the repair, not by a timer; outdated marker on the Lock Screen and the watch, not in the Dynamic Island ([#23]) | – replaced by standing alerts (FR21a); a startable Live-Update surface is deferred |

## Quality

| # | iOS | Android |
|---|-----|---------|
| Q1 | ✓ Settings → Hissi → Language | ✓ `android:localeConfig`, Android 13+; follows the system language below |
| Q2 | ✓ VoiceOver | ✓ TalkBack; see the repo's `ACCESSIBILITY.md` for known barriers |
| Q3 | ✓ | ✓ no account, no tracking, no server of ours; Auto Backup is not switched off (FR4a) |
| Q4 | ✓ | ✓ same client logic in `:core` |
| Q5 | ✓ | ✓ WorkManager; OEM battery killers are the main reliability risk: the alerts section hints at the battery exemption and, on vendors with their own autostart manager, at a guide on hissi.app (steps unverified on devices) |
| Q6 | ◐ contrast guarded by `PaletteTests`; a few controls stay below 44 pt (known barriers in the repo's `ACCESSIBILITY.md`; [#7]) | ◐ contrast guarded by `PaletteTest`, the tint on its tonal fill only at 6.5:1; targets 48 dp or 44 dp on the listed controls, 24 dp floor elsewhere |

Data requirements (D1–D4) hold for both apps: same source, same seed (generated
in Hissi-iOS, copied to Hissi-Android per release).

## Deliberate divergences

| Topic | iOS | Android | Why |
|---|---|---|---|
| Disruption monitoring | user-started live status, 2 h or until repaired | standing alerts | both alert locally, no push server; the iOS session model follows from what Live Activities allow without one, Android's background work can watch permanently |
| Watch | watchOS app + complications | none | Wear OS: decide after v1; notification mirroring covers the basic need |
| Voice/shortcut answers | App Intents | launcher shortcuts only | Assistant App Actions are effectively dead ([`android-plan.md`][android-plan]); the widget covers the unopened answer |

[android-plan]: https://github.com/a11yland/Hissi-Android/blob/main/docs/android-plan.md
[#7]: https://github.com/a11yland/Hissi/issues/7
[#13]: https://github.com/a11yland/Hissi/issues/13
[#19]: https://github.com/a11yland/Hissi/issues/19
[#20]: https://github.com/a11yland/Hissi/issues/20
[#21]: https://github.com/a11yland/Hissi/issues/21
[#22]: https://github.com/a11yland/Hissi/issues/22
[#23]: https://github.com/a11yland/Hissi/issues/23
[#24]: https://github.com/a11yland/Hissi/issues/24
[#25]: https://github.com/a11yland/Hissi/issues/25
