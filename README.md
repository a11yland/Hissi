# Hissi

The shared source of truth for all Hissi apps: what the apps must do, how they
are built, and the rules they share. The app repos describe only what is
specific to them and refer to this repo by requirement ID.

| Doc | What it covers |
|---|---|
| [requirements/business-requirements.md](requirements/business-requirements.md) | users, use cases, requirements for all platforms and per platform, out of scope |
| [requirements/parity.md](requirements/parity.md) | per requirement: what iOS and Android have built, deliberate differences |
| [architecture/architecture.md](architecture/architecture.md) | goals, shared code, data requests, search, timestamps, overall status, status expiry, updates, alert rules |
| [contracts/transit-api.md](contracts/transit-api.md) | how the apps call transit.accessibility.cloud: requests, fields, status vocabulary, fixtures |
| [contracts/seed-catalog.md](contracts/seed-catalog.md) | format and rules of the station list shipped with both apps |
| [policies/accessibility.md](policies/accessibility.md) | accessibility goal, shared rules, reporting, responsibility |
| [policies/releases.md](policies/releases.md) | version numbers of both apps, release planning in the Hissi Releases project |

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

Requirement IDs (`UC…`, `FR…`, `D…`, `Q…`) never change: don't renumber or
reuse them, because code comments and app docs refer to them.
