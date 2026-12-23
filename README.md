# fs-module-repository

The repository module of FreeSynergy: every data source is a repository, and a repository is one object kind on the shared object layer (git is one kind among many). The module holds three kinds: `Repository` (name, kind, what it holds, endpoint, the connection it is reached by, platform, trust, coverage, priority), `RepositoryKind` (the registry of the sorts of repository) and `Platform` (the place that runs repositories). A repository never holds a secret; credentials live only on the connection named in `reachedBy`.

Status: a sheet module (data mode), first working version, not released. It declares no natives. See `CHECKLIST.md` for what follows.

Design: the cut papers `CUT-repository` (base kind, floors F1 to F5, kinds, boundary to the connection) and `CUT-repository-kinds-hosting-2026-12-23` (platform, hosting, what a kind gives, the export; musts M1 to M7), both in the FreeSynergy ideas folder.

Written with AI help, Claude Sonnet 5.5. See the FreeSynergy organization for the rules.
