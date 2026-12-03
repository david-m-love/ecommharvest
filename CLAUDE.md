@AGENTS.md

## Open Loop Protocol (GTD capture)

Canonical protocol: `sops/open-loop-protocol.md` in the david-m-love/love-brain
repo. That file wins over this summary if they ever disagree.

At the end of a work session, or when a GTD capture is requested:
1. Produce one capture with these fields: title, URL, date, project or repo,
   where it left off, what was produced or decided, what is unfinished,
   open loop (yes or no), next action, owner, GTD disposition (pursue,
   delegate, pin as idea, save as reference, or drop), and a nudge score
   out of 10 for how likely David wants a nudge to wrap it up.
2. Add david-m-love/love-brain as a second repo in this session before
   logging. Sessions here are scoped to a single repo, and the GitHub MCP
   tools are retired, so the capture cannot be filed until love-brain is added.
3. File the capture as a pull request to love-brain, one file per capture at
   `tasks/inbox/T-YYYY-MM-DD-NN-<slug>.md`, plus a one-line entry in the brand
   log if a folder for that brand exists. Never commit a capture directly
   to main.
4. Create an Asana task only when there is a real next action with a named
   owner, and file it in that brand's own Asana workspace and project.
5. If the self-log fails, say so in the session. Jarvis runs a nightly sweep
   and files any capture that was missed.
