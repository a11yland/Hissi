# Platform parity

What each app has built for each requirement in
[`business-requirements.md`](business-requirements.md). Update the row in the
same change that alters an app's behavior.

✓ done · ◐ partly or differently · ○ open or postponed · – not applicable

Both columns were checked row by row against the code on each app's `main` on
2026-12-05, by reading it. What only shows on a device is not verified:
StandBy, Smart Stack, iCloud and backup restore, screen reader behavior,
background limits, real target sizes. FR14a was checked later, once it had
landed on both `main` branches ([#25]); FR10, FR16, FR16a and Q6 (iOS) again
on 2026-12-27, after the fixes of 1.7.0.

A gap with an open issue links to it; a gap without one is postponed or not
yet tracked.

## Functional

| # | iOS | Android |
|---|-----|---------|
| FR1 | ✓ | ✓ |
| FR2 | ✓ | ✓ same grouping logic as iOS |
| FR3 | ✓ | ✓ |
| FR4 | ✓ iPhone, iPad and Mac manage favorites; widgets, watch and complications show them | ✓ the app manages favorites; widgets show them |
| FR4a | ✓ iCloud | ○ no sync, and no backup by design: Android's own backup is not turned off, so it may restore favorites, together with everything else the app stores. Planned: a backup limited to the favorites and an optional sync to a file the user chooses ([#38]) |
| FR5 | ✓ | ✓ on return to the app, pull to refresh, widget update every 30 min; background updates only with alerts on |
| FR6 | ✓ widgets and watch get changes at once | ✓ widgets get changes at once; no watch |
| FR7 | ✓ | ✓ |
| FR8 | ✓ | ✓ reason on the detail screen |
| FR9 | ✓ | ✓ "Geprüft" and "Datenstand", warning after 14 days |
| FR10 | ✓ every favorite keeps its status and check time. A notice under the headline says how many were not updated and how old their status is; it is announced when it appears and after a manual refresh. Each affected row carries the mark "Nicht aktualisiert" (symbol and words), also in its spoken sentence | ✓ every favorite keeps its status and check time. A card above the list says how many were not updated and how old their status is; it is announced when it appears and after a manual refresh. Each affected row carries the mark "Nicht aktualisiert", also in its spoken sentence |
| FR11 | ✓ offline search from the shipped station list. After a failed update, favorites, widgets and complications keep the saved status; nearby rows (which show no check time) turn unknown | ✓ offline search from the shipped station list. After a failed update, favorites, their widget and alerts keep the saved status; nearby rows (which show no check time) turn unknown |
| FR12 | ✓ Apple Maps, Look Around preview | ✓ opens the maps app, Street View preview |
| FR13 | ✓ complications, lock screen widgets, StandBy, Smart Stack | ✓ small widget (icon, count, word); there is no watch or lock screen view |
| FR14 | ✓ | ✓ the small widget shows no time |
| FR14a | ✓ widgets, lock screen and complications change by themselves at the expiry time. Lists in larger widgets expire with the overall status | ◐ in the favorites widget, all sizes. It changes only when the widget is next drawn, so not at all while the app is force-stopped |
| FR17 | ✓ | ✓ banner while updating; shipped station list on first start |
| FR17a | ✓ | ✓ |
| FR18 | ✓ | ✓ welcome and onboarding screens |
| FR18a | ○ ([#3]) | ○ ([#3]) |
| FR19 | ✓ | ✓ |
| FR19a | ✓ | ✓ |
| FR19b | ✓ | ○ Wear OS not decided ([#13]) |
| FR19c | ✓ the nearest station when small, the nearest three when medium, eight when large, sorted by distance only. Every station shows "unknown" 2 hours after the last successful status request; the widget changes by itself at that time | – no nearby widget. With the "while in use" permission Android gives a widget no position while the app is in the background, so it mostly showed "location not available"; removed in 1.6. A launcher shortcut opens nearby instead (see "Deliberate differences") |
| FR19d | ✓ beside the list where the width is regular (iPad, Mac, iPhone Duo's inner display) | ✓ |
| FR20 | ✓ Shortcuts app, Spotlight, Siri | ◐ launcher shortcuts open nearby or favorites but report no status. Google Assistant actions postponed ("effectively dead", [`android-plan.md`][android-plan]) |
| FR21 | ✓ Live Activity on the lock screen and in the Dynamic Island. A trip shows "ended" at its end time by itself and is removed when the app next runs; "until repaired" ends at the first update with nothing broken | ○ ([#40]) |
| FR21a | ◐ only inside a live status the user started (FR21). A failed update keeps the last known state, so nothing is repeated. No standing alerts, no quiet hours ([#40]) | ◐ alerts the user turns on and that keep running, checked every 30 min, one notification channel. A failed update keeps the last known state, so nothing is repeated. No quiet hours ([#40]) |
| FR21b | ✓ out-of-date marker on the lock screen, on the watch and in every Dynamic Island view | ○ ([#40]) |
| FR22 | ✓ CarPlay app (driving task category); directions open in Apple Maps on the car's screen. Checked in a car on 2026-12-26, with VoiceOver | ○ Android Auto, postponed |
| FR23 | ✓ | ✓ one column only; no nearby widget (see below), the nearby launcher shortcut opens the nearby screen |
| FR24 | ✓ | ✓ the search field's own close button is gone; its X only clears the query |
| FR25 | ✓ | ✓ the buttons also work with a keyboard |
| FR26 | ✓ swipe "Entfernen". The undo stays until it is closed, another favorite is removed or the favorites are left. The status of the restored favorite is refreshed at once | ✓ star in the list. The undo goes after 10 s; with a screen reader on it stays until dismissed. The favorite returns with its last status |
| FR27 | ○ ([#39]) | ○ ([#39]) |
| FR28 | ◐ the bell opens the live status only and shows whether it runs ([#40]) | ◐ the bell opens the alerts only and shows whether they are on ([#40]) |
| FR29 | ○ nothing says when Background App Refresh is off or paused; the bell is hidden while Live Activities are off ([#40]) | ✓ the alerts sheet says when notifications are off and points to the battery exemption (Q5) |

## Platform-specific

| # | iOS / watchOS | Android |
|---|---------------|---------|
| FR15 | ✓ | – Wear OS not decided ([#13]) |
| FR15a | ✓ | – |
| FR15b | ✓ | – |
| FR16, FR16a | ✓ the logo, never the name: on the iPhone lock screen widgets, in the watch complications (the inline nearby complication included) and in VoiceOver's sentence | – |
| FR20a | ✓ | – |
| FR21c | ✓ | – Wear OS not decided ([#13]) |

## Quality

| # | iOS | Android |
|---|-----|---------|
| Q1 | ✓ Settings → Hissi → Language | ✓ language per app from Android 13; below that it follows the system language |
| Q2 | ✓ VoiceOver | ✓ TalkBack; known barriers in the repo's `ACCESSIBILITY.md` |
| Q3 | ✓ | ✓ no account, no tracking, no server of ours; Android's backup is not turned off (FR4a) |
| Q4 | ✓ | ✓ same request logic as iOS |
| Q5 | ✓; the 2 h target is not checked on a device | ✓; the 2 h target is not checked on a device, and without alerts there is no background work besides the widget update. Battery savers of some phone makers are the main risk. The alerts section points to the battery exemption and, for makers with their own autostart manager, to a guide on hissi.app (steps not checked on devices) |
| Q6 | ✓ a unit test checks contrast; the controls that were below 44 pt are at least 44 pt tall. Not checked on a device at the largest text sizes (known barriers in the repo's `ACCESSIBILITY.md`) | ◐ a unit test checks contrast; the accent color on its tinted background reaches only 6.5:1. Targets are 48 or 44 dp on the listed controls, at least 24 dp elsewhere |

Data requirements (D1–D4) hold for both apps: same provider, same shipped
station list (built in Hissi-iOS, copied to Hissi-Android for each release).

## Deliberate differences

| Topic | iOS | Android | Why |
|---|---|---|---|
| Disruption alerts | live status the user starts, 2 h or until repaired | standing alerts, and a live status for 2 h or until the user stops it | Both alert from the device, without a push server. Without one, an iOS Live Activity cannot run permanently; Android background work can |
| Watch | watchOS app and complications | none | Wear OS: decide after v1; mirrored notifications cover the basic need |
| Nearby on the home screen | nearby widget (FR19c) | launcher shortcut that opens nearby in the app | iOS extends the app's location permission to its widgets. Android gives a widget a position in the background only with "Allow all the time", which needs a second permission dialog and Play's review for background location |
| Answers via voice and shortcuts | App Intents | launcher shortcuts only | Google Assistant actions are effectively dead ([`android-plan.md`][android-plan]); the widget answers without opening the app |

[android-plan]: https://github.com/a11yland/Hissi-Android/blob/main/docs/android-plan.md
[#3]: https://github.com/a11yland/Hissi/issues/3
[#13]: https://github.com/a11yland/Hissi/issues/13
[#25]: https://github.com/a11yland/Hissi/issues/25
[#38]: https://github.com/a11yland/Hissi/issues/38
[#39]: https://github.com/a11yland/Hissi/issues/39
[#40]: https://github.com/a11yland/Hissi/issues/40
