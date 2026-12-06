# Release policy

How the iOS and the Android app are versioned and planned. Store submission and
build steps stay in each app repo.

## Versions

- Versions are `MAJOR.MINOR.PATCH`, tagged `vX.Y.Z` in each app repo.
- `MAJOR.MINOR` is the same in both apps: a major or minor release ships in
  both under the same number, with the same scope.
- `PATCH` belongs to one app. Patch releases need no counterpart, so the patch
  numbers of the two apps may differ.

## Planning

- One [milestone](https://github.com/a11yland/Hissi/milestones) per major or
  minor release, in this repo, for both apps, titled `X.Y.0 – <theme>`. Patch
  releases have none.
- Hissi-Web carries milestones of the same title for the website changes that
  go with a release (news entry, legal texts), and both app repos carry them
  for their pull requests.
- The [Hissi Releases](https://github.com/orgs/a11yland/projects/1) project
  shows all four repos in one list, grouped by milestone; identical titles are
  what merges them. Milestones stay the source, the project is the view.
- An issue without a milestone is not planned.
- Whatever belongs to a release has an issue here. A pull request in an app
  repo carries the release's milestone and references its issue:
  `Closes a11yland/Hissi#N` when it resolves the issue, `Part of …` when the
  issue covers more (the other app, further steps).
- A milestone is closed once both apps carry the tag.
