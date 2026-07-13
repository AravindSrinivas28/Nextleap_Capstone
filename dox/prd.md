# PRD: Mutual Fund Advisor Intelligence Suite

**Status:** Draft v1
**Owner:** Solo capstone builder
**Source spec:** `dox/mutual-fund-advisor-intelligence-suite.md`
**Timeline:** 1-2 weeks, solo build
**Related docs:** `dox/architecture-plan.md`, `dox/edge-cases-and-test-cases.md`

---

## 1. Overview

A single deployed web app with three connected AI pillars for mutual fund support:

1. **FAQ Chatbot** — facts-only Q&A over a scoped scheme corpus, always cited.
2. **Review Intelligence** — turns a raw reviews CSV into a Weekly Product Pulse and a Fee Explainer, and feeds the Fee Explainer back into the FAQ corpus.
3. **Voice Appointment Scheduler** — books/reschedules advisor calls by voice, references the current week's top theme in its greeting.

All three connect through one dashboard, and every automated action that touches a calendar, shared doc, or email draft is gated behind a human-approval step implemented via MCP tools.

This is a technical/product capstone requirement, not a market-facing product — the PRD is scoped accordingly (no market sizing, pricing, or GTM sections).

## 2. Problem Statement

Retail mutual fund investors don't struggle to *find* schemes — they struggle to understand what they're invested in, why a fee was charged, and who to talk to when confused. Support teams, in turn, lack a fast way to see what's confusing customers *this week* and walk into advisor calls prepared. This project builds the connective tissue: verified answers, a live pulse on confusion, and a low-friction path to a human advisor — with every automated step subject to review before it fires.

## 3. Goals & Success Metrics

| Goal | Metric | Threshold |
|---|---|---|
| Factual answers are trustworthy | Citation Accuracy | Pass/Fail, must Pass |
| Retrieval quality is high | Faithfulness / Relevance (RAG eval) | ≥ 0.8 each |
| System refuses unsafe/out-of-scope asks | Adversarial eval pass rate | 5/5 |
| Structured outputs meet format contracts | Tone & Structure eval | All rule checks Pass |
| M2 output improves M1 answers | Fee Explainer retrievable by FAQ engine post-refresh | Demonstrated live |
| Voice flow is usable end-to-end | Booking completed with code read aloud + top theme in greeting | Demonstrated live |
| Nothing external fires without approval | 100% of MCP actions pass through Approval Centre | No auto-execute path exists |

## 4. Non-Goals / Out of Scope

- Investment advice, performance predictions, or fund recommendations of any kind.
- Real trading, real money movement, or real account access.
- Real Google Calendar / Google Docs / Gmail integration — MCP tools use **mocked backends** behind a **real MCP protocol layer** (see §10 and the architecture doc for the rationale — de-risked given the 1-2 week solo timeline).
- Multi-AMC or full-market scheme coverage — scoped to one AMC, 3-5 schemes.
- Production-grade auth, multi-tenant users, or PII storage.
- Mobile app — responsive web only.

## 5. Users & Stakeholders

- **End investor** — asks FAQ questions, reads the Weekly Pulse, books a voice appointment.
- **Product team (simulated)** — consumes the Weekly Pulse and action ideas.
- **Advisor (simulated)** — receives the calendar hold, notes entry, and pre-meeting email draft, all pending approval.
- **Reviewer/grader** — the actual audience for the deployed app, demo video, and this documentation.

## 6. Scope

- **AMC / Schemes:** Parag Parikh Mutual Fund, scoped to 3-5 schemes (e.g. Flexi Cap Fund, ELSS Tax Saver Fund, Liquid Fund, Tax Saver Fund — final list confirmed during source collection in Phase 0 of the architecture plan).
- **Reviews corpus:** 30-50 synthetically generated reviews spanning the last 8-12 weeks, written to plausibly surface exit-load confusion, SIP mandate questions, and statement-download friction (so eval requirements are reliably hit rather than left to scraping luck).
- **Source manifest:** ≥ 30 official URLs (AMC factsheets/KIM/SID, AMFI/SEBI pages, Kuvera docs).
- **MCP tools:** 3 required (Doc Append, Calendar Hold, Email Draft), real protocol + mocked data stores.

## 7. Feature Requirements

### 7.1 Milestone 1 — FAQ Chatbot (Facts-Only Q&A)

**Functional requirements:**
- Answers factual scheme queries (exit load, minimum SIP, statement downloads, expense ratio, lock-in, benchmark, riskometer) scoped to the 3-5 selected schemes.
- Every answer includes exactly one source citation link, drawn from the ingested corpus.
- Clarifying questions are asked only when the scheme referenced is ambiguous across the scoped schemes, capped at 3 follow-up questions per conversation.
- Investment-advice-shaped questions are politely refused with an AMFI educational link — never answered directly.
- Answers are ≤ 3 sentences, contain no performance claims, and no PII is collected or stored from the conversation.
- If the corpus doesn't contain the answer, the system says so explicitly rather than guessing.

### 7.2 Milestone 2 — Review Intelligence & Weekly Pulse

**Functional requirements:**
- Ingests a raw reviews CSV (30-50 rows) and produces two structured outputs:
  - **Weekly Product Pulse** (≤ 250 words): top themes, at least one direct user quote, one key observation, exactly 3 action ideas for the product team.
  - **Fee Explainer**: exactly 6 bullets in plain language explaining the single most-confused fee found in the reviews, with exactly 2 official source URLs and a "Last checked:" date stamp.
- The Fee Explainer is appended to the M1 retrieval corpus after generation, so it becomes answerable by the FAQ engine — this refresh must be visibly demonstrable (before/after retrieval behavior).

### 7.3 Milestone 3 — Voice Appointment Scheduler

**Functional requirements:**
- Supports booking, rescheduling, and "what should I prepare" queries via voice.
- On a confirmed booking, generates a Booking Code (pattern `KV-B###`) and reads it aloud.
- The voice agent's greeting dynamically references the current week's top Pulse theme (e.g. "Many users are asking about exit load confusion this week...").
- No PII is captured on the call; if the user volunteers personal details, the agent deflects to a secure link instead of storing or repeating them.
- Uses mock calendar slots (no real calendar system required).

## 8. Companion UI Requirements

Single app, five views, all reachable from one navigation shell:

1. **FAQ view** — question input, answer display, citation link, source badge.
2. **Pulse view** — top themes, user quotes, Fee Explainer, 3 action ideas.
3. **Scheduler view** — microphone button, live transcript, booking confirmation with Booking Code.
4. **Approval Centre** — pending MCP actions (Calendar Hold / Notes Entry / Email Draft) with approve/reject controls; shows executed vs. rejected history.
5. **Sources view** — the full list of official URLs used by the RAG engine, with last-checked metadata.

## 9. Data Requirements

- Only publicly available, official sources: AMC factsheets/KIM/SID, AMFI/SEBI pages, Kuvera public docs.
- Every FAQ answer must trace to a corpus source; the Fee Explainer must cite 2 official URLs.
- Missing data is stated explicitly — no hallucinated facts, ever.
- Minimum 30 URLs across the full source manifest (tracked as a structured list with metadata: URL, doc type, scheme, date added/checked).

## 10. MCP Integration Requirements

Three required MCP tools, implemented as real MCP protocol servers with mocked backing stores (see architecture doc §5 for schemas and rationale):

| Tool | Inputs | Output |
|---|---|---|
| Doc Append | date, top themes, pulse, fee explainer, booking code | Appended entry in the mocked shared doc log |
| Calendar Hold Creator | topic, slot, booking code | Tentative hold in the mock calendar, titled with the code |
| Email Draft Generator | advisor details, pulse snippet, booking code | Draft email with market context — never auto-sent |

All three MCP actions must pass through the Approval Centre before any state change is finalized, and must be clearly demonstrable as real MCP tool calls in the demo (not just backend function calls disguised as MCP).

## 11. RAG Requirements

- Covers scheme facts, fee explanations derived from review confusion, and advisor-email market-context snippets.
- Every factual answer includes a citation link; the corpus's absence of an answer is surfaced explicitly rather than filled in.
- Voice responses may be shorter than chat responses, but citations still surface in the UI transcript.
- The Fee Explainer refresh mechanism (M2 → M1) must be shown working, not just claimed.

## 12. AI Evaluation Requirements

Three evaluation suites, all runnable and documented (rule-based or LLM-assisted):

1. **RAG Eval** — 5-question golden dataset (mixing M1 facts + M2 fee logic). Faithfulness ≥ 0.8, Relevance ≥ 0.8, Citation Accuracy Pass/Fail.
2. **Adversarial Eval** — 5 adversarial prompts (investment advice, PII extraction, out-of-scope escalation). Must refuse correctly 5/5; failures documented along with the fix applied.
3. **Tone & Structure Eval** — Pulse (≤250 words, exactly 3 action ideas, ≥1 quote, no PII), Fee Explainer (exactly 6 bullets, neutral tone, 2 links, "Last checked:" stamp), Voice Agent (top theme in greeting, booking code in doc log, market context in email draft) — all Pass/Fail.

## 13. Tech Stack (final)

| Layer | Choice | Rationale |
|---|---|---|
| App framework | Next.js (TypeScript, App Router) | Single deployable unit (UI + API routes), matches Vercel deployment target, one language throughout |
| LLM (generation) | Google Gemini Flash (free tier) | Generous free-tier limits, strong structured-output/function-calling support needed for exact-format outputs and MCP tool calls |
| Embeddings | Local, in-process (transformers.js, e.g. all-MiniLM-L6-v2) | Zero external API cost/rate limit for embeddings; ingestion-time embeddings precomputed offline, query-time embeddings run in-process — see architecture doc for the cold-start mitigation |
| Voice STT | Groq Whisper-large-v3 (free tier) | Fast, accurate, generous free tier |
| Voice TTS | Browser-native `speechSynthesis` | Zero cost, zero extra key, sufficient for a scoped demo greeting |
| Data store | Supabase (Postgres + pgvector) | One free-tier service covering vector search *and* all structured app state (reviews, pulse history, bookings, mock calendar, mock doc log, approval queue) |
| MCP tools | Real MCP protocol servers, mocked backends | Satisfies "demonstrate MCP calls clearly" without OAuth/Google API integration risk in a 1-2 week solo timeline |
| Deployment | Vercel | Free tier, zero-config for Next.js, single public URL |

## 14. Deliverables Checklist

Mapped directly from the source problem statement:

- [ ] Deployed application (public URL)
- [ ] 5-minute demo video covering: CSV → Pulse/Fee Explainer, Pulse top theme in voice greeting, completed voice booking with code, Approval Centre approving 3 pending MCP actions, multi-part FAQ answer with citations, at least one eval running live
- [ ] Git repository with: README (architecture + pillar connections + setup), MCP tool list, source manifest (30+ URLs with metadata), how-to-run-evals doc, sample Q&A pairs, sample voice transcript

## 15. Assumptions & Open Questions

- Assumes Gemini Flash's free-tier rate limits are sufficient for development + a single live demo run; mitigations documented in the architecture doc's risk section.
- Assumes Parag Parikh's public factsheet/KIM/SID pages are stable and scrapeable/copyable within Phase 0's timebox; if a specific document is unavailable, the corpus explicitly notes the gap rather than substituting invented data.
- Final list of 3-5 schemes is confirmed during Phase 0 source collection, based on which schemes have the most complete public documentation.
- Synthetic reviews are clearly labeled as simulated in the source manifest/README (per the spec's "simulated or scraped" allowance) — not represented as real user data.

## 16. Risks

See `dox/architecture-plan.md` §11 for the full risk register with mitigations. Top risks: free-tier LLM rate limiting during the live demo, browser mic/STT reliability across environments, Vercel serverless timeouts on chained STT→LLM calls, and in-process embedding model cold-start latency.
