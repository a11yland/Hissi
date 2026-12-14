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

- Releases are planned in the
  [Hissi Releases](https://github.com/orgs/a11yland/projects/1) project, which
  spans all four repos. Its `Release` field assigns an issue or pull request to
  a release; the options are titled `X.Y.0 – <theme>`. There are no milestones
  in the repos.
- One option per major or minor release, for both apps and the website changes
  that go with it (news entry, legal texts). Patch releases get no option.
- An item without a `Release` is not planned.
- Whatever belongs to a release has an issue here. A pull request in an app
  repo gets the same `Release` and references its issue:
  `Closes a11yland/Hissi#N` when it resolves the issue, `Part of …` when the
  issue covers more (the other app, further steps).
- New issues of this repo join the project on their own; pull requests of the
  app repos and website issues are added by hand.
- A major or minor release is done once both apps carry its tag.
