# Architecture

How the Hissi apps are built, on every platform: goals, the shared core and
its rules. The *why* is in
[`business-requirements.md`](../requirements/business-requirements.md), data
formats are in [`contracts/`](../contracts). Platform specifics (targets,
widgets, background work, distribution) stay in
[Hissi-iOS `docs/architecture.md`](https://github.com/a11yland/Hissi-iOS/blob/main/docs/architecture.md)
and [Hissi-Android `docs/`](https://github.com/a11yland/Hissi-Android/tree/main/docs).

## Goals

| Goal | Consequence | Req. |
|---|---|---|
| No backend | No server, push service or account of ours. Every client talks to the data source directly; alerts are local | Q3, FR21a |
| Few data sources | transit.accessibility.cloud is the main source, for live data and the bundled seed; a regional feed is added only where it has no coverage. Sources fail independently. Gaps in a source's data are reported to that source, not patched in the app | D1, D2 |
| Unknown beats wrong | Every step that combines data (join, merge, overall status) keeps "unknown" separate and never produces a false "working" or a false "all working" | D3, FR7 |
| Native per platform, one behavior | Each app is native (Swift/SwiftUI, Kotlin/Compose). The logic without UI or platform code lives in a shared core: iOS `Shared/` and Android `:core`, ported by hand with the same type names. Both run their tests against the same JSON fixtures, so a difference between them fails CI. Kotlin Multiplatform was rejected (see Hissi-Android [`docs/android-plan.md`](https://github.com/a11yland/Hissi-Android/blob/main/docs/android-plan.md)) | — |
| One update path | App, widgets, watch, car, alerts and shortcuts update through the same code and pass the result to every view, so no view shows older data than another | FR5, FR6 |
| Low load on the data providers | Few requests: one shared update rhythm, one targeted request per favorites update, a catalog that is cached and saved to disk, responses limited to the needed fields (`select[]`) | Q4 |
| The phone app owns the favorites | Created and managed only there; every other view only shows them | FR4 |

## Shared core

Same names on both platforms unless noted.

| Type | Role |
|---|---|
| `AccessibilityCloudClient` | requests, tolerant parsing, `join` of the three collections into `Equipment` (Android splits network and pagination into `TransitApi`) |
| `EquipmentCatalog`, `CatalogCache` | joined catalog: cache, persistence, seed overlay, name filter |
| `SeedCatalog` | the bundled catalog ([contract](../contracts/seed-catalog.md)) |
| `StatusMerge` | applies fresh records to stored favorites, id migration |
| `MonitoredElevator` | a favorite with its last known status and both timestamps |
| `ElevatorRefresher` (iOS) / `FavoritesRefresher` (Android) | the single favorites refresh |
| `SearchGrouping`, `TransitRegion`, `TransitNetwork` | region → station → network grouping |
| `NearbyStations` | sorts the catalog by distance, on the device; the iOS nearby widget uses the catalog the app built and never builds one itself (FR19c) |
| `ElevatorSummary` | the overall status |
| `StatusExpiry` | presents a status without a recent successful check as unknown |
| `FavoritesOrdering` | displayed order of the favorites |
| `CarPlayContent` (iOS; Android open, [#35](https://github.com/a11yland/Hissi/issues/35)) | what the car's screen shows: stations, their status, their elevators |
| `LiveStatus` (iOS) / `DisruptionAlert` (Android) | alert transition rules |
| `RefreshInterval` | update intervals |
| `Palette`, `WCAGContrast` / `WcagContrast` | colors and their contrast tests |

## Data source

[transit.accessibility.cloud](https://transit.accessibility.cloud) is a Payload
CMS with three flat collections — Elevators, StatusSpans, StopPlaces — joined
in the app by id ([contract](../contracts/transit-api.md)). The provider
reads the operator feeds itself (incl. DB FaSta, about every 2 min).

The join has no side effects: the elevator's own `operational_status` decides the status,
the current StatusSpan adds disruption text and the status-change date; unknown
stays unknown. The disruption text (`stateExplanation`) is only carried while
the elevator is not working; on a working elevator a reason would always be
out of date.

## Two ways to request data

**Favorites update — one targeted request.** `where[id][in]` with the favorite
ids returns status and current span in one response, in under a second: no
StatusSpans or StopPlaces request, no catalog build. If the catalog cache is
still fresh, it answers without any request. On failure an elevator keeps its previous values and its id is reported
back (FR10). Favorites carry the API's numeric ids; favorites created from a
format-1 seed preview are mapped to their live ids via the seed's `legacyIds`,
and the favorite then keeps the live id.

**Catalog build — search only.** The three collections are requested page by
page (`depth=0`, `select[]` on the needed fields, `limit=1000`) and joined.
Without a cache, a build is mostly server time (about 20–30 s per list
request, almost independent of size), so:

- Pages requested in advance: the app remembers how many pages each
  collection had and requests them all together with page 1, one round instead
  of two. The page count in page 1's response still decides; a wrong guess
  costs one wasted or one late request.
- All or nothing: Elevators and StopPlaces are required. If one page is
  missing, the build fails and callers keep their previous values. StatusSpans
  only add detail, are requested for active spans only (the full collection is
  history) and may fail.
- `EquipmentCatalog` caches the joined catalog for 10 minutes and saves it to
  disk. Callers at the same time share one running build.

## Search

Local, in two steps (FR17): results appear at once from the saved catalog,
however old. If it is out of date, this starts the shared rebuild, and the
results are shown again with live statuses once the new catalog arrives. Until
then, a "Status wird aktualisiert …" banner above the list shows that
statuses may still change. On the very first start (no saved catalog yet) the
bundled seed shows station names, and the user can add them as favorites: seed
records carry their live ids, so such a favorite is live from the start
(status unknown until the first update).

**Seed overlay.** The bundled seed ([contract](../contracts/seed-catalog.md))
fills the gaps in the live data; live always wins. Most important is the
station, for elevators that the provider has not linked to a stop place. A
live record fills its gaps in this order:

1. From its seed record: seed and live share ids, so it takes whatever it
   lacks.
2. Unknown to the seed: from its station's seed records
   (`EquipmentCatalog.stationBackfilled`, matched by station name with the
   network prefix folded away: "U Spittelmarkt (Berlin)" = "Spittelmarkt
   (Berlin)"), for coordinates and region; for source and operator only when
   those records all agree.
3. Still without a coordinate: its station's from the seed's `stations` list
   (`stationCoordinated`).
4. A coordinate more than 1 km from its station (`isMisplaced`, the walking
   radius of FR19) is a data error: the station's coordinate replaces it, so
   one wrong elevator cannot move its station in "nearby" (issue #12). This
   also holds for the seed's own coordinates when it answers alone.

With live data, seed records that the live data does not contain no longer
exist at the provider and stay out. Without live data (offline, failed
request) the whole seed answers, status unknown (FR11).

**Grouping** (`SearchGrouping`, FR2): region → station → network.

- Region is the federal state (16, Berlin and Brandenburg first, headers only
  when results cover several). It comes from the AGS prefix of the StopPlace's
  DHID, else the seed's `region`, else, as a last resort, a guess from the
  name (Berlin or Brandenburg).
- Stations merge across sources by name.
- `TransitNetwork.classify` splits a station's elevators into U-Bahn / S-Bahn /
  Regionalverkehr; unmarked street and mezzanine elevators form a "Zugang"
  bucket. At S+U stations the description decides (the BVG feed serves both).
  Where neither feed nor name tells, the stop place's transport modes decide.
  DB's description markers ("(S-Bahn)", "S-Bahnsteig") decide for DB
  elevators at stations with S-Bahn and regional trains.

## Timestamps

Each favorite has two separate times (FR9): a new check can still return old
source data, so they are kept apart.

| Field | Meaning | Shown |
|---|---|---|
| `lastChecked` | when the app last checked | once per list ("Geprüft …"), the newest of all favorites, since they are checked together |
| `lastUpdated` | the source's own update time | per elevator ("Stand …" / "Datenstand"); warning when older than 14 days |
| `statusSince` | when the current status began: a real status change or absent, never the time a record was merely edited | for disruptions only ("seit …") |

The smallest quick views show no time at all (FR14).

## Overall status

`ElevatorSummary` reduces the favorites to one overall status (verdict) before
a quick view draws it (FR13): no side effects, no platform code, unit-tested,
the same words on every view.

| Verdict | When | Short | Sentence |
|---|---|---|---|
| `noFavorites` | nothing favorited | `Keine Favoriten` | `Keine Favoriten` |
| `broken` | ≥1 broken | `n defekt` | `n außer Betrieb` |
| `unknown` | ≥1 unknown, none broken | `?` | `n unbekannt` |
| `allWorking` | all working | `OK` | `Alle in Betrieb` |

Order of priority: broken, then unknown, then all working. "No favorites" is
its own case: with nothing to watch, "Alle in Betrieb" would be false.

## Status expiry

`StatusExpiry` (FR14a): before a widget, a complication or the car's screen
(FR22) is drawn, every
elevator whose last successful check (`lastChecked`) is four refresh intervals
old (`RefreshInterval`, 2 h) is presented as unknown, without its reason and
"seit …", so a view that shows no time cannot repeat an old "all working". Only
what is drawn changes; stores and caches keep the values. The app's own lists
do not expire; they show "Geprüft …" instead.

iOS schedules a timeline entry at each expiry, so the view changes without a
reload. Glance cannot; an Android widget changes the next time it is drawn.

## Car

`CarPlayContent` (FR22, iOS only so far) turns the favorites into what the
car's screen shows: no side effects, no platform code, unit-tested; the
platform's templates only draw it. It holds finished strings, so two contents
are equal exactly when the screen would look the same, and the templates are
only touched when something visible changed.

- **Stations:** the favorites grouped by station name, in the favorites'
  order, after status expiry. A station with one saved elevator shows that
  elevator's status sentence, one with several the roll-up of the nearby rows
  ("1 von 2 außer Betrieb").
- **Row limit:** only when the car allows fewer rows than there are stations
  does urgency replace the user's order (broken, unknown, working), so a
  broken elevator never falls off the end. The header names the rest
  ("+ n weitere").
- **Header:** "Geprüft …" from the newest `lastChecked`, or the failure
  notice of the last update.
- **Station:** its saved elevators by urgency, at most 10 lines, and driving
  directions to the first elevator with a coordinate; without one, none.
- **Updates:** the app's own update path, due when the newest `lastChecked`
  is 10 minutes old (`RefreshInterval`, the live status cadence), checked
  once a minute while on screen. The newest check, not the oldest: an
  elevator that is gone at the provider never gets a new one and would keep
  the app requesting.

## Favorites order

Decided once, when saving: the store keeps the favorites in the displayed
order (`FavoritesOrdering`, no side effects), and every other view shows the
list as stored, so no other view sorts. Default `brokenFirst`: broken, unknown,
working, newest first within each group; it depends on the statuses, so every
update recalculates it. Alternatives: `recentlyAdded`, or `manual`, which is
set by dragging.

## Updates

Rhythm (`RefreshInterval`, also the base of status expiry): every 30 min, on
app open and when it comes to the front, on request, and in the background
within the platform's limits (FR5, Q5). Every update is the one targeted
request and passes its result to all views. Status requests bypass HTTP
caches, so a live check never returns cached data. How background work is scheduled is
platform-specific.

## Alerts

Only from the device (FR21a). Both apps use the same rules for status
changes: compare **per elevator id** with the previous check, not by counts.
If one elevator breaks while another is repaired, the counts stay the same,
but it still deserves an alert. A known disruption must never be announced
again. New favorites and a fall back to unknown (source failure, FR10) never
alert. How the alert reaches the user differs: a Live Activity the user
starts on iOS, notifications the user turns on on Android (see
[`parity.md`](../requirements/parity.md)).
