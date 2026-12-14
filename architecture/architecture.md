# Architecture

Platform-independent architecture of the Hissi apps: goals, the shared core and
its rules. The *why* is in
[`business-requirements.md`](../requirements/business-requirements.md); wire
formats are in [`contracts/`](../contracts). Platform specifics (targets,
widgets, background work, distribution) stay in
[Hissi-iOS `docs/architecture.md`](https://github.com/a11yland/Hissi-iOS/blob/main/docs/architecture.md)
and [Hissi-Android `docs/`](https://github.com/a11yland/Hissi-Android/tree/main/docs).

## Goals

| Goal | Consequence | Req. |
|---|---|---|
| No backend | No server, push service or account of ours. Every client talks to the data source directly; alerts are local | Q3, FR21a |
| One data source | transit.accessibility.cloud only, for live data and the bundled seed. Gaps are reported upstream, not patched client-side | D1, D2 |
| Unknown beats wrong | Every reduction (join, merge, verdict) keeps "unknown" distinct and never produces a false "working" or a false all-clear | D3, FR7 |
| Native per platform, one behavior | Each app is native (Swift/SwiftUI, Kotlin/Compose). The pure logic lives in a platform-free core — iOS `Shared/`, Android `:core`, hand-ported with the same type names — and both run their tests against the same JSON fixtures, so drift fails CI. Kotlin Multiplatform was rejected (see Hissi-Android [`docs/android-plan.md`](https://github.com/a11yland/Hissi-Android/blob/main/docs/android-plan.md)) | — |
| One refresh path | App, widgets, watch, alerts and shortcuts refresh through the same code and fan the result out to every surface, so no surface shows older data than another | FR5, FR6 |
| Polite API citizen | Bounded request volume: shared cadence, one targeted request per favorites refresh, cached and persisted catalog, trimmed responses | Q4 |
| The phone app owns the favorites | Created and managed only there; every other surface is a read-only mirror | FR4 |

## Shared core

Same names on both platforms unless noted.

| Type | Role |
|---|---|
| `AccessibilityCloudClient` | requests, lenient parsing, `join` of the three collections into `Equipment` (Android splits network and pagination into `TransitApi`) |
| `EquipmentCatalog`, `CatalogCache` | joined catalog: cache, persistence, seed overlay, name filter |
| `SeedCatalog` | the bundled catalog ([contract](../contracts/seed-catalog.md)) |
| `StatusMerge` | applies fresh records to stored favorites, id migration |
| `MonitoredElevator` | a favorite with its last known status and both timestamps |
| `ElevatorRefresher` (iOS) / `FavoritesRefresher` (Android) | the single favorites refresh |
| `SearchGrouping`, `TransitRegion`, `TransitNetwork` | region → station → network grouping |
| `NearbyStations` | on-device distance sort over the catalog |
| `ElevatorSummary` | the aggregate verdict |
| `StatusExpiry` | presents a status without a recent successful check as unknown |
| `FavoritesOrdering` | displayed order of the favorites |
| `LiveStatus` (iOS) / `DisruptionAlert` (Android) | alert transition rules |
| `RefreshInterval` | cadences |
| `Palette`, `WCAGContrast` / `WcagContrast` | colors and their contrast tests |

## Data source

[transit.accessibility.cloud](https://transit.accessibility.cloud) is a Payload
CMS with three flat collections — Elevators, StatusSpans, StopPlaces — joined
locally by id ([contract](../contracts/transit-api.md)). The platform ingests
the operator feeds itself (incl. DB FaSta, about every 2 min).

The join is pure: the elevator's own `operational_status` decides the status,
the current StatusSpan adds disruption text and the status-change date; unknown
stays unknown. The disruption text (`stateExplanation`) is only carried while
the elevator is not working — a reason on a working elevator would be stale by
definition.

## Two fetch paths

**Favorites refresh — one targeted request.** `where[id][in]` over the favorite
ids resolves status and current span inline: sub-second, no StatusSpans or
StopPlaces fetch, no catalog build. A still-fresh catalog cache answers for
free. On failure an elevator keeps its previous values and its id is reported
back (FR10). Favorites carry the API's numeric ids; favorites created from a
format-1 seed preview bridge to their live ids via the seed's `legacyIds`, and
the favorite then adopts the live id.

**Catalog build — search only.** The three collections are fetched paginated
(`depth=0`, `select[]` on the needed fields, `limit=1000`) and joined. A cold
build is pure server time (about 20–30 s fixed cost per list request), so:

- Speculative pagination: the remembered page count per collection sends all
  expected pages alongside page 1, one round instead of two. Page 1's envelope
  stays the source of truth; a stale guess costs a wasted or late request.
- All-or-nothing: Elevators and StopPlaces are required, a lost page fails the
  build and callers keep previous values. StatusSpans only enrich, are fetched
  active-only (the full collection is history) and may fail.
- `EquipmentCatalog` caches the joined catalog (10 min TTL, concurrent callers
  share one in-flight build) and persists it to disk.

## Search

Local and two-phase (FR17): results render instantly from the catalog snapshot
of any age — which kicks off the shared rebuild when stale — then re-render
with live statuses once the fresh catalog lands. While that refresh is pending
a "Status wird aktualisiert …" banner tops the list so possibly stale statuses
never look final. On the very first launch (no snapshot yet) the bundled seed
previews station names, fully favoritable: seed records carry their live ids,
so such a favorite is live from the start (status unknown until the first
refresh).

**Seed overlay.** The live fetch is overlaid with the bundled seed
([contract](../contracts/seed-catalog.md)); live always wins. A live record
fills its gaps — above all the station, for elevators that upstream has not
linked to a stop place — in this order:

1. From its seed record: seed and live share ids, so it takes whatever it
   lacks.
2. Unknown to the seed: from its station's seed records
   (`EquipmentCatalog.stationBackfilled`, matched by station name with the
   network prefix folded away: "U Spittelmarkt (Berlin)" = "Spittelmarkt
   (Berlin)"), for coordinates and region; for source and operator only when
   those records all agree.
3. Still without a coordinate: its station's from the seed's `stations` list
   (`stationCoordinated`).

With live data, seed records that live does not answer for are gone upstream
and stay out. Without live data (offline, failed fetch) the whole seed
answers, status unknown (FR11).

**Grouping** (`SearchGrouping`, FR2): region → station → network.

- Region is the federal state (16, Berlin and Brandenburg first, headers only
  when results span several): from the AGS prefix of the StopPlace's DHID, the
  seed's `region`, or a Berlin/Brandenburg name heuristic as last resort.
- Stations merge across sources by name.
- `TransitNetwork.classify` splits a station's elevators into U-Bahn / S-Bahn /
  Regionalverkehr; unmarked street and mezzanine elevators form a "Zugang"
  bucket. The description decides at S+U stations (the BVG feed carries both),
  the stop place's transport modes settle what neither feed nor name carries,
  and DB's description markers ("(S-Bahn)", "S-Bahnsteig") settle DB elevators
  at stations with S-Bahn and regional trains.

## Timestamps

Each favorite carries two distinct times (FR9); a fresh poll can still return
stale source data, so they are kept apart.

| Field | Meaning | Shown |
|---|---|---|
| `lastChecked` | when the app last polled | once per list ("Geprüft …"), as the newest of all favorites — they are polled together |
| `lastUpdated` | the source's own update time | per elevator ("Stand …" / "Datenstand"); warning when older than 14 days |
| `statusSince` | when the current status began: a real transition or absent, never a record-touch time | for disruptions only ("seit …") |

The smallest glanceable surfaces show no time at all (FR14).

## Aggregate verdict

`ElevatorSummary` reduces the favorites to one verdict before a glanceable
surface renders (FR13): pure, platform-free, unit-tested, one vocabulary on
every surface.

| Verdict | When | Short | Sentence |
|---|---|---|---|
| `noFavorites` | nothing favorited | `Keine Favoriten` | `Keine Favoriten` |
| `broken` | ≥1 broken | `n defekt` | `n außer Betrieb` |
| `unknown` | ≥1 unknown, none broken | `?` | `n unbekannt` |
| `allWorking` | all working | `OK` | `Alle in Betrieb` |

Precedence is broken → unknown → all-clear. "No favorites" is its own case:
with nothing to monitor, "Alle in Betrieb" would be a false all-clear.

## Status expiry

`StatusExpiry` (FR14a): before a widget or complication renders, every
elevator whose last successful check (`lastChecked`) is four refresh intervals
old (`RefreshInterval`, 2 h) is presented as unknown, without its reason and
"seit …", so a surface that shows no time cannot repeat an old all-clear. Only
what is drawn changes; stores and caches keep the values. The app's own lists
do not expire; they show "Geprüft …" instead.

iOS schedules a timeline entry at each expiry, so the surface flips without a
reload. Glance cannot; an Android widget flips on its next render.

## Favorites order

Decided once, on write: the store keeps the favorites in the displayed order
(`FavoritesOrdering`, pure) and every mirror renders the array as it stands, so
no other surface sorts. Default `brokenFirst` (broken, unknown, working; newest
first within each group — it depends on the statuses, so a refresh re-derives
it), alternatively `recentlyAdded` or `manual` (set implicitly by dragging).

## Refreshing

Cadence (`RefreshInterval`, also the base of status expiry): every 30 min, on
app open and foreground, on demand, and in the background within the
platform's budget (FR5, Q5). Every refresh is the one targeted request and
ends in the same fan-out to all surfaces. Status requests bypass HTTP caches,
so a live poll never returns cached data. How background work is scheduled is
platform-specific.

## Alerts

Local only (FR21a). The transition rules are shared: compare **per elevator
id** against the previous evaluation, not by counts — one elevator breaking
while another is repaired leaves the counts identical and still deserves an
alert, while a standing disruption must never re-announce itself. Newly
favorited elevators and a fall back to unknown (source failure, FR10) never
alert. What carries the alert differs: a user-started Live Activity on iOS,
standing opt-in notifications on Android (see
[`parity.md`](../requirements/parity.md)).
