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

- One [milestone](https://github.com/a11yland/Hissi/milestones) `X.Y.0` per
  major or minor release, in this repo, for both apps. Patch releases have none.
- An issue without a milestone is not planned.
- Whatever belongs to a release has an issue here. Milestones do not span
  repos, so a pull request in an app repo joins the release through its issue:
  `Closes a11yland/Hissi#N` when it resolves the issue, `Part of …` when the
  issue covers more (the other app, further steps).
- A milestone is closed once both apps carry the tag.
