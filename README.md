# 🛡️ Sentinel — The Self-Healing Automation Agent

**An automation that fixes automations.** When *any* of your n8n workflows fails, Sentinel catches it, pulls the broken workflow's source, root-causes the failure with an LLM, and **opens a GitHub Pull Request** with an incident report + a proposed patch — then pings you on Telegram. A human reviews and merges. It **never auto-merges**.

Built on a **100% free, self-hostable stack**: n8n + Groq (free LLM) + GitHub + Telegram. No paid nodes, no credit card.

> This is a portfolio-grade build. It's deliberately *not* another "AI lead scorer." It demonstrates the things senior AI-automation roles actually screen for: agentic tool-use against real APIs, structured LLM output, secret redaction, loop-prevention, graceful degradation, and human-in-the-loop safety.

---

## 1. The problem (deep analysis)

Automation platforms have a dirty secret: **workflows fail silently.** A vendor changes an API field, a token expires, a payload comes through null — and the automation just... stops. Nobody notices until a customer complains or a report is empty.

Today the loop looks like this:
```
failure → (hours/days of silence) → someone notices → someone reads logs →
someone reproduces it → someone diagnoses it → someone writes a fix → PR → merge
```
Every arrow is **human latency and toil**. For a team running dozens of automations, this is a constant, invisible tax — and the mean-time-to-detect is often measured in *days*.

**Sentinel collapses the loop:**
```
failure → Sentinel diagnoses + drafts a fix + opens a reviewed PR in ~20s → human merges
```
It doesn't replace the engineer's judgment (that's the point — it opens a PR, it doesn't merge). It removes the *detection, triage, and first-draft-fix* toil, which is 80% of the time and 0% of the fun.

**Why this beats the usual portfolio ideas:** it's self-referential (memorable), it touches real engineering surfaces (GitHub API, diffs, SRE concepts), and the safety design (HITL, redaction, loop-guard) is exactly what a hiring manager probes for. It's rare precisely *because* it's harder — which is the signal you want to send.

---

## 2. How it works

```
        Any workflow fails
                │  (Error Trigger fires)
                ▼
       ┌──────────────────┐   name contains "Sentinel"?
       │  Loop Guard (IF) │────────────► yes → Telegram "Sentinel self-failed" (stop)
       └────────┬─────────┘   (prevents infinite self-healing recursion)
                │ no
                ▼
       ┌──────────────────┐   ┌──────────────────────┐
       │ ⚙️ Config +       │──▶│ Fetch Failing         │  GET /api/v1/workflows/:id
       │ Extract Incident │   │ Workflow (n8n API)    │  → the broken workflow's JSON
       └──────────────────┘   └──────────┬───────────┘
                                          ▼
                              ┌────────────────────────┐
                              │ Redact & Locate Node    │ find failing node, strip secrets,
                              │ (Code)                  │ build the diagnosis prompt
                              └──────────┬─────────────┘
                                         ▼
                              ┌────────────────────────┐
                              │ AI Root-Cause & Patch   │ Groq LLM, retry×3,
                              │ (LLM, strict JSON)      │ severity + root cause + patch
                              └──────────┬─────────────┘
                                         ▼
                              ┌────────────────────────┐
                              │ Parse Diagnosis (Code)  │ validate + build PR title/branch/
                              │                         │ file + incident report (base64)
                              └──────────┬─────────────┘
                                         ▼
             Get base SHA → Create branch → Commit report+patch → Open Pull Request
                              (4 GitHub REST calls)          │
                                                             ▼
                                              Telegram: severity, root cause, PR link
```

The LLM returns **strict JSON**: `severity (SEV1/2/3)`, `category`, `root_cause`, `fix_summary`, `patch_type`, `patch`, `test_suggestion`, `confidence`, `requires_human`. Low confidence (<0.5) automatically flags the PR + alert for mandatory human review.

---

## 3. Free stack

| Layer | Tool | Free? |
|---|---|---|
| Orchestrator | **n8n** (self-hosted, Docker) | ✅ |
| Diagnosis LLM | **Groq** `llama-3.3-70b-versatile` | ✅ (free tier; swap for Gemini / Ollama) |
| Source of the broken workflow | **n8n public REST API** | ✅ (built-in) |
| Fix delivery | **GitHub REST API** (PR) | ✅ (free PAT) |
| Alerts | **Telegram bot** | ✅ |

---

## 4. Setup (20 minutes)

### 4.1 Run n8n & enable its API
```bash
docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
```
In n8n → **Settings → n8n API → Create an API key.** Copy it.

### 4.2 Import workflows
Import **`workflow-sentinel.json`** and **`workflow-break-me-demo.json`**.

### 4.3 Fill the ⚙️ Config node (in Sentinel)
- `owner` → your GitHub username/org
- `repo` → a repo you can open PRs in (create an empty one, e.g. `sentinel-incidents`)
- `base_branch` → usually `main`
- `n8n_api_url` → `http://localhost:5678` (or your host)

### 4.4 Create 4 credentials (all free, all Header Auth except Telegram)
| Credential | Type | Header name | Value | Attach to |
|---|---|---|---|---|
| n8n API | Header Auth | `X-N8N-API-KEY` | *(your n8n API key)* | Fetch Failing Workflow |
| Groq | Header Auth | `Authorization` | `Bearer <groq_key>` (console.groq.com) | AI Root-Cause & Patch |
| GitHub PAT | Header Auth | `Authorization` | `Bearer <token>` (scope: `repo`) | all 3 GitHub nodes |
| Telegram | Telegram API | — | bot token from `@BotFather` | both Telegram nodes |

Paste your Telegram `chat_id` (from `@userinfobot`) into the two Telegram nodes. Save & **activate** Sentinel.

---

## 5. Demo it (make the LinkedIn video here)
1. Open **Demo · Break Me** → **Settings → Error Workflow → Sentinel**.
2. Click **Execute Workflow**. The Code node throws `Cannot read properties of null (reading 'total')`.
3. Watch: Sentinel runs → a new branch + PR appears in your GitHub repo with a full incident report and a suggested `order?.total ?? 0` fix → Telegram pings you.
4. Screen-record steps 2–3. That 20-second clip *is* your post.

---

## 6. Why it's "world-class" (your interview script)

- **Human-in-the-loop by design** — it opens a PR, never merges. Safe, reversible, auditable. (Say this first; it's the maturity signal.)
- **Secret redaction before the LLM ever sees data** — Bearer tokens, `ghp_/sk-/AIza…` keys, and `password/secret/token=` values are stripped in-workflow. You don't leak credentials to a third-party model.
- **Loop-prevention** — an explicit guard stops Sentinel from trying to self-heal its own failures (the classic recursive-death-spiral bug). Shows you think about failure modes of the *tool itself*.
- **Raw REST mastery** — it drives the GitHub API by hand (get-ref → create-branch → commit-file → open-PR) instead of leaning on a black-box node. Recruiters read this as "understands what the abstraction hides."
- **Structured, validated AI** — `response_format: json_object` + a salvage-parse + confidence gating. The AI is a *component with a contract*, not a vibe.
- **Graceful degradation + retries** — every external call tolerates failure so a diagnosis is always produced, even if enrichment is partial.

---

## 7. Honest scope (so you can defend it under scrutiny)

Sentinel produces a **reviewed proposed fix**, not a blind auto-commit of a rewritten workflow. That's intentional: auto-merging AI-written changes to production automations you can't first test would be reckless. The strongest, cleanest patches come when the failing node is a **Code node** (Sentinel can emit corrected JS you commit directly); for other node types it proposes corrected parameters / manual steps in the PR for a human to apply. If anyone asks "why doesn't it just fix it?" — *that restraint is the senior answer.*

---

## 8. Extensions (turn it into a product)
- Auto-apply the patch to the workflow JSON via the n8n API on a *staging* instance, run a test execution, and only then open the PR if it passes. (Closes the loop end-to-end — safely.)
- Deduplicate: check for an existing open PR/issue for the same node+error before opening another.
- Add a `sentinel` label + assign the workflow owner as PR reviewer.
- Weekly reliability digest: which workflows fail most, MTTR trend.
- Swap Telegram → Slack/PagerDuty; swap Groq → local Ollama for zero external calls.

---

## 9. Files
| File | Purpose |
|---|---|
| `workflow-sentinel.json` | The Sentinel agent (import this) |
| `workflow-break-me-demo.json` | A buggy workflow to trigger a live demo |
| `LINKEDIN_POST.md` | Ready-to-post write-up + carousel outline |

*After import, re-select credentials and fill the Config node — n8n never exports secrets.*
