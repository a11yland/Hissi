# Contract: transit.accessibility.cloud

How the apps use the API. Upstream documentation:
<https://transit.accessibility.cloud/docs>. Derived from
`AccessibilityCloudClient` in Hissi-iOS `Shared/` (2026-11-29); Android `:core`
mirrors it. Change both clients and this file together.

## Requests

| | |
|---|---|
| Base | `https://transit.accessibility.cloud/api/<collection>` |
| Collections | `elevators`, `status-spans`, `stop-places` |
| Auth | `Authorization: Bearer trtok_…` (per-app token, not in the repos) |
| User-Agent | `Hissi/<version> (iOS)` / `Hissi/<version> (Android)` |
| Success | HTTP 200 only; anything else is a failed request |
| Caching | never served from an HTTP cache |

Query parameters on every request:

| Parameter | Value | Why |
|---|---|---|
| `depth` | `0` (lists), `1` (targeted) | lists stay flat, relations are numeric ids |
| `draft`, `trash` | `false` | published records only |
| `locale` | `de` or `en` (the app's language) | not `all`, which doubles every localized field |
| `fallback-locale` | `de` | missing translations fall back per field, server-side |
| `limit` | `1000` | server time is mostly fixed cost per request; fewer, bigger pages win |
| `page` | 1…n | the Payload envelope's `totalPages` is the source of truth |
| `select[a][b]` | `true` per field | untrimmed, an elevators page exceeds 30 s and about 1.1 MB |

## Catalog build (search only)

Three paginated list requests, `depth=0`.

| Collection | Selected fields | Filter |
|---|---|---|
| `elevators` | `function.short_visual`, `location.site`, `location.centroid`, `location.stopPlaceCentroid`, `operational_status.operational_status`, `operational_status.current_status_span`, `linked_data.operator_inventory_id`, `elevator_type`, `stop_place_name`, `internal_description`, `updatedAt` | — |
| `status-spans` | `elevator`, `operational_status`, `start_date`, `end_date`, `description` | active only: `where[or][0][end_date][exists]=false`, `where[or][1][end_date][greater_than]=<now, ISO 8601>` |
| `stop-places` | `normalized_name`, `main_identifier`, `modes.servicedTransportModes` | — |

- Elevators and StopPlaces are required; an empty or unparsable first page
  counts as failure (indistinguishable from a schema mismatch). An empty first
  page of active spans is legitimate.
- A selected `limit=1000` page takes about 23 s and 330 KB (measured
  2026-08-04); catalog requests get a 45 s timeout.

## Targeted fetch (favorites refresh)

One request to `elevators`, `depth=1`, page 1:

- `where[id][in]=<id>,<id>,…`
- the elevators selection above without `location.site`, plus
  `operational_status.status_spans` (the elevator's newest spans inline —
  upstream serves `current_status_span` empty, verified 2026-11-27)
- `populate[status-spans][<field>]=true` for `elevator`, `operational_status`,
  `start_date`, `end_date`, `description`, `updatedAt`
- 20 s timeout; under 1 s measured
- ids the response does not answer for are absent, not an error

## Status vocabulary

Compared lower-cased with `_` read as `-`. Elevators use `in_service`,
`out_of_service`, `partially_operational`, `unknown`; spans use `operational`,
`out_of_service`, `unknown`.

| Reads as | Words |
|---|---|
| working | `in-service`, `operational`, `working`, `ok`, `active`, `in-operation`, `functional` |
| broken | `out-of-service`, `partially-operational`, `broken`, `out-of-order`, `outoforder`, `defect`, `defective`, `disruption`, `closed`, `inaccessible`, `not-working`, `notworking`, `maintenance`, `under-maintenance` |
| unknown | everything else |

A partially operational elevator is not reliably usable, hence broken. An
unrecognized word is unknown, never broken and never working (D3).

## Parsing rules

- Lenient on purpose, as a hedge against schema drift: ids as number or string,
  localized fields as plain string or locale map.
- The live status is the elevator's own `operational_status.operational_status`;
  spans only add the disruption text (`description`) and the transition time.
  A span covering "now" may still settle an elevator whose own status is
  unknown.
- The API serves no station geometry and no source or operator names; they come
  from the [seed catalog](seed-catalog.md).

## Test fixtures

`elevators.json`, `elevators_targeted.json`, `elevators_targeted_spans.json`,
`status_spans.json`, `stop_places.json` — owned by Hissi-iOS
(`HissiTests/Tests/Fixtures/`), copied to Hissi-Android
(`core/src/test/fixtures/`). Never edit the Android copy alone; its release
workflow refuses to publish while the copies differ.
