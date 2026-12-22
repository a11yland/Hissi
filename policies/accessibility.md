# Accessibility policy

What holds for every Hissi product — iOS app, Android app, website. Hissi is
built for people who depend on elevators, so accessibility is the core of the
product, not an add-on.

Each repo's `ACCESSIBILITY.md` stays self-contained for what is specific to it:
what the code does today, supported environments, known barriers, platform
contributor rules and how to report. This file is normative for the shared
parts; on a conflict, fix the repo file.

## Target

- **WCAG 2.2 Level AA** is the required minimum for every change.
- **Level AAA is an extra goal**: met wherever possible (e.g. 7:1 text contrast,
  1.4.6; 44 by 44 targets, 2.5.5; no timing, 2.2.3; focus not obscured at all,
  2.4.12). Missing AAA alone does not block a release.
- No product has been formally audited. Each repo's Known barriers section
  lists where it falls short.
- An AA barrier in a core feature (favorites, search, status, detail, widgets,
  alerts) is a bug and comes before new features.

## Shared rules

| Rule | Detail | Req. |
|---|---|---|
| Status is never color alone | Every status has its own shape plus a word, the same everywhere, in the apps and on the website: filled circle with check (working), cross (broken), filled square with question mark (unknown) | Q2, FR7 |
| Unknown is never shown as working | This includes the overall status: never a false "all working" | D3 |
| Screen reader first | One element per row, card or widget unit, with a sentence that makes sense on its own, status spoken as words; network badges spelled out ("U-Bahn", not "U") | Q2 |
| Contrast is measured, not judged by eye | Text in the accent color 7:1, status text at least 4.5:1, status symbols at least 3:1 on every background; a unit test in each app checks this | Q6 |
| Target size | At least 24 pt / dp / CSS px (AA floor); the goal for every control is 44 (2.5.5, AAA). A control below 44 is a known barrier | Q6 |
| No gesture-only action | Drag, swipe, long press and pull each have a single-tap or accessibility-action alternative | — |
| Status changes are announced | Errors, a running update and results that appear without moving the focus are announced to the screen reader; regular updates speak only on a real change | — |
| Text scales | System text styles, no fixed heights on text that can grow; checked at the largest setting | — |
| Motion is optional | Animation that is not needed follows the reduced-motion setting | — |
| Permissions in context | Location and notification prompts only after a tap on the matching control | FR19 |
| Languages | German (source) and English | Q1 |

Shared vocabulary (palette, status shapes and words, spoken labels) is kept in
step across the three repos.

## Reporting and tracking

- App issues, accessibility or not, live in one tracker:
  [a11yland/Hissi issues](https://github.com/a11yland/Hissi/issues). An issue that affects only one app carries
  the `iOS` or `Android` label; without either it concerns both. The app
  repos' own trackers are not used.
- Website issues live in [a11yland/Hissi-Web issues](https://github.com/a11yland/Hissi-Web/issues).
- Every accessibility issue carries the `a11y` label. The issue forms
  [Barriere melden](https://github.com/a11yland/Hissi/issues/new?template=barriere-melden.yml)
  and [Report a barrier](https://github.com/a11yland/Hissi/issues/new?template=report-a-barrier.yml)
  set it for any reporter (a `labels=` link parameter works only for people
  with triage rights). Both apps link to the form in their language from
  "Über Hissi" and prefill app, device and system. Maintainers add the
  platform label.
- Without a GitHub account: the e-mail address on
  [hissi.app/support](https://hissi.app/support/) (English:
  [hissi.app/en/support](https://hissi.app/en/support/)); a maintainer files
  the issue.

## Ownership

The a11yland maintainers (Kobe) own accessibility for all Hissi products: they
triage `a11y` issues, decide AAA judgment calls and release blockers.
Contributors are responsible for the accessibility of their own changes.

## Maintenance

- Each repo reviews its `ACCESSIBILITY.md` with every UI change and before a
  release, and keeps Known barriers in step with the open `a11y` issues.
- Store declarations (App Store Accessibility Nutrition Labels, Play listing)
  are re-checked after a release that touches UI; a claim that no longer holds
  is removed.
- Revisit the target when WCAG or platform accessibility guidance changes.
