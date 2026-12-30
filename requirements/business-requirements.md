# Business requirements

Hissi answers one question for people who depend on elevators: **"Do the
elevators on my route work right now?"** It covers public transport in Berlin
and Brandenburg (VBB) and Deutsche Bahn stations across Germany.

This file says what Hissi does for its users and why. A requirement applies to
every platform unless it is listed under
[Platform-specific requirements](#platform-specific-requirements). What each
app has built is in [`parity.md`](parity.md); how it is built is in
[`architecture.md`](../architecture/architecture.md) and the
[contracts](../contracts).

Terms:

- *Phone app*: the main app. On iOS this includes the iPad and Mac versions.
- *Quick views*: everything that shows status without opening the app: home
  screen and lock screen widgets, the watch app and watch complications.
- *Overall status*: one status for all favorites together: all working,
  n broken, or unknown.
- *Service break*: the nights to Monday through Friday, 00:00 to 05:00
  (Europe/Berlin). Many stations are closed then and their elevators are
  reported as out of service; in the nights to Saturday and Sunday trains run
  through. One definition, used by the alerts (FR21a) and the history (FR27).

## Users

| Persona | Need |
|---------|------|
| Wheelchair user who commutes daily | Know before leaving whether the elevators on the route work; a detour costs a lot of time |
| Parent with a stroller, traveler with luggage | Check one or two stations quickly before a trip |
| Caregiver | Check the stations that the person they care for uses |

## Use cases

**UC1 — Plan an accessible trip.** Before leaving home, the user searches a
station by name. They see every elevator there with its current status, where
it is (which platform or exit) and a map. Results are grouped by federal state.
At stations with both U-Bahn and S-Bahn, elevators are split by network
(U-Bahn, S-Bahn, regional trains), because a working S-Bahn elevator says
nothing about the U-Bahn one.

**UC2 — Watch the daily route.** The user marks elevators as favorites once.
After that, one look at the list shows the status of all of them and when
Hissi last checked. No account and no setup besides choosing favorites. The
favorites survive a reinstall or a new phone.

**UC3 — Check without opening the app.** A home screen widget shows how many
elevators are broken or unknown, or "all working". Watch complications show
the same on the wrist. Without favorites, or before the first sync, a quick
view shows the app logo or says "no favorites". It never shows a made-up
status.

**UC4 — Understand a disruption.** For a broken elevator, the user sees the
operator's reason (in German), the data source, the operator, how current the
information is, and where the station is, to plan a detour.

**UC5 — Poor conditions.** Without network, or when a data provider fails,
the app still finds stations (from a station list shipped with the app) and
shows the last known status. It marks that status as possibly out of date and
never makes one up.

**UC6 — Find a working elevator nearby.** Out in the city, the user wants to
know: which stations within walking distance have elevators, and do they
work? The search, the watch and a home screen widget answer this, with the
phone or the watch alone.

## Functional requirements

| # | Requirement | UC |
|---|-------------|----|
| FR1 | The user can search all covered elevators (D4) by station name, without an account | UC1 |
| FR2 | Search results are grouped by region, then station, then network. At stations with U-Bahn and S-Bahn, each elevator is assigned to its network. Elevators at a shared entrance form their own group. A station with several networks shows only its name as title; each network group inside it carries the network's logo | UC1 |
| FR3 | Search results and the elevator detail show the current status, also for elevators that are not favorites | UC1 |
| FR4 | The user adds and manages favorites only in the phone app. Quick views show them but cannot change them | UC2, UC3 |
| FR4a | Favorites survive a reinstall and reach the user's other devices, deletions included, through the user's own platform account (e.g. iCloud). Where the platform account only restores and does not sync, the user can turn on a sync to a storage of their choice instead; Hissi does not prescribe a provider. Hissi has no account of its own; without a platform account and without that sync everything still works on the device. A later app from the same developer under a new name takes over the favorites on its first start | UC2 |
| FR5 | The app updates all favorites together: every 30 minutes, when the app is opened or comes to the front, when the user asks, and in the background, so quick views stay current between uses | UC2, UC3 |
| FR6 | When the user changes favorites, quick views show the change at once, without waiting for the next update | UC2, UC3 |
| FR7 | Every elevator has one of three states: working, broken or unknown | all |
| FR8 | For a broken elevator, the app shows the reason for the disruption (in German where available). A working elevator never shows an old reason | UC4 |
| FR9 | The app shows two times: when it last checked, and how current the data provider's data is. It warns when that data is older than 14 days | UC2, UC4, UC5 |
| FR10 | If an update fails, the app keeps the previous status, marks the elevator as not updated and tells the user | UC5 |
| FR11 | Search works offline, using the station list shipped with the app (status unknown). Status views show the last saved status | UC5 |
| FR12 | The app shows the station on a map. A tap opens it in the platform's maps app | UC1, UC4 |
| FR13 | The smallest quick views (watch complications, lock screen, small widget) answer "Is my route okay?" with the overall status. Details per elevator are in the app | UC3 |
| FR14 | These views show no data age. The fixed update rhythm (FR5) keeps them current | UC3 |
| FR14a | If the app has not checked an elevator successfully for 2 hours (four update intervals, FR5), these views show it as unknown, without its reason or "since" time. An old "all working" never looks current (D3). Lists in widgets change together with the overall status. Where the platform allows it, the view changes by itself, without an update | UC3, UC5 |
| FR17 | Search shows results at once from saved data and updates them when new data arrives. While it updates, the user sees that statuses may still change. On the very first start, the app lists station names without status until data arrives; the user can already add these elevators as favorites | UC1, UC5 |
| FR17a | Before a query is typed, the search screen shows only the recent searches, collapsed. The action that deletes them all belongs to them and is hidden while they are collapsed. They are collapsed again every time the search opens or a search runs; the expanded state is not kept. Recent searches appear on no other screen | UC1 |
| FR18 | On first start, a one-time welcome introduces search, favorites and quick views. A release with release notes shows a one-time "What's New" screen; other releases show nothing | UC1–UC3 |
| FR18a | The app asks for a store rating at most once per version, and only after it has helped: never in an error or disruption state or over an open sheet. "Über Hissi" always offers "Hissi bewerten". Only local counters, nothing is sent (Q3) | — |
| FR19 | When the user taps a button and allows location access while the app is open, the app shows stations **within walking distance** (1 km) and their elevator status. The app names the distance. If no station is in reach, it says so instead of showing one a car ride away. The location stays on the device; it is never saved or sent (Q3) | UC1, UC6 |
| FR19a | The phone app always offers the nearby search: as a button in the toolbar of the favorites screen, with or without favorites. It finds the location and opens the nearby screen in one step: a screen of its own, titled "In deiner Nähe" with "Im Umkreis von 1 km" below, that shows the nearby stations only | UC6 |
| FR19b | The watch shows nearby stations by itself (own location, own station list), so it works without the phone: a nearby screen above the favorites, and an "In der Nähe" complication that opens it from the watch face. A tap on a station shows its elevators | UC6 |
| FR19c | A home screen widget shows nearby stations and their status, either only the nearest one or a list. Without location access for the widget, it says so. If the last successful status request is older than 2 hours (four update intervals, FR5), every station on the widget shows "unknown"; where the platform allows it, the widget changes by itself (D3) | UC5, UC6 |
| FR19d | In the phone app, a tap on a nearby station opens the station: all its elevators, grouped by network like in the search, with status and favorite star. If the station has only one elevator, that elevator's detail opens right away. Back returns to the nearby stations without putting the focus on the search field, so no keyboard covers them. The tap starts no search and adds nothing to the recent searches | UC6 |
| FR20 | The user gets an answer to "Is my route okay?" without opening the app: through the platform's shortcuts, search and voice assistant. These report the overall status and the status of each favorite, and work without any setup | UC2, UC3 |
| FR21 | The user can start a **live status**: a view that stays on the lock screen, and wherever else the platform shows what is going on, with the overall status and the most urgent favorites. Only the user starts it. For a trip it ends by itself after a fixed time. Where the platform allows it, the user can instead keep it running until they stop it; a platform that limits its duration may offer to run it until nothing is broken. The user can always stop it where it is shown | UC2, UC3 |
| FR21a | The app **alerts** the user when a favorite elevator breaks down or works again, also when no live status (FR21) runs. It is the app's only active warning, so it only fires on real changes and never repeats a known disruption. The user turns alerts on. During a service break alerts stay silent; at the first update after it the app announces what differs from the state it announced last, so the service break itself never alerts and a repair wakes nobody. A live status started for a trip still alerts at night; one without an end time stays silent during a service break. Alerts come from the device (no push server), so they can be late; how late differs by platform ([`parity.md`](parity.md)) | UC2, UC4 |
| FR21b | A live status never shows an old status as current. Without a push server it only updates when the app updates, so it names the time of the last check and marks itself as possibly out of date when an update is late | UC5 |
| FR22 | In the car, on the car's own screen, the app shows the saved stations with the status of their saved elevators, in the favorites' order, and when the status was checked or that the update failed. A station opens its saved elevators, broken first, and offers driving directions to it; without a known location it offers none rather than a wrong one (D3). The app updates when it opens in the car, every 10 minutes while it is on screen, and when the user asks. A status not checked successfully for 2 hours shows as unknown (FR14a). If the car limits the number of rows, stations with a broken elevator come first and the app names how many are hidden. Read-only: no search, no setup, nothing that asks for the phone | UC2, UC3 |
| FR23 | A tap on a widget opens the list it shows: the favorites widget the favorites, the nearby widget the nearby screen (FR19a). Where list and detail sit side by side, the list is visible afterwards, even if the user had hidden it | UC3, UC6 |
| FR24 | The favorites are the home screen: only there the app logo stands at the top leading corner and opens "Über Hissi". On the search screen, with or without a query, and on the nearby screen a back arrow stands in its place and returns to the favorites; a typed query is dropped | UC1, UC6 |
| FR25 | The user can put the favorites into an order of their own. Besides dragging, there is a way that needs no dragging: a mode started from the sort menu shows a button to move up and one to move down in every row. Assistive technologies get each button with the name of its row, and hear the new position after a move | UC2 |
| FR26 | Removing a favorite from the favorites list can be undone: the app offers the undo right after the removal, and the favorite returns to the place it had | UC2 |
| FR27 | The elevator detail shows how reliable the elevator has been: how many disruptions it had in the last 90 days and how long they lasted together, with the single disruptions below, newest first. Reports that overlap or follow each other within an hour are one disruption. A disruption shorter than 1 hour does not count, nor one that lies entirely within a service break. If the history covers the 90 days without a gap and holds no disruption, the app says that none was reported, not that there was none. Where a data provider has no history, it has a gap (the status was unknown at some time) or it cannot be loaded, the app shows nothing rather than a statement that may be wrong (D3). The history is requested only when a detail opens, for that one elevator (Q4) | UC2, UC4 |
| FR28 | Alerts (FR21a) and the live status (FR21) are turned on at one place: behind the bell on the favorites screen. The bell shows, also in words, whether nothing is on, alerts are on or a live status runs | UC2 |
| FR29 | Where alerts or a live status cannot work because the user or the system has turned off what they depend on (notifications, background updates), the app says so at the place where they are turned on, and leads to the setting if the user can change it | UC2, UC5 |

Retired IDs, never to be reused: FR4b (favorites export as a file, removed on
2026-12-14).

## Platform-specific requirements

Requirements that only make sense on the named platform. Same ID space as
above.

| # | Platform | Requirement | UC |
|---|----------|-------------|----|
| FR15 | watchOS | Complications exist for all four watch face families (circular, rectangular, inline, corner) and in the Smart Stack, so they fit every watch face | UC3 |
| FR15a | iOS | The overall status is also available on the iPhone lock screen (circular, rectangular, inline), so the user sees it without unlocking | UC3 |
| FR15b | iOS, watchOS | In a widget stack, quick views rank themselves by how bad the news is: a broken elevator comes to the top by itself; "all working" never pushes aside what the user chose | UC3 |
| FR16 | iOS, watchOS | Complications show the app logo instead of the app name: next to the status in rectangular and inline, alone in the small families of the nearby complication. The circular and corner status complications use all their space for the status (shape, word, color gauge); there, the position on the watch face identifies the app. VoiceOver never says "Hissi" (the system doesn't either) but names the subject: "2 Lifte außer Betrieb", "Alle Lifte in Betrieb", "Lifte in der Nähe" | UC3 |
| FR16a | iOS, watchOS | Without favorites, the status complication shows only the logo (circular, corner) or the logo and "Keine Favoriten" (rectangular, inline); VoiceOver reads "Keine Lift-Favoriten". Complications need a paired iPhone with at least one favorite | UC3 |
| FR20a | iOS | The shortcut for a single elevator passes that elevator on to other apps. Where the system allows it, it goes as a *place* (station name and coordinates), e.g. into directions when the elevator is broken. Without coordinates, no place is offered rather than a wrong one (D3). Nothing in Hissi imports elevators or favorites (FR4) | UC2, UC4 |
| FR21c | watchOS | A running live status also appears in the watch Smart Stack. It looks like the status complication (logo, overall status, station) plus its countdown and out-of-date marker. The user stops it on the phone; the watch only shows it | UC3 |

## Data requirements

| # | Requirement |
|---|-------------|
| D1 | The main data provider is transit.accessibility.cloud, which collects the operators' feeds (incl. DB FaSta, BVG) itself. Where it has no coverage, the apps may add a regional operator's feed as a further provider. Each provider fails on its own: if one fails, its elevators show "unknown" (D3) and the others are not affected |
| D2 | The station list shipped with the app comes from the same providers. Elevators that cannot be assigned to a station are left out; gaps in a provider's data are reported to that provider, not patched in the app ([seed catalog](../contracts/seed-catalog.md)) |
| D3 | "Unknown" is better than a wrong answer: if a source delivers no usable status, the app shows "unknown", never a false "working" |
| D4 | Coverage: all networks in Berlin and Brandenburg, plus Deutsche Bahn elevators everywhere else in Germany, as far as transit.accessibility.cloud provides them (extended beyond Berlin and Brandenburg on 2026-11-21). The station list shipped with the app covers BVG, VBB and DB nationwide |

## Quality requirements

| # | Requirement |
|---|-------------|
| Q1 | The app is fully available in German and English. The user chooses the language per app in the system settings. Elevator descriptions follow that language where the provider has a translation, otherwise they are German |
| Q2 | The app is fully usable with the platform's screen reader (VoiceOver, TalkBack). Status is never shown by color alone |
| Q3 | No accounts, no tracking. Favorites stay on the user's devices, in their own platform account and, if they turn the sync on, in a storage they choose (FR4a), never on a server of ours |
| Q4 | Hissi keeps the load on each data provider low: few requests, and only the data it needs ([architecture](../architecture/architecture.md#goals)) |
| Q5 | Background updates keep quick views current: in normal use, the last successful check is never older than 2 hours, so quick views rarely show "unknown" because of FR14a. Updates stay within the platform's limits for background work and add no work beyond the update rhythm (FR5), so Hissi does not drain the battery |
| Q6 | Touch targets are at least 44 pt/dp (WCAG 2.2 SC 2.5.5, AAA). Every color that carries text meets AAA contrast (7:1, SC 1.4.6): the accent color (buttons, links) on every background it appears on, and the white letters on the network badges. A unit test checks this. Status colors stay at AA for now |

## Out of scope

- Route or trip planning: Hissi informs about elevators; navigation stays in
  transport and maps apps.
- A push server, on any platform: no backend, no push tokens, no accounts
  (Q3). Alerts come from the device itself (FR21a), and statuses update only
  as often as the app does. A live status (FR21) therefore cannot start by
  itself when a disruption begins (FR21b).
- Reporting faults to operators.
- Escalators (elevators only).
- Coverage beyond D4 (more regional transport associations are being
  evaluated; nothing is committed).
