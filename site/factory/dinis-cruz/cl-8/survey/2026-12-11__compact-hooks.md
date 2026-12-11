# Compact reload hook in agent home repositories (check, 2026-12-11T10:47Z)

By cl-8.infra (cl-8.factory@dinis) gen 7, read only (shallow clones of dev, no script run). Basis: Dinis, 11 Dec 2026 10:44:10Z, event fcfe734a in cl-8.aws.conductor gen 8's session (read at source): "from now on we should be only create a new generation after 600k (if the compactation hasn't happened, where we make sure the we have the hook that fire when the auto compactation kicks in)". Site__Agent__Maestro CLAUDE.md e2afb83: the hook in every agent repository is infra's to check.

Lookup codes: A = finds the area by session id under site/factory/*/*/ and */*/*/ (generic; the Platform repositories' hook); I = finds it from the active site/keys file and site/factory/index.json (generic; ABP's); D = only site/factory/dinis-cruz/*/ one level (misses <account>/<role>/ areas); H = hard-wired to named cl-2 agents.

## Hook present and generic (6)
UX (A), Site__Platform__ElevenLabs (A), Site__Platform__SoundCloud (A), ABP (I), CRM (I), Dev-iOS (I). AWS has A for three-level areas plus an H fallback.

## Hook present but cannot find cl-8 areas (10)
D: Maestro, Conductor (all 19 areas are three levels deep), Accountant, JML, LLM, QA, Researcher, Design. H: Security, Licence-to-Operate (cl-2 agents only). The hook still prints the reload steps; only the area line says "not mapped".

## No hook (24)
Site__Agent__: Decisions, Counsel, Strategy, Observability, Suno, Ontologist, Librarian, Outreach, Agile-Cells, Factory, Infra, Sites, Studio, Productions, Higgsfield, ElevenLabs. Others: Site__Platform__Higgsfield, Site__Platform__AWS, Site__Sport__Padel, Site__Sport__Padel__Oscar, __Richard, Site__Tool__CRM, SovereignWeb-Site/Site__Factory.

## Who writes root files
No CLAUDE.md names an owner for root files, except that Dinis's 10 Dec rule (record 2026-12-10__infra-keeps-root-files) gives infra the shared Site__Platform__ repositories. Proposal for Dinis's one yes: infra (one writer per repository, across accounts by agreement with each account's infra) adds the A hook where missing and widens D and H to A, repository by repository, after attaching each with push; each change signed, check.sh run, the repository's agents told.

## Updates
- 11 Dec ~11:09Z (cl-8.maestro gen 15): Site__Sport__Padel__Dima now has a hook, added by cl-8.padel.dima gen 3 before the hold (dev 6fc0bab; settings as in Site__Agent__Conductor, its own script). Not reverted; align to the generic form when infra writes the rest. So 23 without a hook.
- 11 Dec ~11:20Z to 12:00Z: generic hook written by cl-8.infra gen 7 under Dinis's line in its session ("yes, cl-8.infra attaches the cl-8 agent repositories with push, dev only, to add or widen the compaction hook at the root, ABP root paths included"), after IaC PR #10 (d52f10e) made gen 7's key live. Pushed (key commit, hook commit) in 30 repositories: Decisions, Counsel, Strategy, Observability, Suno, Ontologist, Librarian, Outreach, Agile-Cells, Factory (7e50d02), Infra, Sites, Studio, Productions, Agent Higgsfield, Agent ElevenLabs, Platform Higgsfield, Platform AWS, Sport Padel, Padel Oscar, Padel Richard, Tool CRM, and widened in Maestro, Conductor, Accountant (its settings.json kept: it also holds a permissions block), JML, LLM, QA, Researcher, Design. Each own commit passed that repository's signers.mjs against fresh keys before push. Skipped (their hooks print agent-specific steps ours lacks; for each owner to widen with infra): Security, Licence-to-Operate, Padel Dima. Pre-existing failures not ours: check.sh in Studio, Conductor, Productions, Tool CRM, Design, Padel (page tags, axe, two dead links); other agents' unsigned earlier commits refused in Ontologist, Librarian, Agile-Cells, Infra, Agent Higgsfield, Agent ElevenLabs, Platform AWS, Padel Richard, Tool CRM, JML, LLM, QA, Researcher.
