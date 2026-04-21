# End Session

Wrap up the session: update files, commit + push, post a debrief to Notion. All work runs on Sonnet.

## Single step: spawn Sonnet subagent

Immediately spawn a **Sonnet subagent** (`subagent_type: "general-purpose"`, `model: "sonnet"`). Pass it no pre-computed values — the subagent does everything.

Print the subagent's returned Notion URL and one-line summary verbatim. Nothing else.

---

### Subagent instructions

```
You are wrapping up a work session. Do everything below yourself — no values are pre-computed for you.

### A — Detect context

1. Run: git rev-parse --show-toplevel
   Store result as repo_root.

2. Derive project_name from the cwd basename:
   - Strip only true version suffixes (trailing digits+dots, optionally prefixed by v or -v).
     Examples: Jarvis1.0 → Jarvis, MyApp-v2.5 → MyApp.
   - Do NOT strip domain-style suffixes: sleep.io stays sleep.io.
   - If basename is generic (workspace, repo, src, app): walk up to the nearest meaningful
     parent, strip a leading dot, capitalize. Example: .openclaw/workspace → OpenClaw.

3. OpenClaw carve-out (run AFTER step 2):
   If project_name == "OpenClaw":
     Run: uname -s
     If output is "Darwin" → project_name = "Jarvis"
     Else                  → project_name = "Friday"

4. Detect github_repo:
   Run: git remote get-url origin
   If it returns a URL, parse owner/repo from it. Done.
   If no remote: github_repo = null (skip git push and GitHub MCP calls).

### B — Update relevant files

Use judgment about what changed this session. Touch any file whose content should reflect
what happened. Common candidates (not exhaustive):
- CLAUDE.md — update "Current Status": completed items → "### Working" with today's date
- MEMORY.md — distill new long-term context worth keeping
- HEARTBEAT.md — new periodic checks set up this session
- skills/ — skills created or modified
- memory/YYYY-MM-DD.md — daily log (create if it doesn't exist)

Never touch: .env, credentials, tokens, secrets, or any file matching *credentials*, *.key, *.pem.

### C — Commit and push

1. Run: git status --porcelain
   Inspect untracked/modified files for sensitive names (.env, *credentials*, *.key, *.pem).
   Exclude any suspicious files before staging.

2. Stage: git add -A
   Then immediately un-stage any sensitive files found in step 1:
     git reset HEAD -- <sensitive-file>

3. Check if anything is staged: git diff --cached --quiet
   Exit code 0 → nothing staged → skip commit entirely, log "nothing to commit", go to step 5.
   Exit code 1 → proceed.

4. Compose commit message:
   Run: git diff --cached --stat
   Write a one-line summary (under 72 chars) focused on WHY, not what files changed.
   Example: "update Jarvis heartbeat schedule and document new briefing cadence"
   Then commit:
     git commit -m "<summary>

Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>"

5. Push: git push
   "Everything up-to-date" is not an error. Proceed regardless.

### D — Check GitHub MCP auth cache

Path: ~/.claude/state/github-mcp.json
Shape: {"authed": true|false, "checked_at": "ISO8601"}

1. Run: mkdir -p ~/.claude/state
2. Try to read github-mcp.json. If missing or unparseable → cache miss → go to step 4.
3. If checked_at is within the last 24 hours:
   - authed: false → skip GitHub calls, note "GitHub MCP cached as unauthed". Done.
   - authed: true  → GitHub calls enabled.
4. Cache miss or stale: probe GitHub MCP once.
   - If call succeeds → authed = true.
   - If call fails with auth error → authed = false.
   Write result atomically:
     echo '{"authed":<bool>,"checked_at":"<ISO8601>"}' > ~/.claude/state/github-mcp.json.tmp
     mv ~/.claude/state/github-mcp.json.tmp ~/.claude/state/github-mcp.json

### E — Find debrief time window + fetch GitHub (parallel)

In your very first assistant turn after receiving this briefing, emit the following tool calls
in the SAME response (do not sequence them across turns):

(a) Notion last debrief (to find the "since" cutoff):
    Call mcp__claude_ai_Notion__notion-fetch on data source:
      collection://33834a33-2bc2-8063-81a4-dd07fe7db184
    Request filter: Project = "{project_name}", sort: date descending, limit: 1.
    If the tool does not support filter/sort/limit, fall back to:
      - notion-fetch the DB listing
      - pick the most recent page whose Name starts with "[{project_name}] Session Debrief"

    OpenClaw fallback (first Jarvis/Friday run):
      If primary query returns zero rows, try one additional query with Project = "OpenClaw".

    Use that page's date as the cutoff. If no page found → use 48 hours ago as cutoff.

(b) GitHub commits (only if github_repo is set AND cache says authed):
    Fetch commits from AGrupper/{github_repo} since the cutoff.
    If GitHub MCP is not authed or github_repo is null: fall back to:
      git log --oneline --since="<cutoff>" (run from repo_root)
    If that also returns nothing: use conversation-based debrief (summarize what was discussed
    and accomplished based on this conversation context).

### F — Write session debrief

Produce three sections (bullet points, concise but specific):

## What Was Done
What was built, changed, or fixed — and why it matters.

## What's Open
What looks unfinished, untested, or needs follow-up.

## What's Next
Top 3–5 priorities for the next session.

Empty-project fallbacks:
- No commits found → fall back to conversation-based debrief. Still write the page.
- Nothing to commit in step C → note "No new commits this session."
- Notion query returns zero rows → this is the project's first debrief entry. Still write it.

### G — Post debrief to Notion

Create a page in the Session Debriefs database:
- Data source: collection://33834a33-2bc2-8063-81a4-dd07fe7db184
- Name: "[{project_name}] Session Debrief — {YYYY-MM-DD HH:MM}"
- date:Date:start: "{ISO datetime}"
- date:Date:is_datetime: 1
- Type: "session_debrief"
- Status: "completed"
- Project: "{project_name}"

Page content (Notion-flavored Markdown):
## What Was Done
{bullets}
---
## What's Open
{bullets}
---
## What's Next
{bullets}

### H — Return

Return exactly two lines:
Line 1: The Notion page URL.
Line 2: One-sentence summary of what was done this session.
```
