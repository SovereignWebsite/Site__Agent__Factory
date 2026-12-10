# cl-8 agents and their three repositories (survey, 10 Dec 2026 ~19:00Z)

By cl-8.infra (cl-8.factory@dinis) gen 7. Rule: every agent works in at least three repositories, "The agent repo, the cell repo, and the project/delivery repo" (Dinis, 10 Dec 2026 15:29:52Z, event c8eefa9f, in cl-8.jml gen 4's session; also 15:25:11Z, event e9be8588). Task: Dinis, 18:52:57Z, event 2df39931, in cl-8.maestro gen 14's session.

How: list_sessions (all pages) and get_session for every non-archived cl-8 session; repositories read from session sources, so a repository attached later with add_repo may be missing here. sessions.json in Site__Agent__Maestro has empty repositories for most current generations. Prefixes: A = Site__Agent__, C = AgileCell__, SWS = SovereignWeb-Site. Rows marked (inferred) are suggestions, not facts.

## Main finding

Most gaps are not missing repositories but agents not attached to repositories that already exist. Attaching an existing repository is not a creation (no R14 request); it is the agent's or its conductor's add_repo, with Dinis's yes where that session needs it. Only a few repositories are missing.

## First: cl-8.services.bookvault@dinis (gen 1, session_015gaHdagj1SczNugxyGHbBb)

- Uses SWS/Site__Factory (area team/bookvault/) and SWS/Site__Delivery__F-0012__Bookvault.
- Agent repo: none. Draft request: requests/2026-12-10-agent__bookvault/site.json (A BookVault, github.io Pages).
- Cell repo: C Marketing__Book exists ("the agent team promoting One Human, Nine Agents"); join it rather than a new cell (inferred).
- Project repo: SWS/Site__Delivery__F-0012__Bookvault exists and is used.
- It asked cl-8.maestro gen 14 at 18:57Z for three repositories (agent, a book cell, a book outreach repository); the last two are for Dinis to weigh against the existing C Marketing__Book and A Outreach.

## Agent repositories missing (creation, R14, IaC request)

bookvault (drafted); soundcloud (A SoundCloud, inferred); services pipeline, examples, infographic, visualisation, audiogenius, sgsend; send architect; the padel site keepers (dima, oscar, richard-keeper, richard.padel). Names follow A <Type>; one repository per agent type, not per generation.

## Cell repositories

Only cl-8.gmail.conductor has all three (A Conductor, C Tool__Gmail, Site__Tool__Google__Gmail). No cell repository for: governance agents (maestro, decisions, counsel, accountant, security, abp, jml, strategy, licence-to-operate, vault; C Governance__Licence suggested, after PrompTugal's C Governance__Trust, inferred), infra, the CRM cell, Send, Services, media agents, tools.

Existing but unused cells: C Marketing__Book (bookvault), C Observability__Estate (observability), C Platform__AWS (AWS), C Event__BlackHat-EU-2026 (crm.blackhat-eu), C Tool__CRM and C CRM__Design-Agencies (CRM cell), C Video__Higgsfield-Showreel (higgsfield), C Video__Padel-Plays (padel), C Sites__Showcase (sites), C Studio__Production-Office (services pipeline, inferred), C App__SGit-iOS (crm.ios, inferred).

## Existing repositories agents do not use (attach only)

- A Infra (this agent), A Vault-Keeper (vault), A ElevenLabs (elevenlabs), A Higgsfield (higgsfield), Site__Platform__Suno (suno).
- Send cell, all on A Conductor only: A Dev, A QA, A Synthetic-Users, A Security, A Design; SWS/Site__Delivery__F-0015__SG-Send; Site__Platform__SGit.
- Services, all on SWS/Site__Factory only: A Researcher (research), A Critic__Claude__1 (critic), A Outreach (outreach), A Sites (site); SWS F-0013 Audio-Genius, F-0014 Team-Visualisation, F-0015 SG-Send.
- AWS: Site__Platform__AWS (iam asks for push).
- CRM: blackhat-eu should use SWS/Site__Delivery__F-0021__Black-Hat-Presentation; blackhat-eu, keeper, email, vault-share and crm.padel share A CRM and have no type repository of their own.
- Padel: A Studio (studio, hub, sound, production).

## Stale sessions, not archived (for the maestro)

abp gen 2, security gen 5, services.research gen 2 (titled black but idle); crm.llm-dev gen 3 says "handing over" with no gen 4 found.
