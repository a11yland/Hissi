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
| FR2 | ✓ | ✓ same grouping logic as iOS |
| FR3 | ✓ | ✓ |
| FR4 | ✓ iPhone, iPad and Mac manage favorites; widgets, watch and complications show them | ✓ the app manages favorites; widgets show them |
| FR4a | ✓ iCloud | ○ postponed, no sync storage chosen yet. Android's own backup is not turned off, so it may restore favorites: by default, not by design |
| FR5 | ✓ | ✓ on return to the app, pull to refresh, widget update every 30 min; background updates only with alerts on |
| FR6 | ✓ widgets and watch get changes at once | ✓ widgets get changes at once; no watch |
| FR7 | ✓ | ✓ |
| FR8 | ✓ | ✓ reason on the detail screen |
| FR9 | ✓ | ✓ "Geprüft" and "Datenstand", warning after 14 days |
| FR10 | ◐ the shipped station list answers a failed update: favorites it knows turn unknown with a fresh check time, and no failure is shown. Only the other favorites keep their status, with one failure notice for the list (shown and announced). No mark per elevator ([#19]) | ◐ every favorite keeps its status and check time. A card above the list says how many were not updated and how old their status is; it is announced when it appears and after a manual refresh. No mark per elevator ([#19]) |
| FR11 | ◐ offline search from the shipped station list. Status views show the saved status until an update fails, then unknown (FR10); watch complications have no shipped list and keep the saved status ([#19]) | ✓ offline search from the shipped station list. After a failed update, favorites, their widget and alerts keep the saved status; nearby rows (which show no check time) turn unknown |
| FR12 | ✓ Apple Maps, Look Around preview | ✓ opens the maps app, Street View preview |
| FR13 | ✓ complications, lock screen widgets, StandBy, Smart Stack | ✓ small widget (icon, count, word); there is no watch or lock screen view |
| FR14 | ✓ | ✓ the small widget shows no time |
| FR14a | ✓ widgets, lock screen and complications change by themselves at the expiry time. Lists in larger widgets expire with the overall status | ◐ in the favorites widget, all sizes. It changes only when the widget is next drawn, so not at all while the app is force-stopped |
| FR17 | ✓ | ✓ banner while updating; shipped station list on first start |
| FR18 | ✓ | ✓ welcome and onboarding screens |
| FR18a | ○ ([#3]) | ○ ([#3]) |
| FR19 | ✓ | ✓ |
| FR19a | ✓ | ◐ a button above the search field instead of in the toolbar, with and without favorites ([#21]) |
| FR19b | ✓ | ○ Wear OS not decided ([#13]) |
| FR19c | ◐ the nearby widget lists only stations with a broken or unknown elevator (small: the nearest such station); otherwise it shows one "all working" line ([#22]); no expiry ([#29]) | ◐ the nearest station when small, the nearest three when wide, eight when tall, sorted by distance only. Uses the app's location permission and says so when it is missing; no expiry ([#29]) |
| FR20 | ✓ Shortcuts app, Spotlight, Siri | ◐ launcher shortcuts open nearby or favorites but report no status. Google Assistant actions postponed ("effectively dead", [`android-plan.md`][android-plan]) |
| FR21a | ◐ only inside a live status the user started (FR21). After a failed update (FR10), a known disruption alerts again (broken → unknown → broken) ([#19]) | ✓ alerts the user turns on and that keep running, checked every 30 min, one notification channel. A failed update keeps the last known state, so nothing is repeated |

## Platform-specific

| # | iOS / watchOS | Android |
|---|---------------|---------|
| FR15 | ✓ | – Wear OS not decided ([#13]) |
| FR15a | ✓ | – |
| FR15b | ✓ | – |
| FR16, FR16a | ◐ watch complications as specified, except the inline nearby complication (location icon, no logo). The iPhone lock screen widgets show the app name ("Hissi" in rectangular, "Hissi: …" inline and in VoiceOver) ([#20]) | – |
| FR20a | ✓ | – |
| FR21, FR21b, FR21c | ◐ ends at the first update after 2 h or after the repair, not by a timer. Out-of-date marker on the lock screen and the watch, not in the Dynamic Island ([#23]) | – replaced by standing alerts (FR21a); a live status the user can start is postponed |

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
| Answers via voice and shortcuts | App Intents | launcher shortcuts only | Google Assistant actions are effectively dead ([`android-plan.md`][android-plan]); the widget answers without opening the app |

[android-plan]: https://github.com/a11yland/Hissi-Android/blob/main/docs/android-plan.md
[#3]: https://github.com/a11yland/Hissi/issues/3
[#7]: https://github.com/a11yland/Hissi/issues/7
[#13]: https://github.com/a11yland/Hissi/issues/13
[#19]: https://github.com/a11yland/Hissi/issues/19
[#20]: https://github.com/a11yland/Hissi/issues/20
[#21]: https://github.com/a11yland/Hissi/issues/21
[#22]: https://github.com/a11yland/Hissi/issues/22
[#23]: https://github.com/a11yland/Hissi/issues/23
[#25]: https://github.com/a11yland/Hissi/issues/25
[#29]: https://github.com/a11yland/Hissi/issues/29
