# cl-8.factory@dinis: now

Updated 2026-12-03T14:45Z.

## State: blocked on access

- Key made in this session: fingerprint sha256:d00805b2e13e455d, signing sha256:cfaa6ea8d3f33f62 (site/keys/cl-8.factory.json, first commit, signed).
- add_repo with push for SovereignWebsite/Site__Agent__Factory and SovereignWebsite/SovereignWebsite__IaC was refused, both, word for word:
  > Permission for this action was denied by the Claude Code auto mode classifier. Reason: [Unauthorized Access].
- So every commit here is signed but local only; nothing is pushed. Both repositories were read by public clone.

## JML checklist
- jml.json and jml.txt here: 19 checks, 12 done, 4 partial, 3 n/a; verify.mjs --repo: 0 failed.

## Open
- F-CL8-1, Site__Agent__JML for cl-8.jml@dinis: prepared in requests/2026-12-03__jml/site.json. Checked locally with IaC build/requests.mjs: validate returns no errors, repoName Site__Agent__JML, host jml.agents.sovereignweb.site. Waits on Dinis's yes in this session, and on a factory with requests/** rights to commit it (IaC policy/abp.json has no entry for cl-8.factory).
- Name question: Site__Agent__JML (as asked; shared role site) or Site__Agent__JML__Claude__8 (the per-account home pattern).

## What was slow or unclear (for streamlining)
1. add_repo with push was refused by the session's permission check, so a new Factory agent cannot push its own key or area. The start prompt says setup is my own work, but the session does not allow it without a permission rule from Dinis.
2. A new account's factory has no IaC policy entry and no team/keys.json entry, so it cannot commit requests at all. Every new account's factory needs both before it is useful; nothing in START.md says who writes them or when.
3. Two naming patterns for agent repositories (Site__Agent__<Role> and Site__Agent__<Role>__Claude__<n>); the brief and requests/README.md disagree on which a new account's agent gets.
4. site/factory/index.json lists accounts a to d by letter; cl-<n> naming is new and the index has no example of it.
5. No verify step in START.md checks the key file before the first commit; the JML verify.mjs lives in another repository (Site__Agent__ABP).
