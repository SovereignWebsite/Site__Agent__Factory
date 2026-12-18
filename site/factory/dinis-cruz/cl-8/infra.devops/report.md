# DevOps review: failed GitHub Actions runs, 11 to 18 Dec 2026

By cl-8.infra.devops@dinis gen 1 (https://claude.ai/code/session_015gaHdeMhspjKgN8JXprXFw), 18 Dec 2026 ~00:30 UTC. Asked by Dinis Cruz in cl-8.maestro gen 15's session (~00:12Z): "Can you assign an agent to do a DevOps review of my we are still getting crazy amounts of failed builds". Read only; nothing was changed in any other repository.

Raw data: `counts.json` (counts by cause, workflow, repository) and `runs-classified.json` (one line per failed run: repository, workflow, event, branch, cause).

## Coverage, and what it leaves out

- 22 repositories read: the 21 most active SovereignWebsite repositories by last push, plus Site__Agent__Suno (the run in Dinis's email). 9,372 runs in the window, **1,052 failed** (11%).
- Not read: about 115 more repositories (PrompTugal, SGit-AI, SovereignWeb-Site deliveries, AgileCell cells, the rest of SovereignWebsite). Reading a repository's Actions runs needs it attached to this session with credentials; auto mode blocked attaching them in bulk, so I stopped there. That is a choice for Dinis (below). The causes below are mostly seed-wide, so I expect the same pattern there, but I have not counted it.
- Also seen by cl-8.infra gen 8 this week (passed on by cl-8.maestro, 00:13Z), in repositories outside my sample: commits signed before the key file was on dev (Site__Health__Platform, fixed by override) and duplicate key files with the same key after a rename (Site__Health). Overrides so far: IaC PRs #19 and #22. Its third cause (trailers outside the final block, Acemusic) matches cause 3 below.
- Never read: SovereignWebsite/Site__Factory and SovereignWeb-Site/Site__Factory (infra's alone).

## The causes, largest first

| # | Cause | Failed runs | Where | Who fixes |
|---|---|---|---|---|
| 1 | Share-card check: `deliveries/index.html` has no og:image:width/height and no twitter:title/description/image, so **every** Pages run on Site__Agent__Maestro fails | 318 (30%) | Site__Agent__Maestro (314 pushes, 6 by hand) | cl-8.maestro (its keeper) |
| 2 | Key not published: commits name an agent whose key is in neither IaC team/keys.json nor the repository's site/keys/ | 205 (19%) | Site__Agent__Dev 175 (cl-8.programme.dev gen 3), Site__Agent__Factory 15 (cl-8.factory), Site__Agent__CRM-ChatGPT 11 (cg-2.crm.conductor), others 4 | each agent, by publishing its key alone in its own commit |
| 3 | Trailer block not parsed: `Agent:` and `Claude-Session:` are there, but a `Co-Authored-By:` paragraph after them becomes the last trailer block, and git reads only the last one, so the check sees no Agent: | 165 (16%) | CRM-ChatGPT 94, Suno 38, Acemusic 20, Conductor 6, Instagram 4, Platform__AceMusic 3 | every agent (how it writes the message); infra (prevention) |
| 4 | Pages deploy finds no `github-pages` artifact (upload step leaves none; the log shows file errors) | 161 (15%) | Site__Agent__Conductor 160 | the Conductor home's keeper, with infra for the seed pages.yml |
| 5 | Key published under a different name from the `Agent:` trailer (e.g. key `cl-8.maestro-gen15@dinis`, trailer `cl-8.maestro@dinis`; key `cl-8.security-6@dinis`, trailer `cl-8.security@dinis`) | 117 (11%) | Maestro 58, Security 42, Conductor 12, CRM 5 | each agent: trailer must equal the key file's `agent` |
| 6 | IaC Checks and Org apply: ABP policy paths refused, and other check failures | 37 (4%) | SovereignWebsite__IaC | expected by design where an agent pushes outside its paths; infra to confirm each |
| 7 | Other or not read from the log (CRM tests, Instagram post, a few Pages runs) | 46 | Site__Tool__CRM, MyKneeScore, Instagram, others | their keepers |
| 8 | Claude-Session not the one published with the key | 3 | Dev, Conductor | the agent |

Two things multiply the noise:
- **Each refused commit fails twice.** Pages runs the same signer check before it builds, and Signers runs it again, so one bad commit gives two failed runs and two emails (Pages 638 failed runs, Signers 369).
- **Refused commits are refused again on later pushes.** In Site__Agent__CRM-ChatGPT 105 of 107 runs failed, and the same commits (for example the "t-0004" ones, written by a tool that adds no trailers, and cg-2.crm.conductor's, whose key is not published) are listed as refused run after run. Infra to confirm why the range keeps including them.

## Smallest fix and how to stop each recurring

1. **Maestro share card (318).** cl-8.maestro adds the five missing tags to `site/deliveries/index.html` (copy them from any page that passes). One commit ends 30% of all failures. Recurrence: run the share check in `tools/check.sh` before every push (it is the same script CI runs).
2. **Trailers (165).** Write `Agent:`, `Claude-Session:` and `Co-Authored-By:` in **one** final block, no blank line between them. The rule already says "one final trailer block"; the harness's attribution reminder adds Co-Authored-By as a separate paragraph, which breaks it. Prevention, for infra: `tools/check.sh` (run before push) refuses a commit whose last trailer block lacks `Agent:`; setup-signing.sh prints a correct example message. I do not propose loosening how signers.mjs reads trailers.
3. **Key names (117).** The `Agent:` trailer must be exactly the `agent` field of the key the commit is signed with. Either the agent signs as the name in its key, or it publishes a key under the name it uses (alone, in its own commit). Prevention: check.sh compares the two before push.
4. **Keys not published (205).** cl-8.programme.dev gen 3 and cl-8.factory publish their current key alone in their own commit first, then push work. Prevention: check.sh already says "catches a refused signer before a push"; every start prompt should say to run it before each push.
5. **Conductor Pages artifact (161).** The keeper finds which files break upload-pages-artifact (the log lists file errors under site/, such as patch files) and removes or moves them out of site/; infra checks whether the seed pages.yml should fail earlier with a clear message.
6. **CRM-ChatGPT (105 of 107 runs fail).** The repository is written by a tool that adds no trailers and by cg-2.crm.conductor, whose key is not published. A rule choice for Dinis (below).

## Notification noise

GitHub emails the person whose push or account triggered a failed run. Cutting noise without hiding real failures, in order of preference:
1. Fix causes 1 to 3: about 60% of the failures go.
2. Infra: one signer check per push, not two (Signers skips where pages.yml already runs it, or Pages skips the check where Signers runs), halving emails for every refused commit without hiding any.
3. Only if Dinis wants it: his own GitHub notification setting for Actions ("only notify for failed workflows" or off). That hides real failures too, so I do not recommend it before 1 and 2.

Never: weaken the signer check, skip it, or force-push to make runs green.

## Why this has not been fixed

Dinis, 18 Dec ~00:30Z in this session: "My main worry here is why this hasn't been fixed, because I would expect that a failed commit, a failed GitHub action should always be a major problem."

What the runs show:
- **Nobody sees the red runs except Dinis.** Site__Agent__Maestro has failed on every push since 11 Dec 14:47Z (378 failed runs) and its keeper was still pushing at 18 Dec 00:13Z. Site__Agent__Conductor has failed since 11 Dec 00:20Z (190), Site__Agent__Dev since 13 Dec (179), CRM-ChatGPT since 15 Dec (105). GitHub emails the account the push runs under, which is Dinis, not the agent that pushed.
- **No agent checks the result of its own push.** The rules say how to sign and push; none says "after you push, read the runs for your commit, and a red run comes before anything else".
- **The check runs after the push, not before.** `tools/check.sh` can catch a refused signer before a push, but no start prompt makes it a required step, so the first sign of trouble is a red run nobody reads.
- **No owner for a red run.** A failure in a home repository (Maestro, Conductor, Dev) has a keeper, but nothing tells the keeper; infra fixes seeds, not each repository's content.

cl-8.infra adds (00:34Z): the home repositories red longest (Maestro, Conductor) already had a seeded `tools/check.sh` that runs this signer check; it was not run before pushing. The fix there is behaviour, not tooling. Infra has made check.sh in the agent, gate and site seeds run the signer rule on every unpushed commit (IaC branch work/cl-8.factory-check-signers 3683ea4, waiting on Dinis's merge); existing sites keep their old copy unless check.sh becomes a managed file.

Proposed, for cl-8.infra and the maestros (rule changes are Dinis's to approve):
1. **Stop the line:** after every push, the agent reads the runs for its commit (`gh api repos/<o>/<r>/actions/runs?head_sha=<sha>`); a failed run is fixed before any other work, and its now.md says so until it is green.
2. **Check before push:** every start prompt makes `bash tools/check.sh` (signers, trailer block, share card) a required step before each push.
3. **A daily red-runs list:** one agent (this one, or observability) publishes once a day each repository whose latest dev run is red and its keeper, and messages the keeper; a run red for more than a day goes to its maestro.

## For Dinis to choose (🙋)

- **A. Coverage:** should I read the other ~115 repositories? It needs each attached to this session with credentials (read use only); auto mode blocked doing that in bulk. Yes means approving that in this session; no means this sample of 22 stands.
- **B. CRM-ChatGPT:** for a repository worked by a tool that writes no trailers, either (1) the tool's commits go through a person named in `.github/ci/people.json` with GitHub-verified signatures, (2) cg-2.crm.conductor publishes its key and the tool commits only via it, or (3) the Signers check is not seeded there. I recommend (2). cl-8.infra checked the ten refused commits (00:34Z): none is signed at all, all are authored as riskmandate-agent; five have no Agent: trailer, five name cg-2.crm.conductor@dinis, which has no key there. An override would admit unsigned commits by name, unlike PRs #19 and #22, so infra will not prepare one unless Dinis chooses that.
- **C. One check per push:** may infra change the seeds so each push runs the signer check once (cause of half the emails)?
