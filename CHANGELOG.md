# Changelog

Version = tag.

## Unreleased

Working version, only lightly tested, may change. Version 0.1.0 is prepared in `metainfo.xml` and not released.

- Added (written with AI help, Claude Sonnet 5.5): the sheet `commands.toml` with three kinds as data: `repositories` (Repository: name, kind, holds, endpoint, reachedBy, platform, trust, coverage, priority), `repository-kinds` (RepositoryKind, the registry of the sorts of repository) and `platforms` (Platform: name, family, ours, endpoint). No field of any kind holds a secret.
- Added: every kind carries `ai_access = "no"`; create, update and delete are human only (delete asks first); rights are owner-only for now. No natives are declared.
- Added: English and German texts for every label.
- Not there yet (honest limits): `hosting` as a derived value, the kind keys `gives` and `exportable`, the rules "holds inside gives" and "no userinfo in an endpoint", the public audience for the export, the shipped layer; see `CHECKLIST.md`.
