# Phase 7: Deploy, Docs & Demo — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Finalize the live deployment, write the submission-required documentation (README, MCP tool list, source manifest summary, eval instructions, sample Q&A/transcript), and record the 5-minute demo video covering all 6 required beats.

**Architecture:** No new application code — this phase is deployment verification, documentation, and demo capture on top of Phases 0-6.

**Tech Stack:** Vercel, Supabase, existing project.

## Global Constraints

(Repeated from prior phases — every task's requirements implicitly include this section.)

- Deliverables required: deployed application link, 5-minute demo video, git repository with README + MCP tool list + source manifest (30+ URLs with metadata) + how-to-run-evals + sample Q&A pairs + sample voice transcript.
- Demo video must show: CSV → Pulse/Fee Explainer, Pulse top theme in voice greeting, completed voice booking with code, Approval Centre approving 3 pending MCP actions, multi-part FAQ answer with citations, at least one eval running live.
- Reviews CSV must be clearly documented as synthetic, not real user data.

---

### Task 1: Finalize the live deployment

**Files:**
- Modify: `.env.example` (confirm completeness — no code change expected unless a var was missed)

**Interfaces:**
- Consumes: the full application from Phases 0-6.
- Produces: a fully seeded, publicly reachable production deployment.

- [ ] **Step 1: Run the full local verification pass**

Run:
```bash
npm test
npx tsc --noEmit
npm run build
```
Expected: all tests PASS, no type errors, production build succeeds.

- [ ] **Step 2: Confirm all Vercel environment variables are set**

Manual step: in the Vercel project settings, confirm `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `GEMINI_API_KEY`, `GROQ_API_KEY` are all set for the Production environment (these are the same four documented in `.env.example` from Phase 0 Task 5).

- [ ] **Step 3: Populate the production database**

Run against the production Supabase project (not a local/test one):
```bash
npm run ingest
npm run seed:calendar
```
Expected: `corpus_chunks` populated per the ingestion log output; `calendar_slots` has 40 mock slots.

- [ ] **Step 4: Trigger a production deploy and smoke-test every view**

Manual step: push to the branch Vercel deploys from, wait for the build to finish, then visit the public URL and click through all 6 views (FAQ, Pulse, Scheduler, Approval Centre, Sources, Evals). Confirm:
- FAQ answers a scoped question with a citation.
- Pulse view processes a small CSV sample without error.
- Scheduler view requests mic permission and completes a booking.
- Approval Centre lists and resolves pending actions.
- Sources view lists 30+ manifest entries.
- Evals view can trigger and display all 3 suites.

- [ ] **Step 5: Commit any fixes found during the smoke test**

If the smoke test surfaces a bug, fix it, re-run `npm test`, and commit with a message describing the fix (e.g. `git commit -m "fix: <description of what broke in production smoke test>"`). Do not skip this step even if everything passes locally — production environment variables and the real Supabase/Gemini/Groq services are the first real end-to-end test of the whole system.

---

### Task 2: README

**Files:**
- Create: `README.md`

**Interfaces:**
- Consumes: nothing new — this documents the system built across Phases 0-6.
- Produces: the required "README (architecture + how the three pillars connect + setup steps)" deliverable.

- [ ] **Step 1: Write the README**

Create `README.md`:
```markdown
# Mutual Fund Advisor Intelligence Suite

A voice-first AI mutual fund support assistant with three connected pillars — a facts-only FAQ chatbot, weekly review intelligence, and a voice appointment scheduler — unified in one dashboard with a human-in-the-loop MCP approval layer.

**Live app:** <PASTE PRODUCTION URL HERE>
**Demo video:** <PASTE DEMO VIDEO LINK HERE>

## How the three pillars connect

1. **FAQ Chatbot (M1)** answers factual scheme questions from a RAG corpus of official Parag Parikh Mutual Fund / AMFI / SEBI / Kuvera sources, always with exactly one citation.
2. **Review Intelligence (M2)** turns a reviews CSV into a Weekly Pulse and a Fee Explainer. The Fee Explainer is embedded and appended into the *same* corpus M1 queries — so this week's most-confused fee becomes an answerable FAQ topic next time someone asks, without redeploying anything. See `dox/architecture-plan.md` §4.2 for the exact refresh mechanism.
3. **Voice Scheduler (M3)** books/reschedules advisor calls. Its greeting pulls the current week's top theme directly from M2's latest Pulse row, so the voice agent's opening line reflects what customers are confused about *this week*.
4. Whenever a voice booking is confirmed, the system automatically invokes 3 MCP tools (Doc Append, Calendar Hold, Email Draft) using the latest Pulse/Fee Explainer + the booking — all of which land in the **Approval Centre** as pending actions requiring explicit human approval before any mocked backend (shared doc log, mock calendar, draft-only email) is touched. Nothing in this system ever auto-sends an email or auto-confirms a calendar hold.

## Architecture

See `dox/architecture-plan.md` for the full system diagram, data model, and phase-wise build plan. In short: a single Next.js (TypeScript, App Router) app on Vercel, Gemini Flash for all generation, local in-process embeddings (no external embeddings API), Groq Whisper for speech-to-text, browser-native speech synthesis for voice output, and Supabase (Postgres + pgvector) as the single data store for the RAG corpus and all application state.

## Setup

1. Clone the repo and run `npm install`.
2. Create a Supabase project, enable the `vector` extension, and run every file in `supabase/migrations/` in order via the SQL Editor.
3. Copy `.env.example` to `.env.local` and fill in `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `GEMINI_API_KEY`, `GROQ_API_KEY`.
4. Populate the corpus and mock calendar:
   ```bash
   npm run ingest
   npm run seed:calendar
   ```
5. Run `npm run dev` and visit `http://localhost:3000/faq` (or any of the 5 dashboard views).

## MCP Tools

Three MCP tools are implemented via a real `@modelcontextprotocol/sdk` server (`lib/mcp/server.ts`), invoked in-process by an MCP client after every confirmed voice booking:

| Tool | Inputs | What approval does |
|---|---|---|
| `doc_append` | date, top themes, pulse summary, fee explainer summary, booking code | Appends an entry to the mocked shared document log |
| `calendar_hold` | topic, slot, booking code | Sets a hold title (the booking code) on the matching mock calendar slot |
| `email_draft` | advisor details, pulse snippet, booking code | Writes a drafted (never sent) pre-meeting email with market context |

Every tool call only ever writes to a `pending_actions` queue — see `lib/mcp/approvals.ts` for the approve/reject logic that is the *only* path to the final mocked stores.

## Source Manifest

`data/source-manifest.json` lists every official source URL used by the RAG engine (AMC factsheets/KIM/SID, AMFI/SEBI regulatory pages, Kuvera platform docs), each with a doc type, associated scheme, and last-checked date. View it live in the app's Sources tab, or validate it directly:
```bash
npm run validate:manifest
```

## Reviews Data

`data/reviews.csv` is **synthetically generated** for this capstone — it is not real user data. It simulates 30-50 reviews across 8-12 weeks surfacing exit-load confusion, SIP mandate friction, and capital gains statement difficulty, so the Review Intelligence pipeline has clear, reliable signal to work with.

## Running Evals

```bash
npm run evals            # runs all 3 suites and prints PASS/FAIL + details
npm run evals rag        # RAG eval only
npm run evals adversarial
npm run evals tone_structure
```
Or trigger any suite live from the app's Evals tab. See `dox/edge-cases-and-test-cases.md` §7 for eval-specific edge cases and `dox/prd.md` §12 for the pass/fail thresholds.

## Sample Q&A and Voice Transcript

See `data/sample-qa.md` and `data/sample-voice-transcript.md`.

## Project Docs

- `dox/prd.md` — product requirements
- `dox/architecture-plan.md` — system architecture and phase-wise build plan
- `dox/edge-cases-and-test-cases.md` — edge cases and test cases
- `dox/plans/` — the 7 phase-wise TDD implementation plans used to build this
```

- [ ] **Step 2: Fill in the two placeholder links**

Replace `<PASTE PRODUCTION URL HERE>` and `<PASTE DEMO VIDEO LINK HERE>` in `README.md` with the actual URLs once the deploy (Task 1) and demo recording (Task 4) are done.

- [ ] **Step 3: Commit**

```bash
git add README.md
git commit -m "docs: add README covering architecture, setup, MCP tools, and evals"
```

---

### Task 3: Sample Q&A pairs and sample voice transcript

**Files:**
- Create: `data/sample-qa.md`
- Create: `data/sample-voice-transcript.md`

**Interfaces:**
- Consumes: the live FAQ and Voice Scheduler pillars (Phases 1 and 3) — these docs are captured from real runs, not invented.
- Produces: the required "sample Q&A pairs and a voice transcript" deliverable.

- [ ] **Step 1: Capture real sample Q&A pairs**

Run at least these 4 questions against the live (or locally running) FAQ view and record the actual returned answers/citations:
- "What is the exit load for the ELSS fund on Kuvera?"
- "What is the minimum SIP amount for the Parag Parikh Flexi Cap Fund?"
- "How do I download my capital gains statement?"
- "What is the minimum SIP and the exit load for the ELSS fund?" (multi-part)

Create `data/sample-qa.md` with the actual captured question/answer/citation for each — do not fabricate answers here; paste what the running system actually returned:
```markdown
# Sample Q&A Pairs

## Q: What is the exit load for the ELSS fund on Kuvera?
**A:** <paste the actual returned answer>
**Source:** <paste the actual returned citedUrl>

## Q: What is the minimum SIP amount for the Parag Parikh Flexi Cap Fund?
**A:** <paste the actual returned answer>
**Source:** <paste the actual returned citedUrl>

## Q: How do I download my capital gains statement?
**A:** <paste the actual returned answer>
**Source:** <paste the actual returned citedUrl>

## Q: What is the minimum SIP and the exit load for the ELSS fund? (multi-part)
**A:** <paste the actual returned answer>
**Source:** <paste the actual returned citedUrl>
```

- [ ] **Step 2: Capture a real voice transcript**

Run a full booking flow through the Scheduler view (say something like "I want to book a call about my SIP mandate for Friday afternoon") and record the actual transcript, greeting, and confirmation text returned.

Create `data/sample-voice-transcript.md`:
```markdown
# Sample Voice Transcript

**Greeting:** <paste the actual greeting text, showing the top theme reference>
**User transcript:** <paste the actual STT transcript>
**Confirmation:** <paste the actual confirmationText, showing the Booking Code>
```

- [ ] **Step 3: Commit**

```bash
git add data/sample-qa.md data/sample-voice-transcript.md
git commit -m "docs: add sample Q&A pairs and voice transcript captured from live runs"
```

---

### Task 4: Demo video recording

**Files:**
- Create: `dox/demo-script.md`

**Interfaces:**
- Consumes: the fully deployed app (Task 1).
- Produces: the required 5-minute demo video covering all 6 beats.

- [ ] **Step 1: Write the demo recording script**

Create `dox/demo-script.md`:
```markdown
# 5-Minute Demo Script

Record against the deployed production URL. Target ~50 seconds per beat.

1. **FAQ multi-part question with citations** — Ask "What is the minimum SIP and the exit load for the ELSS fund?" in the FAQ view. Show the answer and its single citation link/source badge.
2. **Reviews CSV → Weekly Pulse + Fee Explainer** — Paste `data/reviews.csv` into the Pulse view, click Process Reviews, show the generated Pulse (themes, quote, action ideas) and Fee Explainer (6 bullets, 2 links, Last checked date).
3. **Pulse top theme in voice greeting** — Open the Scheduler view immediately after; show the greeting line referencing the same top theme just generated in beat 2.
4. **Completed voice booking with Booking Code** — Speak a booking request (e.g. "I want to book a call about my SIP mandate"), show the live transcript, and the confirmation with the `KV-B###` code read aloud.
5. **Approval Centre approving 3 pending MCP actions** — Switch to the Approval Centre, show all 3 pending actions (doc_append, calendar_hold, email_draft) that were queued automatically by the booking in beat 4, and approve each one live.
6. **At least one eval running live** — Open the Evals view and run the Tone & Structure eval (fastest of the 3, since it's pure rule-based with no LLM judge call), showing the Pass result.

Keep narration brief — the goal is to visibly demonstrate each required behavior, not explain the architecture (that's what the README and PRD are for).
```

- [ ] **Step 2: Record the demo**

Manual step: following the script above, record a single ~5 minute screen capture against the production URL. Re-run the FAQ and Pulse steps beforehand if needed to make sure the demo data (Pulse/Fee Explainer for the week) is fresh before recording beats 3-6, since beat 3 depends on beat 2 having just run.

- [ ] **Step 3: Commit the demo script and update the README link**

```bash
git add dox/demo-script.md README.md
git commit -m "docs: add demo recording script and finalize README with live links"
```

---

## Phase 7 Exit Criteria (= Overall Project Submission Readiness)

- Public Vercel URL is live and every view works end-to-end against production Supabase/Gemini/Groq.
- `README.md`, MCP tool list (in the README), `data/source-manifest.json` (30+ URLs), eval instructions, `data/sample-qa.md`, and `data/sample-voice-transcript.md` are all committed.
- A 5-minute demo video exists covering all 6 required beats from `dox/demo-script.md`.
- `npm test` and `npx tsc --noEmit` both pass cleanly on the final commit.
