# T3 Support Intelligence Layer

An agentic AI system for a Tier 3 (deepest-escalation) engineering support team. It
triages incoming support tickets, finds the fix from years of resolved history, drafts
an engineer-reviewed response, detects when several tickets are really one incident, and
can investigate live infrastructure and propose a recovery — all with a human approving
before anything is sent or executed.

Built as a two-week hackathon MVP.

> **About this repository — README only, no source code.** The source code for this
> project **cannot be published** and is not included here. It integrates with internal
> enterprise infrastructure — a private LLM gateway, a self-hosted Jira instance, internal
> service APIs on a separate network, and Google Chat — and is tuned against a corpus of
> real support tickets, so it has to stay private. **This README is the only artifact
> made public.** It documents the full architecture and engineering decisions so the work
> can be reviewed and discussed without exposing any internal data. Internal hostnames, IP
> addresses, identifiers, and project names are intentionally abstracted throughout.

---

## Results & Impact

| Metric | Improvement |
|---|---|
| **Customer Ticket Resolution** | ⏱️ 4 hours → **20 minutes** |
| **Severe Server Incident Recovery** | ⏱️ 200 minutes → **30 minutes** |
| **Information Gathering** | 📋 Days of delays → **Automatic field population** |

The system dramatically accelerates support workflows by automating information triage, applying proven fixes from historical data, and enabling rapid incident investigation—all while maintaining human approval gates for safety and accountability.

---

## The problem

Tier 3 is where the hardest tickets land after Tiers 1 and 2 escalate. By the time one
reaches a T3 engineer, it usually has one of three problems:

1. **It's incomplete.** It's missing the device identifiers, logs, or reproduction steps
   the engineer needs before they can even begin — so the first action is almost always
   to bounce it back and wait.
2. **It's a repeat.** The same root cause was solved before, but the fix is buried in one
   of thousands of closed tickets that nobody has time to search.
3. **It's secretly an incident.** Five "call failure" tickets in an hour usually mean one
   server-side fault, not five unrelated bugs — but each is worked in isolation.

An existing automation bot already auto-assigns tickets and links lookalikes. It does
**not** check completeness, classify *why* a ticket is what it is, propose an actual fix,
or recognize an incident. This project targets exactly those gaps.

## The solution

A pipeline of cooperating agents sits between the ticket queue and the engineer. It reads
each ticket, retrieves similar resolved tickets, and either **drafts a fix-backed reply**,
**drafts a request for the missing information**, or — for automated monitoring alerts —
**investigates the infrastructure and proposes a recovery**. When several tickets cluster,
it escalates them as a single incident. The engineer reviews every draft in Google Chat
and approves it before it becomes a formal Jira comment. Nothing is ever sent or executed
autonomously.

---

# Solution design

## 1. Agents

The system is five cooperating components orchestrated by a state machine. Three call an
LLM, one is deterministic logic, and one is a tool-using ReAct agent.

| Agent | Type | Role | Output |
|---|---|---|---|
| **Ingestion** | Pipeline node | Entry point. Normalizes the ticket payload — description *plus the comment thread*, where the real signal usually lives. | Normalized ticket |
| **Intake** | LLM (fast tier) | The RAG-bearing agent. Retrieves the closest resolved tickets and (a) gates on completeness, (b) suggests a near-duplicate + its proven fix, (c) classifies key fields. | Completeness gate + near-duplicate match (or ∅) |
| **Correlator** | Deterministic | Cross-ticket check. If *N* open tickets share a cluster (same near-duplicate or same problem type) inside a time window, it raises an incident and hands off. | Incident escalation (or ∅, flow continues) |
| **Response Composer** | LLM (reasoning tier) | Drafts the engineer-facing output. **Variant A**: a Jira comment citing the matched fix. **Variant B**: a polite "we need X, Y, Z" bounce when the ticket is incomplete. | Approved-pending chat card |
| **Recovery Copilot** | LLM (ReAct agent) | For suspected incidents and monitoring alerts: investigates live infrastructure (health, alarms, queues), reasons over the results, and proposes a recovery action. | Recommended recovery or escalation |

**Intake is the headline.** It deliberately biases toward suggesting *nothing* — a wrong
fix is worse than no fix — and only surfaces a past ticket's resolution when the match is
strong. The field classifications each carry a one-line justification, which is precisely
what the existing bot never produces.

## 2. Orchestration flow

A **LangGraph `StateGraph`** wires the agents together. A ticket enters at Ingestion and
exits at one of three terminal branches:

```
                       ┌─────────────┐
   ticket  ───────────▶│  Ingestion  │   normalize payload
                       └──────┬──────┘
                              ▼
                       ┌─────────────┐
                       │   Intake    │   RAG + completeness + classify   (LLM)
                       └──────┬──────┘
                              ▼
                       ┌─────────────┐
                       │ Correlator  │   N similar open tickets? → raise incident
                       └──────┬──────┘
                              │  route
              ┌───────────────┼────────────────────┐
              ▼               ▼                     ▼
       ┌────────────┐  ┌──────────────┐     ┌──────────────┐
       │  Compose   │  │ Compose-     │     │   Monitor    │
       │ (variant A)│  │ bounce (B)   │     │              │
       │            │  │              │     │ auto-investigate
       │ draft reply│  │ ask for info │     │ + ask-to-     │
       │ with fix   │  │              │     │ recover       │
       └─────┬──────┘  └──────┬───────┘     └──────┬───────┘
             │                │                    │
             ▼                ▼                    ▼
        pending_engineer  needs_more_info     pending_engineer
```

- **Compose** — ticket is complete → draft a fix-backed Jira comment.
- **Compose-bounce** — ticket is missing fields → draft a request for them.
- **Monitor** — the ticket is an automated monitoring alert, not a customer report → skip
  the customer reply entirely, run server health checks via the Recovery Copilot, and ask
  the engineer (in Chat) to approve a recovery.

The Correlator runs on every ticket but is **non-fatal by design**: the normal
Intake → Compose path always continues, so an incident-handoff failure can never break
ticket processing.

A background **poller** closes the loop. When a ticket is updated in Jira (e.g. the
customer finally supplies the missing logs), the orchestrator re-runs automatically and a
ticket can move from `needs_more_info` to `pending_engineer` with no human touch.

## 3. Network & deployment topology — connecting across VPNs

This is the part that makes the system non-trivial: the orchestrator is a single process,
but the agents reach services on **three different networks**, and one agent's reasoning
and actions live on *different* networks at the same time.

```
┌────────────────────────────────────────────────────────────────────────────────────┐
│  ZONE A — APPLICATION HOST  (engineer workstation / hosted Python runtime)  │
│                                                                             │
│   FastAPI process (single):                                                 │
│     • LangGraph orchestrator  ── Ingestion · Intake · Correlator · Composer │
│     • Recovery Copilot (ReAct agent)                                        │
│     • Web dashboard (engineer review/approve UI)                            │
│     • ChromaDB (vector store)   • SQLite (ticket state)                     │
│     • Local embeddings (sentence-transformers)   • APScheduler poller       │
└───┬──────────────────┬───────────────────────┬─────────────────────┬───────┘
    │                  │                        │                   │
    │ HTTPS            │ HTTPS                  │ HTTP              │ HTTPS
    │ (API key)        │ (Bearer PAT,           │ (REST tool calls)│ (webhook,
    │                  │  behind IAP)           │                   │  outbound)
    ▼                  ▼                        ▼                   ▼
┌─────────────────────────────────┐  ┌────────────────────┐  ┌──────────────────────┐
│  ZONE B — CORPORATE NETWORK / VPN│  │ ZONE C — CLOUD VM   │  │ ZONE D — PUBLIC NET  │
│                                  │  │ (separate segment)  │  │ • Google Chat        │
│  • Internal LLM gateway          │  │ • Recovery /        │  │   (Cards v2)         │
│    privacy-tiered models         │  │   switchover API    │  │                      │
│    (Claude / Gemini family;      │  │ • Field-check API   │  │                      │
│    not trained on our data)      │  │   (RabbitMQ /       │  │                      │
│  • Self-hosted Jira (REST v2)    │  │    Consul / alarms) │  │                      │
└─────────────────────────────────┘  └────────────────────┘  └──────────────────────┘
                                                                      │
   engineer clicks a card button                                     │ inbound
                    ▲                                                 ▼
                    │                          ┌──────────────────────────────┐
                    └──────────────────────────│  Cloudflare tunnel (HTTP/2)   │
                                               │  → Zone A web dashboard        │
                                               └──────────────────────────────┘
```

**Zone B — corporate network (VPN).** All LLM reasoning routes through an internal,
privacy-tiered gateway (HTTPS + API key), and Jira is a self-hosted instance behind an
identity-aware proxy (HTTPS + Bearer personal-access-token). This is where the ticket
corpus is pulled from and where approved comments are written back.

**Zone C — cloud VM (separate network segment).** The live infrastructure the Recovery
Copilot inspects — a recovery/switchover service and a field-check service exposing
queue, service-discovery, and alarm state — runs on a separate cloud VM, reached over
HTTP REST calls.

**Zone D — public internet.** Google Chat is the engineer's notification surface. Cards
are posted via an **outbound-only** incoming webhook.

**The cross-network ReAct loop.** The Recovery Copilot is one agent whose *brain* and
*hands* sit on different networks: it **reasons** by calling the LLM gateway on the
corporate network (Zone B), and **observes/acts** by calling the field-check and recovery
APIs on the cloud VM (Zone C). The orchestrator host (Zone A) is the only place with a
route to both, so it acts as the bridge.

**Why the tunnel exists (Zone D ↔ Zone A).** An incoming webhook is outbound-only — it
can post cards but can't receive button callbacks — and Google Chat refuses to open an
`http://localhost` link. So every card button is a **deep link** into the dashboard,
served over HTTPS through a Cloudflare quick tunnel. The tunnel is pinned to **HTTP/2**
because the corporate VPN blocks the QUIC/UDP path that the tunnel would otherwise prefer.
The engineer clicks a card → Cloudflare edge → tunnel → the local dashboard opens on the
right ticket.

## 4. Data & retrieval

- The retrieval corpus is ~11.6k **resolved** historical tickets.
- Each ticket is distilled by an LLM pass into a compact `{issue, what was tried, fix}`
  summary *before* embedding, so retrieval matches on the **shape of the problem and its
  resolution** rather than on noisy alert boilerplate.
- Two evaluation signals were mined from the corpus for free, to tune retrieval quality
  without hand-labelling: the existing bot's "similar ticket" suggestions, and
  human-resolved "duplicate of" links between tickets.
- Embeddings are computed **locally** (`all-MiniLM-L6-v2`) and stored in ChromaDB on-box —
  no ticket text is sent to any embedding API.

---

## End-to-end walkthrough

1. The poller picks up a newly assigned ticket (or one is pasted into the dashboard).
2. **Ingestion** normalizes it; **Intake** retrieves similar resolved tickets, decides
   whether it's complete, classifies its key fields with reasons, and — if there's a
   strong match — attaches the past ticket's fix.
3. **Correlator** checks for a cluster of similar open tickets; if found, it raises an
   incident and hands off (without blocking the main flow).
4. The graph routes to **Compose** (fix-backed draft), **Compose-bounce** (request for
   missing info), or **Monitor** (auto-investigate).
5. A **Google Chat card** lands in the team space with the draft and link buttons.
6. The engineer clicks through to the **dashboard** (via the tunnel), reviews, and
   approves.
7. On approval, the formal comment is written back to **Jira** — sandboxed and audited.

---

## Engineering highlights

- **Cross-network agent orchestration.** A single orchestrator bridges three networks and
  runs a ReAct loop whose reasoning (LLM gateway, corporate VPN) and tool calls
  (infrastructure APIs, cloud VM) live on different segments.
- **Real-corpus RAG with mined ground truth.** Retrieval over ~11.6k resolved tickets,
  with summary-level embeddings and two free evaluation signals harvested from the corpus.
- **PII-safe by construction.** Every LLM call uses privacy-tiered models that don't train
  on the data; embeddings run locally. No ticket content reaches a third-party model API.
- **Sandboxed, approval-gated writes.** Jira writes are confined to a single sandbox
  project by a hard prefix check that runs *before* any network call, and default to an
  append-only audit log; live writes are explicit opt-in.
- **Closed-loop re-ingestion.** A ticket updated in Jira automatically re-runs the
  pipeline, advancing it from "needs more info" to "ready" with no human in the loop.
- **Incident correlation.** Turns a pile of similar tickets into one recognized incident
  and hands it to an investigation agent, while per-ticket drafting continues regardless.
- **Resilient handoffs.** Every external call (Chat, infrastructure APIs, incident
  handoff) is wrapped so a downstream failure can never break the core graph.

---

## Tech stack

| Layer | Choice |
|---|---|
| Language | Python 3.11 |
| Agent orchestration | LangGraph (`StateGraph`) |
| Web framework | FastAPI |
| LLM access | Internal privacy-tiered gateway (Claude / Gemini family) |
| Embeddings | `sentence-transformers/all-MiniLM-L6-v2` (local) |
| Vector store | ChromaDB |
| Ticket store | SQLite |
| Scheduling | APScheduler (in-process) |
| Engineer surface | Google Chat (Cards v2) + a web dashboard |
| Inbound HTTPS | Cloudflare quick tunnel (HTTP/2) |
| Dependency mgmt | Poetry |

The stack was chosen to run with **zero cloud provisioning**, so the entire end-to-end
story could be built and demoed inside two weeks.

---

## Security & privacy posture

- LLM calls use privacy-tiered models that do not train on submitted data.
- Embeddings and the vector store are fully local.
- Jira writes are prefix-locked to a sandbox project and audited; live writes are opt-in.
- All secrets (API keys, tokens, webhook URLs) are environment-supplied and never
  committed.

---

## Scope

Deliberately cut from an original nine-agent design to a focused, demoable path.

**Built:** Ingestion · Intake (RAG completeness + near-duplicate + classification) ·
Correlator · Response Composer (two variants) · Recovery Copilot · monitoring-alert branch.

**Deferred as future work:** a dedicated log-driven Diagnosis agent, knowledge
crystallization, shift digests, and trend detection.

---

## Status

Hackathon MVP — built end-to-end and demoed. Not a production system.
