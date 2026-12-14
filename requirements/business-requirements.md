# Business Requirements

Hissi answers one question for people who depend on elevators — wheelchair
users, parents with strollers, travelers with luggage, anyone avoiding stairs:
**"Will the elevators on my route work, right now?"** for public transit in
Berlin and Brandenburg (VBB) and at Deutsche Bahn stations across Germany.

Requirements here are platform-neutral. Which platform implements what, and
how, is tracked in [`parity.md`](parity.md); requirements that exist only
because of one platform's surfaces are listed under
[Platform-specific requirements](#platform-specific-requirements).
The shared implementation is described in
[`architecture.md`](../architecture/architecture.md), the platform specifics in
[Hissi-iOS `docs/`](https://github.com/a11yland/Hissi-iOS/tree/main/docs) and
[Hissi-Android `docs/`](https://github.com/a11yland/Hissi-Android/tree/main/docs).

Terms: *phone app* = the main app (on iOS also its iPad and Mac build);
*glanceable surfaces* = everything that shows status without opening the app
(home screen widgets, lock screen widgets, watch app and complications).

## Users

| Persona | Need |
|---------|------|
| Wheelchair user, daily commuter | Know before departing whether the route's elevators run; alternatives cost real time |
| Stroller parent / traveler with luggage | Quick pre-trip check of one or two stations |
| Caregiver | Check the status of stations a dependent person uses |

## Use cases

**UC1 — Plan an accessible trip.** Search a station by name, see every elevator
there with live status, position (which platform/exit) and location on a map —
before leaving home. Stations are grouped by federal state and,
at S+U stations, split by network (U-Bahn/S-Bahn/Regionalverkehr), because "the
S-Bahn elevator works" and "the U-Bahn elevator works" are different answers.

**UC2 — Monitor the daily route.** Mark elevators as favorites once; afterwards
one glance at the list shows all of them with status and when they were last
checked. No accounts, no setup beyond picking favorites — and picking them
survives a reinstall or a new phone.

**UC3 — Glance without opening the app.** The home screen widget shows the
broken/unknown count (or "all working"); watch complications show the same from
the wrist. Without favorites (or before the first sync) a status surface shows
the app's logo or an explicit no-favorites state rather than a placeholder
verdict.

**UC4 — Understand a disruption.** For a broken elevator: the operator's German
disruption text, the data source, the operator, how fresh the information is,
and the station location for planning a detour.

**UC5 — Degraded conditions.** With no network or failing sources, the app
still searches (bundled catalog) and shows the last known status from cache —
clearly marked as possibly outdated, never silently fabricated.

**UC6 — Find a working elevator nearby, on the go.** Standing somewhere in
the city: which stations within walking distance have elevators, and do they
work? Answered from the search's nearby block, from the wrist, and from a home
screen widget — with the phone or the watch alone.

## Functional requirements

| # | Requirement | UC |
|---|-------------|----|
| FR1 | Search all covered station elevators (D4) by name, without an account | UC1 |
| FR2 | Group results region → station → network; split S+U stations per elevator; shared entrance elevators form their own group | UC1 |
| FR3 | Show live status in search results and pre-favorite detail, not only for favorites | UC1 |
| FR4 | Favorites are created and managed only in the phone app; glanceable surfaces mirror them read-only | UC2, UC3 |
| FR4a | Favorites survive a reinstall and follow the user to their other devices, removals included, via the OS storage of the user's own platform account (e.g. iCloud). No Hissi account; without a platform account everything works locally. A successor app from the same developer under another name takes the favorites over on first launch | UC2 |
| FR4b | Favorites can be exported as a file through the system share sheet: a backup the user holds, and the way to a successor app that shares no platform storage. Versioned format, no statuses. Export-only: Hissi imports no file (FR4) | UC2 |
| FR5 | Refresh all favorites together: automatically every 30 min, on app open/foreground, manually on demand, and in the background so glanceable surfaces stay fresh between sessions | UC2, UC3 |
| FR6 | Favorite changes reach glanceable surfaces immediately | UC2, UC3 |
| FR7 | Per elevator, distinguish three states: working / broken / unknown | all |
| FR8 | While broken, show the disruption reason (German where available); never show a stale reason on a working elevator | UC4 |
| FR9 | Show two timestamps: when the app last polled, and how fresh the source data is; warn when source data is older than 14 days | UC2, UC4, UC5 |
| FR10 | On source failure, keep the previous values, mark the elevator as not refreshed, and tell the user | UC5 |
| FR11 | Search works offline from a bundled catalog (status unknown); status surfaces fall back to the last cached state | UC5 |
| FR12 | Show station location on a tappable map that hands off to the platform's maps app | UC1, UC4 |
| FR13 | The smallest glanceable surfaces (complications, lock screen, small widget) answer "is my route okay?" with one aggregate verdict across all favorites (all working / n broken / unknown); per-elevator detail lives in the app | UC3 |
| FR14 | Those surfaces show no data age; freshness comes from the refresh cadence (FR5) | UC3 |
| FR14a | A verdict on those surfaces expires: once the last successful check is older than four refresh intervals (2 h, FR5), they show "unknown", so an old all-clear never passes as current (D3). Each elevator expires by its own check, taking its reason and "since" along; listed rows expire with the verdict. Where the platform allows it, the surface flips without waiting for a refresh | UC3, UC5 |
| FR17 | Search answers instantly from the newest local data and switches to live status once the refresh lands; a pending refresh is visibly signaled, so shown statuses never look final. On the very first launch the bundled catalog previews names (status unknown); previewed elevators can be favorited and bridge to their live records on the next refresh | UC1, UC5 |
| FR18 | First launch shows a one-time welcome introducing search, favorites and glanceable surfaces; releases with curated notes show a one-time "What's New" sheet — releases without stay silent | UC1–UC3 |
| FR19 | With the user's explicit opt-in (contextual button, foreground-only location permission), the app suggests stations **within walking distance** (1 km) with their elevator status. The radius is named in the UI, and "nothing within reach" is said as such instead of listing a station a car ride away. The location is used on-device only, never stored or transmitted (Q3) | UC1, UC6 |
| FR19a | The nearby entry point is always reachable in the phone app — an action in the toolbar of the favorites screen, with and without favorites — and opens the location fix together with the search | UC6 |
| FR19b | The watch answers nearby on its own (own location, own catalog) so it works without the phone in reach: a nearby screen above the favorites list, and a dedicated "In der Nähe" complication that opens it from the face; tapping a station shows its elevators | UC6 |
| FR19c | A home screen widget shows the nearby stations and their status (nearest only / list). It reuses the catalog the app built, never builds one itself, and says so when location is not extended to it | UC6 |
| FR20 | The app answers "is my route okay?" without being opened: ready-made entries in the platform's shortcut, search and voice mechanisms report the aggregate verdict and any single favorite, and are available without the user configuring anything | UC2, UC3 |
| FR21a | The app **alerts** when a monitored elevator breaks down or works again. It is the app's only active warning, so it fires on real changes only and never re-announces a standing disruption. Local notification mechanisms only, never server push; monitoring is opt-in and its shape is platform-specific ([`parity.md`](parity.md)) | UC2, UC4 |

## Platform-specific requirements

Requirements that only make sense on the named platform's surfaces. Same ID
space as above.

| # | Platform | Requirement | UC |
|---|----------|-------------|----|
| FR15 | watchOS | Complications are available in all four watch face families (circular, rectangular, inline, corner) so the info fits any face layout, and in the watch Smart Stack | UC3 |
| FR15a | iOS | The same aggregate verdict is available on the iPhone lock screen (circular, rectangular, inline), the surface the user sees without unlocking | UC3 |
| FR15b | iOS, watchOS | Glanceable surfaces rank themselves inside a stack by how bad the news is: a broken elevator surfaces on its own, an all-clear never displaces what the user put there | UC3 |
| FR16 | iOS, watchOS | Complications identify the app by its logo, not its name. Rectangular and inline: logo next to the status. Nearby complication, small families: logo alone. Status complication, circular and corner: status only (shape, word, color gauge); the placement on the face identifies it. VoiceOver never says "Hissi" (the system doesn't either) but names the subject: "2 Lifte außer Betrieb", "Alle Lifte in Betrieb", "Lifte in der Nähe" | UC3 |
| FR16a | iOS, watchOS | Without favorites the status complication shows the logo alone (circular, corner) or the logo next to "Keine Favoriten" (rectangular, inline); VoiceOver reads "Keine Lift-Favoriten". Complications require a paired iPhone with at least one favorite | UC3 |
| FR20a | iOS | The single-elevator shortcut hands the checked elevator on as a value; where the system supports it, it travels into other apps as a *place* (station name + coordinates) — e.g. into directions when the elevator is broken. Export-only: nothing imports elevators or favorites (FR4), and without coordinates no place is offered rather than a wrong one (D3's spirit) | UC2, UC4 |
| FR21 | iOS | On request the user starts a **live status** for a trip: a Live Activity shows the aggregate verdict plus the most urgent favorites on the Lock Screen and in the Dynamic Island. It is started by the user, ends on its own (fixed duration, or as soon as nothing is broken any more) and can be stopped from the activity itself | UC2, UC3 |
| FR21b | iOS | A live status never presents an outdated status as current: without a push server its updates ride the refresh cadence, so it marks itself as possibly outdated once an update is overdue | UC5 |
| FR21c | watchOS | A running live status also appears in the watch's Smart Stack, in the same shape as the status complication (logo, verdict, station) plus its countdown and outdated marker; it is stopped from the phone, the watch shows it only | UC3 |

## Data requirements

| # | Requirement |
|---|-------------|
| D1 | Single status source: transit.accessibility.cloud, which aggregates the operator feeds (incl. DB FaSta, BVG) itself; the apps merge no other source |
| D2 | The bundled seed takes its elevators from the same source. The seed generator places elevators the platform hasn't linked to a station at the nearest rail station (public GTFS); elevators it can't place stay out, and coverage gaps are reported upstream rather than patched in the app |
| D3 | "Unknown" beats a wrong answer: a source with dead status data must surface as status-unknown, never as a false "working" |
| D4 | Coverage is Berlin + Brandenburg (all networks) plus the Deutsche Bahn elevators everywhere else in Germany — whatever transit.accessibility.cloud serves (widened from Berlin/Brandenburg only on 2026-11-21). The seed covers BVG, VBB and DB nationwide |

## Quality requirements

| # | Requirement |
|---|-------------|
| Q1 | The UI is fully available in German and English, switchable per app via the system's per-app language setting; station information (elevator descriptions) follows the chosen language where the sources provide it, falling back to German |
| Q2 | Fully usable with the platform's screen reader (VoiceOver, TalkBack); status is never conveyed by color alone |
| Q3 | No accounts, no tracking; favorites stay on the user's devices and in their own platform account (FR4a), never on a server of ours |
| Q4 | Be a polite API citizen: bounded request volume (shared refresh cadence, one targeted request per favorites refresh, cached and disk-persisted search catalog, `select[]`-trimmed responses) |
| Q5 | Background refresh fits the platform's background and battery budgets so glanceable surfaces stay useful without draining battery |
| Q6 | Touch targets meet 44 pt/dp (WCAG 2.2 SC 2.5.5, AAA); every color that carries text — the tint (buttons, links) on each ground it appears on, the white letter on the network badges — meets AAA contrast (SC 1.4.6, 7:1), guarded by a unit test; the status colors stay at AA for now |

## Out of scope

- Routing/trip planning — the app informs about elevators; navigation stays in
  transit/maps apps
- A push server, on every platform: no backend, no push tokens, no accounts
  (Q3). Alerts are local (FR21a) and status updates only as frequent as the
  app's own refreshes; on iOS the live status (FR21) therefore cannot start
  itself when a disruption appears (FR21b)
- Reporting defects to operators
- Escalators (elevator category only)
- Coverage beyond D4 (further regional transit associations are under
  evaluation, not committed)
