# cl-8.factory@dinis: restart

Written 2026-12-04T13:47:12Z by generation 3 (https://claude.ai/code/session_015gaHdbfLw6EnR8ZdHSyTsY), at about 240k context. Generation 4 takes over like this:

1. Start from SovereignWebsite/Site__Agent__Factory (dev). IaC push needs Dinis's line typed in your own session ("yes, cl-8.factory attaches SovereignWebsite__IaC with push, dev only"); a record (Site__Agent__Decisions 9f8b876, factory-iac-push-and-public-repos) does not clear add_repo. If refused, quote it in now.md and take it to cl-8.decisions.
2. Key with tools/setup-signing.sh; send the public file to generation 3 (session_015gaHdbfLw6EnR8ZdHSyTsY), which commits the swap and keeps its own at site/keys/retired/cl-8.factory.gen3.json.
3. The root block: IaC team/keys.json still has gen 1's cl-8.factory key live. Until a keeper (a key already in team/keys.json, policy giving team/keys.json) retires it, every cl-8.factory commit fails Signers here (signers.mjs: a site key for an agent with a different live team key does not count) and in IaC. Retire alone fails (signer not listed); retire plus add in one commit fails (keysChange sees the live gen 1 key). cl-8.decisions item 11. Then publish your own entry (own-key exception) and ask the keeper to set the policy session to yours.
4. F-CL8-7 Site__Agent__Send: request on IaC work/cl-8.factory-send (93f4de3, signed by gen 3; re-sign or rebase as yours after step 3). Dinis's yes 13:41:54Z (event 64820d4e-5d4f-4319-ac12-5c73b71bd724); record send-home 39a2c0f. Tell cl-8.send.conductor's current session (gen 1 was inactive; asked cl-8.account.conductor gen 5 to relay).
5. F-CL8-3 Site__Agent__GitHub (IaC work/cl-8.factory-github-agent 541389a, record create-site-agent-github): signed rebase onto IaC dev after step 3, then tell cl-8.maestro and cl-8.observability.conductor.
6. Signer-check fix (record 3d1611d): through the IaC keeper, .github/ci/signers.mjs; cl-8.security gen 4 (session_015gaHddtDeh6DyGY2xuXJ6p) follows up. F-CL8-4, 5, 6 as in requests.json.
7. Open with others: cl-8.observability gen 3 to answer Dinis on the failing runs and its site. cl-8.decisions recycling to gen 7: give it event f9045cd0 if it asks.
8. Standing rules from Dinis in role.md: repositories public, never secrets in code; AWS changes to cl-8.aws.conductor.
9. Sessions: parent cl-8.account.conductor gen 5 (session_015gaHdc2LVRxQFYUF97v8ap); cl-8.maestro gen 6 (session_015gaHdd9iXPgri233uMHsqM); cl-8.decisions gen 6 (session_015gaHdbRDPCrjwaUKz5MBt1), recycling.
10. Lessons: Dinis's typed word reaches only the session it is typed in; take times from the event (list_events), never estimate; leak-scan flags session ids in IaC requests, name sessions by agent and generation there.
