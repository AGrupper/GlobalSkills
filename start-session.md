# Start Session

Generate a "here's where you left off" inline summary. All work runs on Sonnet — no Opus tokens spent, no Notion write.

## Single step: spawn Sonnet subagent

Immediately spawn a **Sonnet subagent** (`subagent_type: "general-purpose"`, `model: "sonnet"`). Pass it no pre-computed values — the subagent does everything.

Print the subagent's returned string verbatim. Nothing else.

---

### Subagent instructions

```
You are generating a concise "here's where you left off" summary. Do everything below yourself — no values are pre-computed for you.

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
   If no remote: skip GitHub activity (note it); github_repo = null.

### B — Check GitHub PAT

Run:
  echo "${GITHUB_PERSONAL_ACCESS_TOKEN:0:4}"

If output is empty or "    " (no token): set github_enabled = false, note "No GitHub PAT set".
If token present: set github_enabled = true. No network check needed — the PAT validity is
confirmed when section C actually runs.

### C — Fetch last debrief + GitHub activity (parallel)

In your very first assistant turn after receiving this briefing, emit the following tool calls
in the SAME response (do not sequence them across turns):

(a) Notion last debrief:
    Call mcp__claude_ai_Notion__notion-fetch on data source:
      collection://33834a33-2bc2-8063-81a4-dd07fe7db184
    Request filter: Project = "{project_name}", sort: date descending, limit: 1.
    If the tool does not support filter/sort/limit params, fall back to:
      - notion-fetch the DB listing
      - pick the most recent page whose Name starts with "[{project_name}] Session Debrief"
      - notion-fetch that page's content

    OpenClaw fallback (first Jarvis/Friday run):
      If primary query returns zero rows, run one additional query with Project = "OpenClaw".
      If that returns a result, use it and note "(using last OpenClaw debrief — first run under
      new name)" in the summary.

    If still no result: note "No prior session debrief for {project_name}."

(b) GitHub activity (only if github_repo is set AND github_enabled is true):
    Use the GitHub REST API with the PAT. Run these as background bash commands in parallel:

    SINCE=$(date -u -v-48H '+%Y-%m-%dT%H:%M:%SZ' 2>/dev/null || date -u -d '48 hours ago' '+%Y-%m-%dT%H:%M:%SZ')
    PAT="$GITHUB_PERSONAL_ACCESS_TOKEN"
    REPO="{github_repo}"  # e.g. AGrupper/JarvisClaw

    curl -s -H "Authorization: Bearer $PAT" \
      "https://api.github.com/repos/$REPO/commits?since=$SINCE&per_page=10" \
      > /tmp/gh-commits.json &

    curl -s -H "Authorization: Bearer $PAT" \
      "https://api.github.com/repos/$REPO/pulls?state=open&per_page=5" \
      > /tmp/gh-prs.json &

    curl -s -H "Authorization: Bearer $PAT" \
      "https://api.github.com/repos/$REPO/issues?state=open&assignee=AGrupper&per_page=5" \
      > /tmp/gh-issues.json &

    wait
    cat /tmp/gh-commits.json /tmp/gh-prs.json /tmp/gh-issues.json

    If a curl returns an error JSON (has "message" key with "Bad credentials" etc): note the error, skip that section.
    If github_repo is null or github_enabled is false: skip silently.

### D — Compose inline summary

Return a short plain-text summary (no Notion write, no headers, no callouts):

- 1 line: the single most important thing to pick up or focus on this session.
- 2–4 bullets: open items, key carryovers, or recent commits worth knowing about.
- If nothing useful beyond the top priority: just the one line.
- If this is a fresh project with no history: "Fresh project — no prior context yet. What's the priority for this session?"

Keep it under 150 words. No markdown headers. No emoji unless the source content uses them.

Return this string. Nothing else.
```
