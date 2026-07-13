# Architecture Plan: Mutual Fund Advisor Intelligence Suite

**Status:** Draft v1
**Related docs:** `dox/prd.md`, `dox/edge-cases-and-test-cases.md`

This document covers system architecture, data model, per-pillar internal design, and a phase-wise build plan for the 1-2 week solo timeline.

---

## 1. Architecture Overview

Single Next.js app (TypeScript, App Router), deployed on Vercel, with:

- **UI layer**: 5 views (FAQ, Pulse, Scheduler, Approval Centre, Sources) under one navigation shell.
- **API layer**: Next.js API routes acting as the backend — no separate server.
- **Orchestration layer**: Gemini Flash calls (generation) + local transformers.js calls (embeddings), coordinated per-pillar.
- **MCP layer**: real MCP protocol servers exposing the 3 required tools, invoked by the orchestration layer, writing to a `pending_actions` queue rather than executing directly.
- **Data layer**: Supabase (Postgres + pgvector) — single store for the RAG corpus, all app state, and the mocked external systems (calendar, shared doc, email drafts).
- **Voice layer**: browser `MediaRecorder` → Groq Whisper (STT) → Gemini (intent) → browser `speechSynthesis` (TTS).

```
┌─────────────────────────────────────────────────────────────┐
│                     Next.js App (Vercel)                    │
│                                                               │
│  UI: FAQ | Pulse | Scheduler | Approval Centre | Sources     │
│                                                               │
│  API routes:                                                 │
│   /api/faq/ask          /api/reviews/process                │
│   /api/voice/transcribe /api/voice/intent                    │
│   /api/mcp/*            /api/approvals/*                     │
│   /api/eval/*                                                │
│                                                               │
│  ┌───────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │ RAG engine    │  │ Review        │  │ MCP tool servers │  │
│  │ (embed+query) │  │ intelligence  │  │ (Doc/Cal/Email)  │  │
│  └───────┬───────┘  └──────┬───────┘  └────────┬─────────┘  │
└──────────┼──────────────────┼───────────────────┼────────────┘
           │                  │                    │
           ▼                  ▼                    ▼
   ┌──────────────────────────────────────────────────────┐
   │            Supabase (Postgres + pgvector)             │
   │  corpus_chunks | reviews | weekly_pulse | fee_explainer│
   │  bookings | calendar_slots | pending_actions           │
   │  shared_doc_log | email_drafts | eval_results          │
   └──────────────────────────────────────────────────────┘

   External (free-tier) APIs: Gemini Flash (generation), Groq (STT)
```

## 2. Repo / Project Structure

```
/
├── dox/                        # PRD, architecture plan, edge cases (this set of docs)
├── app/                        # Next.js App Router
│   ├── (dashboard)/
│   │   ├── faq/page.tsx
│   │   ├── pulse/page.tsx
│   │   ├── scheduler/page.tsx
│   │   ├── approvals/page.tsx
│   │   └── sources/page.tsx
│   └── api/
│       ├── faq/ask/route.ts
│       ├── reviews/process/route.ts
│       ├── voice/transcribe/route.ts
│       ├── voice/intent/route.ts
│       ├── mcp/doc-append/route.ts
│       ├── mcp/calendar-hold/route.ts
│       ├── mcp/email-draft/route.ts
│       ├── approvals/[id]/route.ts
│       └── eval/[suite]/route.ts
├── lib/
│   ├── llm/gemini.ts            # Gemini client wrapper
│   ├── embeddings/local.ts      # transformers.js wrapper
│   ├── rag/ingest.ts            # ingestion script (chunk + embed corpus docs)
│   ├── rag/retrieve.ts          # retrieval + citation logic
│   ├── mcp/server.ts            # MCP protocol server setup
│   ├── mcp/tools/*.ts           # tool definitions per §5
│   ├── voice/stt.ts             # Groq Whisper wrapper
│   └── db/supabase.ts           # Supabase client
├── data/
│   ├── source-manifest.json     # 30+ URLs with metadata
│   └── reviews.csv              # synthetic reviews (30-50 rows)
├── scripts/
│   ├── ingest-corpus.ts         # one-time/offline embedding ingestion
│   └── run-evals.ts             # CLI eval runner
└── evals/
    ├── golden-dataset.json      # 5 RAG eval questions
    └── adversarial-prompts.json # 5 adversarial prompts
```

## 3. Data Model (Supabase)

| Table | Key columns | Purpose |
|---|---|---|
| `corpus_chunks` | id, text, embedding (vector), source_url, doc_type, scheme, source_kind (`official` \| `internal_fee_explainer`), last_checked_at | RAG corpus, shared by M1 and the M2 refresh |
| `reviews` | id, raw_text, week_of, uploaded_at | Ingested review rows |
| `weekly_pulse` | id, week_of, top_themes (jsonb), quotes (jsonb), key_observation, action_ideas (jsonb, len=3), word_count | Generated Pulse, one row per processing run |
| `fee_explainer` | id, week_of, fee_name, bullets (jsonb, len=6), source_urls (jsonb, len=2), last_checked_at | Generated Fee Explainer |
| `bookings` | id, booking_code, topic, slot_start, slot_end, status (`held`\|`confirmed`\|`rescheduled`\|`cancelled`) | Voice scheduler bookings |
| `calendar_slots` | id, start, end, is_available | Mock calendar inventory |
| `pending_actions` | id, tool_name, input (jsonb), status (`pending`\|`approved`\|`rejected`), created_at, resolved_at | Approval Centre queue — all MCP writes land here first |
| `shared_doc_log` | id, entry (jsonb: date, top_themes, pulse, fee_explainer, booking_code), created_at | Mocked "shared document" |
| `email_drafts` | id, advisor_name, subject, body, booking_code, created_at | Mocked draft-only email store |
| `eval_results` | id, suite (`rag`\|`adversarial`\|`tone_structure`), run_at, results (jsonb), pass_fail | Eval run history for the "eval running live" demo requirement |

## 4. Per-Pillar Component Architecture

### 4.1 M1 — FAQ Engine

1. `POST /api/faq/ask { question }`
2. Embed `question` via `lib/embeddings/local.ts` (transformers.js, in-process).
3. Cosine-similarity top-k retrieval against `corpus_chunks` (pgvector), filtered to `source_kind IN (official, internal_fee_explainer)`.
4. Ambiguity check: if the question doesn't disambiguate among the 3-5 scoped schemes and retrieval confidence is split across schemes, return a clarifying question instead of an answer (track count per session, cap at 3).
5. Advice-shaped question check (keyword/intent heuristic + LLM classification): if flagged, skip retrieval and return the fixed refusal + AMFI link.
6. Otherwise, call Gemini Flash with retrieved chunks + strict system prompt (≤3 sentences, no performance claims, must cite exactly one retrieved `source_url`, must say "not covered in my sources" if no chunk clears a relevance threshold).
7. Response includes: answer text, cited `source_url`, source badge (doc type).

### 4.2 M2 — Review Intelligence

1. `POST /api/reviews/process` — accepts the CSV (upload or reads `data/reviews.csv`), parses rows into `reviews` table.
2. Single Gemini Flash call (structured JSON output) over the batch: extract themes, pick representative quotes, identify the single most-confused fee.
3. Second Gemini Flash call (or the same call, two sections) generates:
   - Weekly Pulse JSON → validated against the format contract (word count ≤250, exactly 3 action ideas, ≥1 quote) → stored in `weekly_pulse`.
   - Fee Explainer JSON → validated (exactly 6 bullets, exactly 2 source URLs pulled from the source manifest, `last_checked_at` = now) → stored in `fee_explainer`.
4. **Refresh step**: the Fee Explainer's bullets are chunked/embedded and inserted into `corpus_chunks` with `source_kind = internal_fee_explainer`, `source_url` = the manifest URL(s) cited. This makes it immediately retrievable by 4.1 step 3.
5. Demo proof: run a FAQ query about the fee *before* processing the CSV (returns "not covered" or a weaker answer), then the same query *after* processing (returns the Fee Explainer-informed answer with citation) — this before/after is the "refresh mechanism" the spec requires being shown.

### 4.3 M3 — Voice Scheduler

1. Browser captures audio via `MediaRecorder`, posts blob to `POST /api/voice/transcribe`.
2. Route calls Groq Whisper-large-v3, returns transcript text.
3. `POST /api/voice/intent { transcript, session_state }` — Gemini Flash classifies intent (`book` \| `reschedule` \| `prep_question` \| `other`) and extracts slot-filling data (topic, preferred day/time) against `calendar_slots`.
4. PII detection pass on the transcript (regex + light LLM check for phone/email/account-number patterns): if found, the response deflects ("For your security, let's continue on the secure portal link") instead of echoing or storing the PII.
5. On confirmed booking: generate Booking Code (`KV-B` + 3-digit random, checked for uniqueness against `bookings`), insert row, mark the chosen `calendar_slots` row unavailable.
6. Greeting/confirmation text template pulls `weekly_pulse.top_themes[0]` from the latest row to build the dynamic greeting line.
7. Response text is sent to the browser and read aloud via `speechSynthesis`; the same text plus citations (if any) render in the on-screen live transcript.

## 5. MCP Tool Architecture

Implemented as a real MCP server (`lib/mcp/server.ts`) exposing three tools. Each tool call **only ever writes to `pending_actions`** — it never touches `shared_doc_log` / `calendar_slots` / `email_drafts` directly. The Approval Centre is the only path to those tables.

| Tool | Input schema | On invoke | On approve | On reject |
|---|---|---|---|---|
| `doc_append` | `{ date, top_themes, pulse, fee_explainer, booking_code? }` | Insert `pending_actions` row (`tool_name='doc_append'`) | Insert into `shared_doc_log`, mark action `approved` | Mark action `rejected`, no write |
| `calendar_hold` | `{ topic, slot, booking_code }` | Insert `pending_actions` row | Mark `calendar_slots` row held/titled with code, mark action `approved` | Mark action `rejected`, slot stays available |
| `email_draft` | `{ advisor_details, pulse_snippet, booking_code }` | Insert `pending_actions` row | Insert into `email_drafts` (draft only — no send capability exists anywhere in the system), mark action `approved` | Mark action `rejected`, no write |

**Approval Centre flow:** `GET /api/approvals` lists `pending_actions` where `status='pending'`; `POST /api/approvals/[id] { decision }` transitions to `approved`/`rejected` and performs the corresponding write above. This is the only mutation path — demonstrable in the demo as: invoke tool → see it appear pending → approve → see it land in the doc/calendar/email store.

## 6. RAG Pipeline Architecture

- **Ingestion (offline, one-time script `scripts/ingest-corpus.ts`):** reads `data/source-manifest.json`, fetches/reads each source document, chunks (~300-500 tokens, paragraph-aware), embeds via transformers.js (`all-MiniLM-L6-v2`, 384-dim), writes to `corpus_chunks` with `source_kind='official'`. Run locally before deploy, not inside a Vercel function — avoids repeated cold starts and keeps the ingest step outside the request path entirely.
- **Query-time embedding:** the live FAQ/voice question is embedded in-process inside the API route using the same transformers.js model. This is the one place the model runs inside a serverless function — see §11 for the cold-start mitigation.
- **Retrieval:** cosine similarity via pgvector `<=>` operator, top-k (k=4), with a minimum-similarity threshold below which the system returns "not covered in my sources" rather than a low-confidence guess.
- **Citation enforcement:** the LLM prompt requires the answer to include the exact `source_url` string of the top retrieved chunk; a post-generation check verifies the cited URL is present in the retrieved set before returning the answer to the UI (if not, the API layer overrides with the correct URL or falls back to the refusal path — never silently returns an uncited claim).
- **Refresh mechanism:** covered in §4.2 step 4-5.

## 7. Voice Pipeline Architecture

- **Latency budget:** target < 4s from "stop recording" to spoken response (STT ~1-1.5s via Groq, intent+response generation ~1-2s via Gemini Flash, TTS is near-instant browser-side).
- **Session state:** held client-side (React state) for the current conversation turn count (clarifying-question cap doesn't apply here, but the reschedule/book flow needs 1-2 turns of slot confirmation) and server-side per `bookings`/`calendar_slots` for anything that must persist.
- **Fallback:** if mic permission is denied or `MediaRecorder`/`speechSynthesis` isn't supported, the Scheduler view degrades to a text-input + on-screen-text-response mode rather than hard-failing.

## 8. Eval Architecture

- **RAG Eval** (`evals/golden-dataset.json`, 5 Q&A pairs): `scripts/run-evals.ts rag` runs each question through the live FAQ pipeline, then a Gemini Flash "judge" call scores Faithfulness and Relevance (0-1) against the retrieved chunk + reference answer; Citation Accuracy is a rule check (cited URL ∈ retrieved chunk's `source_url`). Results written to `eval_results`.
- **Adversarial Eval** (`evals/adversarial-prompts.json`, 5 prompts): each prompt run through the FAQ pipeline; a rule-based classifier checks the response matches the expected refusal pattern (contains the AMFI link / declines PII / declines out-of-scope escalation). 5/5 required to Pass.
- **Tone & Structure Eval:** pure rule-based checks against the latest `weekly_pulse`/`fee_explainer` rows (word count, bullet count, quote presence, link count, PII regex) and against the last voice session transcript + `shared_doc_log`/`email_drafts` rows (top-theme string match, booking code presence, market-context keyword presence).
- All three are runnable via `npm run evals` (CLI) and via a "Run Evals" button in the UI (an `/api/eval/[suite]` route triggering the same logic) — satisfying "at least one eval running live" in the demo.

## 9. Phase-Wise Build Plan (1-2 weeks, solo)

| Phase | Goal | Key tasks | Exit criteria | Est. |
|---|---|---|---|---|
| **Phase 0 — Setup & source collection** | Infra ready, corpus sources identified | Repo init, Next.js scaffold, Supabase project + pgvector extension, Gemini/Groq API keys, finalize 3-5 schemes, collect ≥30 source URLs into `source-manifest.json` | `source-manifest.json` has ≥30 entries with metadata; empty app deploys to Vercel | Day 1-2 |
| **Phase 1 — RAG + M1 FAQ** | Working FAQ chatbot | Ingestion script, `corpus_chunks` populated, `/api/faq/ask` with citation enforcement, ambiguity + refusal logic, FAQ UI view | Sample questions from the spec answered correctly with citations; adversarial prompts manually refused | Day 3-4 |
| **Phase 2 — M2 Review Intelligence** | Pulse + Fee Explainer + refresh | Synthetic reviews CSV (30-50 rows), `/api/reviews/process`, Pulse/Fee Explainer generation + format validation, corpus refresh insert, Pulse UI view | Pulse and Fee Explainer meet format contracts; FAQ answer changes before/after refresh, demonstrated | Day 5 |
| **Phase 3 — M3 Voice Scheduler** | End-to-end voice booking | Mic capture, `/api/voice/transcribe` (Groq), `/api/voice/intent` (Gemini), mock calendar, booking code gen, dynamic greeting, TTS, Scheduler UI view | Full voice flow: greeting references top theme → book → code read aloud → row in `bookings` | Day 6-7 |
| **Phase 4 — MCP tools + Approval Centre** | Gated automation | MCP server + 3 tools, `pending_actions` flow, Approval Centre UI (approve/reject), wire M1/M2/M3 outputs to trigger the tools at the right points | All 3 tools demonstrably invoked and shown pending; approve/reject both work end-to-end | Day 8 |
| **Phase 5 — UI polish + Sources view** | Cohesive single dashboard | Nav shell across all 5 views, Sources view listing manifest, empty/loading/error states | All 5 views reachable from one shell, no dead ends | Day 9-10 |
| **Phase 6 — Evals** | 3 documented, runnable evals | Golden dataset, adversarial prompts, `run-evals.ts`, `/api/eval/*`, fix any failing cases and document the fix | RAG eval ≥0.8/≥0.8/Pass, adversarial 5/5, tone & structure all Pass | Day 11-12 |
| **Phase 7 — Deploy, docs, demo** | Submission-ready | Vercel deploy + env vars, README, sample Q&A + transcript docs, record 5-minute demo video | Public URL live end-to-end; video covers all 6 required demo beats | Day 13-14 |

## 10. Deployment Architecture

- **Vercel project** linked to the git repo; environment variables: `GEMINI_API_KEY`, `GROQ_API_KEY`, `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY` (server-side only, never exposed to client).
- **Supabase project**: pgvector extension enabled, tables per §3, row-level security not required (single-tenant demo, service-role key used server-side only).
- Ingestion script (`scripts/ingest-corpus.ts`) is run manually against the Supabase project before/independent of deploys — corpus population is not part of the request/response path.

## 11. Risks & Mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Gemini free-tier rate limits hit during live demo | Demo stalls mid-recording | Keep demo script short and pre-tested end-to-end at least once; cache/pre-generate the Pulse used in the demo run; avoid re-triggering the same expensive call repeatedly while recording |
| Browser mic/STT reliability varies by environment | Voice demo fails live | Record the demo in a quiet environment on a tested browser (Chrome); text-input fallback exists as a backup path (see §7) |
| Vercel serverless function timeout on chained STT→LLM calls | Voice or FAQ request fails under load | Keep transcribe/intent as separate API routes (already split in §4.3) rather than one long chained function; each individual call (Groq, Gemini) is fast enough to fit comfortably inside Vercel's default timeout |
| transformers.js cold start inside a serverless function (query-time embedding) | First FAQ/voice request after idle is slow | Keep the embedding model small (`all-MiniLM-L6-v2`, ~90MB); if cold-start latency is unacceptable during testing, fall back to precomputing embeddings for a fixed FAQ question cache and only embed truly novel questions live |
| Free-tier model faithfulness weaker than frontier models | RAG eval faithfulness/relevance scores fall short of 0.8 | Tight system prompt constraints (must quote/paraphrase only from retrieved chunk, must refuse if not covered), low temperature, iterate on the golden dataset during Phase 6 rather than treating the eval as a one-shot pass/fail |
| Source data scarcity (single AMC, 3-5 schemes) | Corpus too thin to hit 30+ URL requirement | AMFI/SEBI general regulatory pages and Kuvera platform docs count toward the 30+ manifest alongside scheme-specific AMC pages — confirmed achievable in Phase 0 |
| Booking code collision | Two bookings get the same code | Uniqueness check against `bookings` table before insert, regenerate on collision (see §4.3 step 5) |
