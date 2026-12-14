# Hissi

Cross-platform source of truth for Hissi: business requirements, architectural
goals and platform-independent tech docs. Platform repos document only what is
specific to them and reference this repo by requirement ID.

| Doc | What it covers |
|---|---|
| [requirements/business-requirements.md](requirements/business-requirements.md) | users, use cases, platform-neutral FR/D/Q requirements, platform-specific requirements, out of scope |
| [requirements/parity.md](requirements/parity.md) | per requirement: status and shape on iOS and Android, deliberate divergences |
| [architecture/architecture.md](architecture/architecture.md) | architectural goals, shared core, fetch paths, search, timestamps, verdict, status expiry, refresh, alert rules |
| [contracts/transit-api.md](contracts/transit-api.md) | how the apps call transit.accessibility.cloud: requests, fields, status vocabulary, fixtures |
| [contracts/seed-catalog.md](contracts/seed-catalog.md) | format and rules of the bundled catalog, shared by both apps |
| [contracts/favorites-export.md](contracts/favorites-export.md) | the favorites export file format |
| [policies/accessibility.md](policies/accessibility.md) | accessibility target, shared rules, reporting, ownership |
| [policies/releases.md](policies/releases.md) | versioning across both apps, release planning in the Hissi Releases project |

Not here: the privacy policy (Hissi-Web `src/content/legal/`, published at
[hissi.app/datenschutz](https://hissi.app/datenschutz/)) and everything
platform-specific (each repo's `docs/`, `ACCESSIBILITY.md`, `CLAUDE.md`).

| Repo | Role |
|---|---|
| [Hissi-iOS](https://github.com/a11yland/Hissi-iOS) | iOS, iPadOS, Mac Catalyst, watchOS app |
| [Hissi-Android](https://github.com/a11yland/Hissi-Android) | Android app |
| [Hissi-Web](https://github.com/a11yland/Hissi-Web) | landing page; publishes the privacy policy |

Issues of both apps are tracked in
[this repo's issue tracker](https://github.com/a11yland/Hissi/issues): label
`iOS` or `Android` when only one app is affected, `a11y` for accessibility.
Website issues stay in Hissi-Web.

Requirement IDs (`UC…`, `FR…`, `D…`, `Q…`) are stable: never renumber or reuse
them, code comments and platform docs refer to them.
