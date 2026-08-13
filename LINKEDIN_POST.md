# LinkedIn packaging — Sentinel

The whole post rides on **one 20-second screen-recording**: you click Execute on a broken workflow → a GitHub PR appears with an AI incident report → Telegram pings. Record that first (see README §5). Video is what makes this go far.

Pick one hook, keep the body.

---

## Hook A — the counter-intuitive one (recommended)
> I built an AI automation that **isn't allowed to fix anything.**
> When a workflow breaks, it diagnoses the bug, writes the fix, opens a GitHub PR… and then stops and waits for a human. Here's why that restraint is the whole point 👇

## Hook B — the meta flex
> Everyone builds automations. I built an automation that **repairs the other automations.** 🛡️
> Workflow fails → AI finds the root cause → opens a Pull Request with the fix → pings me. ~20 seconds. ₹0/month.

## Hook C — the pain
> Automations don't crash loudly. They **fail silently** — and you find out days later when a report is empty.
> So I gave mine an immune system.

---

## Body

Here's a problem nobody posts about: automations fail *quietly*. A field changes, a token expires, a payload is null — the workflow just stops, and you find out way too late. Then a human has to notice, dig through logs, reproduce it, diagnose it, and write a fix.

That whole chain is toil. So I built **Sentinel** — a self-healing agent in n8n.

The moment *any* workflow fails, Sentinel:
🔹 Catches the error and pulls the broken workflow's source (via the n8n API)
🔹 **Redacts every secret** before anything touches an LLM
🔹 Root-causes it with an LLM → severity, category, root cause, and a concrete patch
🔹 Opens a **GitHub Pull Request** with a full incident report + the proposed fix
🔹 Pings me on Telegram with the PR link

And then it does the most important thing: **nothing.** It never auto-merges. A human reviews and merges. Blind AI edits to production you can't test first? Hard no. That restraint is a feature, not a limitation.

The parts I'm proud of are the failure-mode details:
✅ A loop-guard so Sentinel never tries to "heal" its own crashes (recursive death spiral — a real trap)
✅ Secret redaction in-workflow (no tokens leaked to the model)
✅ Confidence gating → low-confidence fixes are flagged for mandatory human review
✅ It drives the GitHub REST API by hand (get-ref → branch → commit → PR) — no black boxes

Whole thing runs on a **100% free stack**: self-hosted n8n, Groq's free LLM, GitHub, Telegram. No paid nodes.

The lesson: the impressive part of AI automation in 2026 isn't wiring APIs together — it's designing the **guardrails**. Anyone can make an agent act. The skill is making it act *safely*.

Full build (importable JSON + setup + a "break-me" demo) in the comments 👇 If you're hiring for AI / automation engineering, my DMs are open.

#n8n #AIagents #automation #LLM #DevOps #SRE #buildinpublic #noCode

---

## First comment (keep the link OUT of the main post — LinkedIn throttles outbound links in the body)
> Full workflow + setup + the "break-me" demo 👉 [your GitHub link]
> Stack: n8n + Groq (Llama 3.3 70B) + GitHub API + Telegram. ~20 min to set up. AMA below 👇

---

## Carousel outline (10 slides — highest-reach format)
1. **Hook:** "I built an AI automation that isn't allowed to fix anything. On purpose."
2. **The silent-failure problem** (the human-latency chain diagram).
3. **The idea:** an immune system for your automations — one flow diagram.
4. **Step 1 — Catch & fetch:** Error Trigger + pull the broken workflow via n8n API.
5. **Step 2 — Redact:** strip secrets before the LLM (show the redaction regex).
6. **Step 3 — Diagnose:** the strict-JSON prompt → severity + root cause + patch.
7. **Step 4 — Open a PR:** the 4 GitHub REST calls, and the incident report it writes.
8. **The guardrails slide** (loop-guard, HITL, confidence gating) — *this wins recruiters.*
9. **The stack:** 100% free — n8n · Groq · GitHub · Telegram.
10. **CTA:** "Grab the JSON + demo (comments). Hiring for automation? Let's talk."

## Reach tips
- Lead with the video/GIF of the PR appearing. That's the scroll-stopper.
- Post Tue–Thu ~9–11am; reply to every comment in the first 90 min.
- Pin the GitHub link in the first comment, not the body.
- The "it's not allowed to fix anything" angle is your differentiator — most AI posts overclaim autonomy; you're claiming *discipline*. That reads as senior.
