# Platform parity

What each app has built for each requirement in
[`business-requirements.md`](business-requirements.md). Update the row in the
same change that alters an app's behavior.

✓ done · ◐ partly or differently · ○ open or postponed · – not applicable

Both columns were checked row by row against the code on each app's `main` on
2026-12-05, by reading it. What only shows on a device is not verified:
StandBy, Smart Stack, iCloud and backup restore, screen reader behavior,
background limits, real target sizes. FR14a was checked later, once it had
landed on both `main` branches ([#25]).

A gap with an open issue links to it; a gap without one is postponed or not
yet tracked.

## Functional

| # | iOS | Android |
|---|-----|---------|
| FR1 | ✓ | ✓ |
| FR2 | ◐ a station with several networks still shows their logos in its title ([#36]) | ◐ same grouping logic as iOS; station title as on iOS ([#36]) |
| FR3 | ✓ | ✓ |
| FR4 | ✓ iPhone, iPad and Mac manage favorites; widgets, watch and complications show them | ✓ the app manages favorites; widgets show them |
| FR4a | ✓ iCloud | ○ postponed, no sync storage chosen yet. Android's own backup is not turned off, so it may restore favorites: by default, not by design |
| FR5 | ✓ | ✓ on return to the app, pull to refresh, widget update every 30 min; background updates only with alerts on |
| FR6 | ✓ widgets and watch get changes at once | ✓ widgets get changes at once; no watch |
| FR7 | ✓ | ✓ |
| FR8 | ✓ | ✓ reason on the detail screen |
| FR9 | ✓ | ✓ "Geprüft" and "Datenstand", warning after 14 days |
| FR10 | ◐ every favorite keeps its status and check time. A notice under the headline says how many were not updated and how old their status is; it is announced when it appears and after a manual refresh. No mark per elevator ([#31]) | ◐ every favorite keeps its status and check time. A card above the list says how many were not updated and how old their status is; it is announced when it appears and after a manual refresh. No mark per elevator ([#31]) |
| FR11 | ✓ offline search from the shipped station list. After a failed update, favorites, widgets and complications keep the saved status; nearby rows (which show no check time) turn unknown | ✓ offline search from the shipped station list. After a failed update, favorites, their widget and alerts keep the saved status; nearby rows (which show no check time) turn unknown |
| FR12 | ✓ Apple Maps, Look Around preview | ✓ opens the maps app, Street View preview |
| FR13 | ✓ complications, lock screen widgets, StandBy, Smart Stack | ✓ small widget (icon, count, word); there is no watch or lock screen view |
| FR14 | ✓ | ✓ the small widget shows no time |
| FR14a | ✓ widgets, lock screen and complications change by themselves at the expiry time. Lists in larger widgets expire with the overall status | ◐ in the favorites widget, all sizes. It changes only when the widget is next drawn, so not at all while the app is force-stopped |
| FR17 | ✓ | ✓ banner while updating; shipped station list on first start |
| FR17a | ○ recent searches are always expanded and share their screen with the nearby stations ([#36]) | ○ as on iOS ([#36]) |
| FR18 | ✓ | ✓ welcome and onboarding screens |
| FR18a | ○ ([#3]) | ○ ([#3]) |
| FR19 | ✓ | ✓ |
| FR19a | ◐ the button opens the search screen, titled "Letzte Suchen", with the nearby stations above the recent searches ([#36]) | ◐ a button above the search field instead of in the toolbar, with and without favorites ([#21]); opens the search screen as on iOS ([#36]) |
| FR19b | ✓ | ○ Wear OS not decided ([#13]) |
| FR19c | ✓ the nearest station when small, the nearest three when medium, eight when large, sorted by distance only. Every station shows "unknown" 2 hours after the last successful status request; the widget changes by itself at that time | – no nearby widget. With the "while in use" permission Android gives a widget no position while the app is in the background, so it mostly showed "location not available"; removed in 1.6. A launcher shortcut opens nearby instead (see "Deliberate differences") |
| FR19d | ✓ beside the list where the width is regular (iPad, Mac, iPhone Duo's inner display) | ✓ |
| FR20 | ✓ Shortcuts app, Spotlight, Siri | ◐ launcher shortcuts open nearby or favorites but report no status. Google Assistant actions postponed ("effectively dead", [`android-plan.md`][android-plan]) |
| FR21a | ◐ only inside a live status the user started (FR21). A failed update keeps the last known state, so nothing is repeated | ✓ alerts the user turns on and that keep running, checked every 30 min, one notification channel. A failed update keeps the last known state, so nothing is repeated |
| FR22 | ✓ CarPlay app (driving task category); directions open in Apple Maps on the car's screen. Not checked in a real car or with VoiceOver | ○ Android Auto, [#35] |
| FR23 | ◐ the widgets open their list, but a hidden sidebar stays hidden ([#36]) | ✓ one column only; no nearby widget (see below) |

## Platform-specific

| # | iOS / watchOS | Android |
|---|---------------|---------|
| FR15 | ✓ | – Wear OS not decided ([#13]) |
| FR15a | ✓ | – |
| FR15b | ✓ | – |
| FR16, FR16a | ◐ watch complications as specified, except the inline nearby complication (location icon, no logo). The iPhone lock screen widgets show the app name ("Hissi" in rectangular, "Hissi: …" inline and in VoiceOver) ([#20]) | – |
| FR20a | ✓ | – |
| FR21, FR21b, FR21c | ✓ a trip shows "ended" at its end time by itself and is removed when the app next runs; "until repaired" ends at the first update with nothing broken. Out-of-date marker on the lock screen, on the watch and in every Dynamic Island view | – replaced by standing alerts (FR21a); a live status the user can start is postponed |

## Quality

| # | iOS | Android |
|---|-----|---------|
| Q1 | ✓ Settings → Hissi → Language | ✓ language per app from Android 13; below that it follows the system language |
| Q2 | ✓ VoiceOver | ✓ TalkBack; known barriers in the repo's `ACCESSIBILITY.md` |
| Q3 | ✓ | ✓ no account, no tracking, no server of ours; Android's backup is not turned off (FR4a) |
| Q4 | ✓ | ✓ same request logic as iOS |
| Q5 | ✓; the 2 h target is not checked on a device | ✓; the 2 h target is not checked on a device, and without alerts there is no background work besides the widget update. Battery savers of some phone makers are the main risk. The alerts section points to the battery exemption and, for makers with their own autostart manager, to a guide on hissi.app (steps not checked on devices) |
| Q6 | ◐ a unit test checks contrast; a few controls stay below 44 pt (known barriers in the repo's `ACCESSIBILITY.md`; [#7]) | ◐ a unit test checks contrast; the accent color on its tinted background reaches only 6.5:1. Targets are 48 or 44 dp on the listed controls, at least 24 dp elsewhere |

Data requirements (D1–D4) hold for both apps: same provider, same shipped
station list (built in Hissi-iOS, copied to Hissi-Android for each release).

## Deliberate differences

| Topic | iOS | Android | Why |
|---|---|---|---|
| Disruption alerts | live status the user starts, 2 h or until repaired | standing alerts | Both alert from the device, without a push server. Without one, an iOS Live Activity cannot run permanently; Android background work can |
| Watch | watchOS app and complications | none | Wear OS: decide after v1; mirrored notifications cover the basic need |
| Nearby on the home screen | nearby widget (FR19c) | launcher shortcut that opens nearby in the app | iOS extends the app's location permission to its widgets. Android gives a widget a position in the background only with "Allow all the time", which needs a second permission dialog and Play's review for background location |
| Answers via voice and shortcuts | App Intents | launcher shortcuts only | Google Assistant actions are effectively dead ([`android-plan.md`][android-plan]); the widget answers without opening the app |

[android-plan]: https://github.com/a11yland/Hissi-Android/blob/main/docs/android-plan.md
[#3]: https://github.com/a11yland/Hissi/issues/3
[#7]: https://github.com/a11yland/Hissi/issues/7
[#13]: https://github.com/a11yland/Hissi/issues/13
[#20]: https://github.com/a11yland/Hissi/issues/20
[#21]: https://github.com/a11yland/Hissi/issues/21
[#25]: https://github.com/a11yland/Hissi/issues/25
[#31]: https://github.com/a11yland/Hissi/issues/31
[#35]: https://github.com/a11yland/Hissi/issues/35
[#36]: https://github.com/a11yland/Hissi/issues/36
