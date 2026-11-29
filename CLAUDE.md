# CLAUDE.md

Docs-only repo: the cross-platform source of truth for Hissi (see `README.md`
for the index). No build, no tests.

- Checked out as a sibling of the platform repos: `../Hissi-iOS`,
  `../Hissi-Android`, `../Hissi-Web`.
- Only platform-independent content belongs here. Platform-specific
  implementation, distribution and known barriers stay in the platform repo.
- Requirement IDs are stable: add new ones, never renumber or reuse.
- Requirements are worded platform-neutrally; the platform's shape and status
  go into `requirements/parity.md`. Update its row whenever a platform's
  behaviour changes.
- A requirement change here usually needs a follow-up in both app repos; name
  the affected IDs in the commit message.
- `contracts/` and `architecture/` describe what the code does: derive them
  from iOS `Shared/` and Android `:core`, and change them in step with both.
  Seed catalog and test fixtures are owned by Hissi-iOS and copied to
  Hissi-Android.
- The privacy policy is not here: Hissi-Web owns and publishes it.
- This repo's issue tracker is the one for both apps: label `iOS` or `Android`
  when only one app is affected, `a11y` for accessibility. Website issues stay
  in Hissi-Web.
- Plain Markdown, English, as compact as possible without omitting information.
