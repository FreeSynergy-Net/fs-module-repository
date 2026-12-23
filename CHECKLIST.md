# fs-module-repository checklist

What is left to complete this repo (English; public, no internal notes).

- [ ] first landing: the branch `unreviewed/first-landing` is reviewed and landed
- [ ] Host: the kind keys `gives` and `exportable` (tool: fs-blueprint reads and writes them into commands.json; host: reads them at start) and the rule leaves "holds inside gives" (refused at write, checked again at read) and "platform `ours` matches the shown hosting"; then each kind declares its own `gives` and `exportable` (default no; the kind "installed packages of this system" and every kind with personal data say no).
- [ ] `hosting` is a derived, shown value (one truth): a platform with `ours = yes`, or no platform, shows `selfhosted`; a platform with `ours = no` shows `external`; `external` without a platform is refused. It is not a stored field. Needs a host rule leaf or a derived-value word.
- [ ] Endpoint without userinfo: an `endpoint` (repository and platform) with `user@` or a token in the URL is refused at sheet read (rule leaf, same refusal as a secret field). Today the field is the basic type `link` and nothing refuses userinfo.
- [ ] Public audience: "public" is the record's audience (the `sees` rule), set only by the owner in person, with an activity entry; the export reads each flag once at its start and logs what it exported. Needs a `sees` form for the public audience. Today every kind is owner only (no `sees` key).
- [ ] Shipped layer (floor F3): reference and shipped repositories (ours, the distribution's, Flathub) are seen by every person of the instance and changed or disabled only by an admin profile; a repository a person added is found only by its owner and the groups it is shared with.
- [ ] Kind "package repository" (extends Repository: `enabled`, `reference`, order as `priority`) replaces the catalog's `CatalogSource` (step RP8); the catalog module reads the list from this module in the same wave.
- [ ] `holds` becomes references to item kinds of the object layer (package, event, message, tile ...) when the host reads `gives`; today it is free text.
- [ ] `Platform.family` becomes a reference into the platform family registry (today a text).
- [ ] Start check "no secret field on any kind of this module" (floors F1 and F7): the tool has no secret basic word, so today the sheet cannot hold one; the check itself is a card of the tool owner.
- [ ] Kit rows through the host (word set, `ai_access = "no"` refusals for an AI seat, a run and a bot, owner-only reads): not run here, no host was available locally.
- [ ] German texts: proofread by a person (written with AI help).
