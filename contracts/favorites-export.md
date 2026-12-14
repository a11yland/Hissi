# Contract: favorites export

The favorites as a file the user holds (FR4b): a backup, and the way to a
successor app that shares no platform storage with this one. Export-only —
Hissi imports no file (FR4). Implemented on iOS (`Shared/FavoritesExport.swift`);
open on Android (see [`parity.md`](../requirements/parity.md)), which must write
the same format.

| | |
|---|---|
| File name | `Hissi-Favoriten-<YYYY-MM-DD>.json` (dated, so repeated exports do not overwrite each other) |
| Encoding | JSON, pretty-printed, sorted keys, slashes unescaped, dates ISO 8601 |
| Identifier | `format: "com.a11yland.liftboy.favorites"` (an earlier project name; readers match it exactly, so it stays) |
| Version | `version: 1` |

## Structure

```json
{
  "exportedAt": "2026-09-27T08:15:00Z",
  "favorites": [ … ],
  "format": "com.a11yland.liftboy.favorites",
  "order": "brokenFirst",
  "version": 1
}
```

- `order`: `brokenFirst` (default), `recentlyAdded` or `manual`; readers fall
  back to the default on an unknown value.
- `favorites`: in displayed order.

`favorites[]`:

| Field | Type | Meaning |
|---|---|---|
| `id` | string | favorite id, required |
| `stationId` | string | required |
| `elevatorId` | string | transit.accessibility.cloud id, required |
| `elevatorIndex` | int | position within the station; readers default to 0 when absent |
| `stationName`, `elevatorDescription` | string | required |
| `sourceName`, `organizationName` | string | readers default to empty |
| `latitude`, `longitude` | number? | |
| `fastaEquipmentNumber` | int? | DB FaSta equipment number, where known |
| `addedAt` | date? | when the user favorited it |

Statuses are left out: `isWorking`, `lastChecked`, `lastUpdated`,
`statusSince` and `stateExplanation` are never written. An export is identity,
not a status snapshot.

## Reader rules

- Accept only files whose `format` matches and whose `version` is not newer
  than the reader's own.
- Fields are only ever added, never repurposed; ignore unknown fields.
