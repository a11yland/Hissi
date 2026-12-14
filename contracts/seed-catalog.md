# Contract: seed catalog

The copy of the elevator catalog shipped with the apps (D2, FR11). It makes
search work offline and on first start, and fills in what the live `depth=0`
request does not return: source and operator names, region, transport modes, coordinates,
and the station of elevators that the provider has not linked to a stop place.

| | |
|---|---|
| Owner | Hissi-iOS: `scripts/generate-seed-catalog.py`, weekly "Seed update" workflow |
| File | iOS `Shared/Resources/seed-catalog.json`, Android `app/src/main/assets/seed-catalog.json` (copy; the "Seed sync" workflow opens a PR, the release workflow refuses to publish while it differs) |
| Sources | transit.accessibility.cloud only; station placement from the gtfs.de regional/long-distance GTFS (DELFI e.V., CC BY 4.0), federal state from the BKG VG250 borders, stop-place coordinates from the VBB GTFS (CC BY) |
| Format | JSON, `version: 2` |

## Structure

```json
{
  "version": 2,
  "generatedAt": "2026-11-23T15:31:10Z",
  "elevators": [ … ],
  "stations": [ … ],
  "legacyIds": { "<format-1 id>": "<live id>" }
}
```

`elevators[]`:

| Field | Type | Meaning |
|---|---|---|
| `id` | string | live transit.accessibility.cloud id |
| `inventoryId` | string? | `linked_data.operator_inventory_id` (BVG "Fabriknummer", DB FaSta equipment number) |
| `stationId` | string | national station number (`900100015`) for stop places; `name:<station>` for stations the generator assigned |
| `stationName` | string | |
| `stationModes` | int[] | stop-place transport modes: 1 S-Bahn, 2 U-Bahn, 3 regional and long-distance; empty for assigned stations |
| `region` | string? | federal state, `TransitRegion` raw value (`berlin`, `nordrhein-westfalen`, …) |
| `description` | string | e.g. `→ Bahnsteig 2` |
| `latitude`, `longitude` | number? | |
| `sourceName`, `organizationName` | string | e.g. `DB FaSta` / `DB InfraGO` |

`stations[]` — a coordinate for every station the seed uses, for elevators
without their own position (centroid): `stationId`, `dhid` (optional,
`de:11000:900001201`), `name`, `region` (optional), `latitude`, `longitude`.

`legacyIds` — ids of the format-1 seed mapped onto live ids, for favorites
created from an old preview.

## Rules

- Every record is a live elevator under its live id, so a favorite created from
  the seed is a live favorite from the start.
- Only the Berlin/Brandenburg elevators are linked to a stop place by the provider
  (610 of 3238 on 2026-11-21). The DB elevators elsewhere carry a centroid and
  a description but no station; the generator assigns each to the nearest rail
  station within 300 m.
- Elevators it cannot place (no centroid, or more than 300 m from every
  station) are reported to the provider, not guessed.
- An unlinked DB elevator added by the provider after the last generation stays
  unsearchable until the next seed.
- Readers treat missing optional fields as empty. New fields may be added;
  existing fields never change their meaning.
