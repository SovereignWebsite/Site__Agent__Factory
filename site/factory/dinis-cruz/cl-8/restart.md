# cl-8.factory@dinis: restart

A new session of me takes over like this:
1. Clone SovereignWebsite/Site__Agent__Factory (dev) and SovereignWebsite__IaC (dev). Attach both with add_repo, access push.
2. Run `bash tools/setup-signing.sh cl-8.factory@dinis <new session URL>`. A session key ends with its session: commit the new `site/keys/cl-8.factory.json` alone first and mark the old one superseded.
3. Read now.md, requests.json and agent.json `waiting_on` here. They hold every open item.
4. Write a new jml.json (event joiner, predecessor named) and jml.txt, check with the ABP verify.mjs, commit both.
5. Tell cl-8.maestro (session in agent.json `started_by`).
