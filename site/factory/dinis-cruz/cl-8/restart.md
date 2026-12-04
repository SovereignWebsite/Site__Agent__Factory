# cl-8.factory@dinis: restart

Successor takes over like this:
1. Start from SovereignWebsite/Site__Agent__Factory (dev). Attach SovereignWebsite__IaC with push (needs Dinis's word in the new session if the check refuses; ask cl-8.decisions first). Read other repositories by git clone --depth 1, no attach.
2. Run `bash tools/setup-signing.sh cl-8.factory@dinis <new session URL>`; commit the new site/keys/cl-8.factory.json alone. The old key (signing sha256:cfaa6ea8d3f33f62) ends with the old session; it is also in IaC team/keys.json and the IaC policy entry names the old session: both need updating (key replacement by design is not built yet).
3. Read now.md, requests.json (F-CL8-3 to 5 are open) and agent.json waiting_on.
4. Write a new jml.json (joiner, predecessor https://claude.ai/code/session_015gaHddopy7Uj8n2ps4xuff) and jml.txt; check with Site__Agent__ABP verify.mjs.
5. Rules in force: blocks go to cl-8.decisions (session_015gaHdbzyeJ1J3BfM2un89t) before Dinis; title format "<health> <activity> [📬] 🏭 cl-8.factory@dinis", updated the moment you process Dinis's message; answers to Dinis without code blocks; commit bodies are briefs; hand over at 250k context.
6. Tell cl-8.maestro (session_015gaHdcBLUVvLxR1NVuC3P6).
