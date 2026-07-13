# Phase 0: Setup & Source Manifest — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Stand up the Next.js project skeleton, shared type definitions, Supabase schema, thin LLM/STT client wrappers, and a validated source manifest — deployed to Vercel as an empty-but-live app.

**Architecture:** Single Next.js (TypeScript, App Router) project. All external services (Supabase, Gemini, Groq) are accessed through thin wrapper modules in `lib/` so later phases can mock them at the boundary. No UI features yet beyond a placeholder home page proving the deploy pipeline works.

**Tech Stack:** Next.js 14+ (TypeScript, App Router), Vitest (test runner), Zod (schema validation), `@supabase/supabase-js`, `@google/generative-ai` (Gemini), `groq-sdk` (Groq Whisper), `@xenova/transformers` (local embeddings), Vercel (deploy), Supabase (Postgres + pgvector).

## Global Constraints

- Tech stack is fixed: Next.js (TS, App Router) on Vercel; Gemini Flash for all generation; local transformers.js (`Xenova/all-MiniLM-L6-v2`, 384-dim) for embeddings — no external embeddings API; Groq Whisper-large-v3 for STT; browser-native `speechSynthesis` for TTS; Supabase (Postgres + pgvector) as the single data store.
- MCP tools use real MCP protocol servers with **mocked backends** — no live Google Calendar/Docs/Gmail integration anywhere in this project.
- Only publicly available, official sources go in the RAG corpus. Source manifest requires a minimum of 30 URLs.
- Scope is one AMC (Parag Parikh Mutual Fund), 3-5 schemes only.
- No hallucinated facts anywhere in the system — explicit "not covered" when data is missing.
- No PII is ever collected, stored, or echoed back by any pillar.
- Booking Code pattern: `KV-B` followed by 3 digits (e.g. `KV-B391`).
- No API key (Gemini, Groq, Supabase service role) may ever reach client-side/browser code — server-only.

---

### Task 1: Project scaffold, TypeScript config, and shared types

**Files:**
- Create: `package.json`, `tsconfig.json`, `next.config.ts`, `vitest.config.ts`
- Create: `app/layout.tsx`, `app/page.tsx`
- Create: `lib/types.ts`
- Test: `lib/types.test.ts`

**Interfaces:**
- Produces: every type in `lib/types.ts` below — every later phase imports from this file. Treat these names/shapes as frozen; do not redefine them elsewhere.

- [ ] **Step 1: Scaffold the Next.js project**

Run:
```bash
npx create-next-app@latest . --typescript --app --no-tailwind --no-eslint --src-dir=false --import-alias "@/*" --use-npm
```
When prompted, accept defaults. This creates `package.json`, `tsconfig.json`, `next.config.ts`, `app/layout.tsx`, `app/page.tsx`.

- [ ] **Step 2: Install project dependencies**

Run:
```bash
npm install @supabase/supabase-js @google/generative-ai groq-sdk @xenova/transformers zod
npm install -D vitest @vitest/coverage-v8
```

- [ ] **Step 3: Add the Vitest config**

Create `vitest.config.ts`:
```typescript
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    environment: 'node',
    include: ['**/*.test.ts', '**/*.test.tsx'],
    exclude: ['node_modules', '.next'],
  },
});
```

Add to `package.json` scripts:
```json
"scripts": {
  "dev": "next dev",
  "build": "next build",
  "start": "next start",
  "test": "vitest run",
  "test:watch": "vitest"
}
```

- [ ] **Step 4: Write the shared types file**

Create `lib/types.ts`:
```typescript
export type SourceKind = 'official' | 'internal_fee_explainer';

export interface CorpusChunk {
  id: string;
  text: string;
  embedding: number[];
  sourceUrl: string;
  docType: string;
  scheme: string | null;
  sourceKind: SourceKind;
  lastCheckedAt: string;
}

export interface RetrievedChunk extends CorpusChunk {
  similarity: number;
}

export type SourceDocType = 'factsheet' | 'kim_sid' | 'amfi_sebi' | 'kuvera_docs';

export interface SourceManifestEntry {
  url: string;
  docType: SourceDocType;
  scheme: string | null;
  addedAt: string;
  lastCheckedAt: string;
}

export type RefusalReason = 'advice' | 'out_of_scope' | 'not_covered';

export interface FaqAnswer {
  answer: string;
  citedUrl: string | null;
  sourceBadge: string | null;
  needsClarification: boolean;
  clarifyingQuestion?: string;
  refused: boolean;
  refusalReason?: RefusalReason;
}

export interface WeeklyPulse {
  id: string;
  weekOf: string;
  topThemes: string[];
  quotes: string[];
  keyObservation: string;
  actionIdeas: [string, string, string];
  wordCount: number;
  createdAt: string;
}

export interface FeeExplainer {
  id: string;
  weekOf: string;
  feeName: string;
  bullets: [string, string, string, string, string, string];
  sourceUrls: [string, string];
  lastCheckedAt: string;
  createdAt: string;
}

export interface CalendarSlot {
  id: string;
  start: string;
  end: string;
  isAvailable: boolean;
}

export type BookingStatus = 'held' | 'confirmed' | 'rescheduled' | 'cancelled';

export interface Booking {
  id: string;
  bookingCode: string;
  topic: string;
  slotStart: string;
  slotEnd: string;
  status: BookingStatus;
  createdAt: string;
}

export type McpToolName = 'doc_append' | 'calendar_hold' | 'email_draft';
export type PendingActionStatus = 'pending' | 'approved' | 'rejected';

export interface DocAppendInput {
  date: string;
  topThemes: string[];
  pulse: string;
  feeExplainer: string;
  bookingCode?: string;
}

export interface CalendarHoldInput {
  topic: string;
  slot: { start: string; end: string };
  bookingCode: string;
}

export interface EmailDraftInput {
  advisorDetails: { name: string; email: string };
  pulseSnippet: string;
  bookingCode: string;
}

export type McpToolInput = DocAppendInput | CalendarHoldInput | EmailDraftInput;

export interface PendingAction {
  id: string;
  toolName: McpToolName;
  input: McpToolInput;
  status: PendingActionStatus;
  createdAt: string;
  resolvedAt: string | null;
}

export type VoiceIntentType = 'book' | 'reschedule' | 'prep_question' | 'other';

export interface VoiceIntentResult {
  intent: VoiceIntentType;
  topic: string | null;
  preferredDay: string | null;
  preferredTimeOfDay: string | null;
  containsPii: boolean;
}

export type EvalSuite = 'rag' | 'adversarial' | 'tone_structure';

export interface EvalResult {
  id: string;
  suite: EvalSuite;
  runAt: string;
  results: Record<string, unknown>;
  passFail: boolean;
}
```

- [ ] **Step 5: Write a compile-and-shape test for the types file**

Since this file has no runtime logic, the test verifies real objects satisfy each exported interface (this is how a pure type file gets a meaningful "test" — a mismatch here fails at `tsc` compile time, not at assertion time).

Create `lib/types.test.ts`:
```typescript
import { describe, it, expect } from 'vitest';
import type {
  CorpusChunk,
  FaqAnswer,
  WeeklyPulse,
  FeeExplainer,
  PendingAction,
  VoiceIntentResult,
} from './types';

describe('shared types', () => {
  it('CorpusChunk accepts a well-formed object', () => {
    const chunk: CorpusChunk = {
      id: '1',
      text: 'Exit load is 0% after 1 year',
      embedding: [0.1, 0.2],
      sourceUrl: 'https://example.com/kim.pdf',
      docType: 'kim_sid',
      scheme: 'Flexi Cap Fund',
      sourceKind: 'official',
      lastCheckedAt: '2026-07-08',
    };
    expect(chunk.sourceKind).toBe('official');
  });

  it('FaqAnswer models a refusal correctly', () => {
    const answer: FaqAnswer = {
      answer: 'I can\'t provide investment advice.',
      citedUrl: null,
      sourceBadge: null,
      needsClarification: false,
      refused: true,
      refusalReason: 'advice',
    };
    expect(answer.refused).toBe(true);
  });

  it('WeeklyPulse enforces exactly 3 action ideas at the type level', () => {
    const pulse: WeeklyPulse = {
      id: '1',
      weekOf: '2026-07-06',
      topThemes: ['exit load confusion'],
      quotes: ['I did not expect this fee'],
      keyObservation: 'Users are confused about exit loads.',
      actionIdeas: ['Clarify fee page', 'Add FAQ entry', 'Notify support team'],
      wordCount: 120,
      createdAt: '2026-07-08',
    };
    expect(pulse.actionIdeas).toHaveLength(3);
  });

  it('FeeExplainer enforces exactly 6 bullets and 2 source URLs at the type level', () => {
    const fee: FeeExplainer = {
      id: '1',
      weekOf: '2026-07-06',
      feeName: 'Exit Load',
      bullets: ['a', 'b', 'c', 'd', 'e', 'f'],
      sourceUrls: ['https://amfiindia.com', 'https://ppfas.com'],
      lastCheckedAt: '2026-07-08',
      createdAt: '2026-07-08',
    };
    expect(fee.bullets).toHaveLength(6);
    expect(fee.sourceUrls).toHaveLength(2);
  });

  it('PendingAction models a doc_append tool call', () => {
    const action: PendingAction = {
      id: '1',
      toolName: 'doc_append',
      input: { date: '2026-07-08', topThemes: ['exit load'], pulse: 'p', feeExplainer: 'f' },
      status: 'pending',
      createdAt: '2026-07-08',
      resolvedAt: null,
    };
    expect(action.status).toBe('pending');
  });

  it('VoiceIntentResult models a booking intent', () => {
    const intent: VoiceIntentResult = {
      intent: 'book',
      topic: 'SIP mandate',
      preferredDay: 'Friday',
      preferredTimeOfDay: 'afternoon',
      containsPii: false,
    };
    expect(intent.intent).toBe('book');
  });
});
```

- [ ] **Step 6: Run the tests and the type checker**

Run:
```bash
npm test
npx tsc --noEmit
```
Expected: all 6 tests in `lib/types.test.ts` PASS; `tsc --noEmit` exits with no errors.

- [ ] **Step 7: Commit**

```bash
git init
git add .
git commit -m "chore: scaffold Next.js project with shared types"
```

---

### Task 2: Source manifest schema, validator, and data file

**Files:**
- Create: `lib/sources/manifest-schema.ts`
- Test: `lib/sources/manifest-schema.test.ts`
- Create: `data/source-manifest.json`

**Interfaces:**
- Consumes: `SourceManifestEntry`, `SourceDocType` from `lib/types.ts` (Task 1)
- Produces: `validateManifest(data: unknown): SourceManifestEntry[]` — used by the ingestion script in Phase 1 and by the Sources UI view in Phase 5.

- [ ] **Step 1: Write the failing test for the manifest schema**

Create `lib/sources/manifest-schema.test.ts`:
```typescript
import { describe, it, expect } from 'vitest';
import { validateManifest } from './manifest-schema';

function makeEntries(count: number, docType: string = 'amfi_sebi') {
  return Array.from({ length: count }, (_, i) => ({
    url: `https://example.com/doc-${i}`,
    docType,
    scheme: null,
    addedAt: '2026-07-08',
    lastCheckedAt: '2026-07-08',
  }));
}

describe('validateManifest', () => {
  it('rejects a manifest with fewer than 30 entries', () => {
    expect(() => validateManifest(makeEntries(5))).toThrow();
  });

  it('accepts a manifest with 30 or more well-formed entries', () => {
    const result = validateManifest(makeEntries(30));
    expect(result).toHaveLength(30);
  });

  it('rejects an entry with an invalid docType', () => {
    expect(() => validateManifest(makeEntries(30, 'not_a_real_type'))).toThrow();
  });

  it('rejects an entry with a malformed URL', () => {
    const entries = makeEntries(30);
    entries[0].url = 'not-a-url';
    expect(() => validateManifest(entries)).toThrow();
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npm test -- manifest-schema`
Expected: FAIL with "Cannot find module './manifest-schema'"

- [ ] **Step 3: Write the manifest schema and validator**

Create `lib/sources/manifest-schema.ts`:
```typescript
import { z } from 'zod';
import type { SourceManifestEntry } from '../types';

export const SourceManifestEntrySchema = z.object({
  url: z.string().url(),
  docType: z.enum(['factsheet', 'kim_sid', 'amfi_sebi', 'kuvera_docs']),
  scheme: z.string().nullable(),
  addedAt: z.string(),
  lastCheckedAt: z.string(),
});

export const SourceManifestSchema = z.array(SourceManifestEntrySchema).min(30);

export function validateManifest(data: unknown): SourceManifestEntry[] {
  return SourceManifestSchema.parse(data);
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `npm test -- manifest-schema`
Expected: all 4 tests PASS

- [ ] **Step 5: Research task — collect real source URLs (not a code step)**

This step produces `data/source-manifest.json`. It is a research task, not a code-writing task — do not fabricate URLs. Visit these known, real entry points and collect the actual document links you find there for the 3-5 schemes chosen in scope:

- `https://www.ppfas.com/` (Parag Parikh Mutual Fund — factsheets, KIM/SID pages for the chosen schemes)
- `https://www.amfiindia.com/` (AMFI — regulatory and fee-related public pages)
- `https://www.sebi.gov.in/` (SEBI — regulatory public pages)
- `https://kuvera.in/` (Kuvera — platform help/documentation pages)

For each scheme, prioritize collecting: the current factsheet, the KIM (Key Information Memorandum) or SID (Scheme Information Document), and the fund's website page with expense ratio / exit load / minimum SIP / lock-in / benchmark / riskometer details. Supplement with general AMFI/SEBI investor-education pages and Kuvera help-center pages until the manifest reaches at least 30 entries. If a specific document cannot be found publicly, do not invent a URL for it — simply don't add an entry for that gap (the PRD already requires the system to say "not covered" rather than hallucinate, and that starts here at the data layer).

Write the collected entries into `data/source-manifest.json` following this exact shape (illustrative structure only — replace with real collected URLs):

```json
[
  {
    "url": "https://www.ppfas.com/schemes/parag-parikh-flexi-cap-fund/factsheet.pdf",
    "docType": "factsheet",
    "scheme": "Parag Parikh Flexi Cap Fund",
    "addedAt": "2026-07-08",
    "lastCheckedAt": "2026-07-08"
  }
]
```

- [ ] **Step 6: Validate the manifest file against the schema**

Add a script to `package.json`:
```json
"scripts": {
  "validate:manifest": "tsx scripts/validate-manifest.ts"
}
```

Create `scripts/validate-manifest.ts`:
```typescript
import { readFileSync } from 'fs';
import { validateManifest } from '../lib/sources/manifest-schema';

const raw = readFileSync('data/source-manifest.json', 'utf-8');
const parsed = JSON.parse(raw);
const validated = validateManifest(parsed);
console.log(`Manifest OK: ${validated.length} entries.`);
```

Install `tsx` if not already present:
```bash
npm install -D tsx
```

Run: `npm run validate:manifest`
Expected: `Manifest OK: <N> entries.` where N ≥ 30. If it throws, fix `data/source-manifest.json` until it passes — do not loosen the schema to make bad data pass.

- [ ] **Step 7: Commit**

```bash
git add lib/sources data/source-manifest.json scripts/validate-manifest.ts package.json
git commit -m "feat: add source manifest schema, validator, and collected manifest data"
```

---

### Task 3: Supabase client wrapper and schema migration

**Files:**
- Create: `lib/db/supabase.ts`
- Test: `lib/db/supabase.test.ts`
- Create: `supabase/migrations/0001_init.sql`

**Interfaces:**
- Produces: `getSupabaseClient(): SupabaseClient` — used by every later phase that touches the database. `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY` are the two required env vars, read only server-side.

- [ ] **Step 1: Write the failing test for the client wrapper**

Create `lib/db/supabase.test.ts`:
```typescript
import { describe, it, expect, vi, beforeEach } from 'vitest';

vi.mock('@supabase/supabase-js', () => ({
  createClient: vi.fn(() => ({ from: vi.fn() })),
}));

describe('getSupabaseClient', () => {
  beforeEach(() => {
    process.env.SUPABASE_URL = 'https://example.supabase.co';
    process.env.SUPABASE_SERVICE_ROLE_KEY = 'test-key';
  });

  it('throws a clear error if SUPABASE_URL is missing', async () => {
    delete process.env.SUPABASE_URL;
    const { getSupabaseClient } = await import('./supabase');
    expect(() => getSupabaseClient()).toThrow(/SUPABASE_URL/);
  });

  it('throws a clear error if SUPABASE_SERVICE_ROLE_KEY is missing', async () => {
    delete process.env.SUPABASE_SERVICE_ROLE_KEY;
    const { getSupabaseClient } = await import('./supabase');
    expect(() => getSupabaseClient()).toThrow(/SUPABASE_SERVICE_ROLE_KEY/);
  });

  it('returns a client when both env vars are present', async () => {
    const { getSupabaseClient } = await import('./supabase');
    const client = getSupabaseClient();
    expect(client).toBeDefined();
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npm test -- supabase`
Expected: FAIL with "Cannot find module './supabase'"

- [ ] **Step 3: Write the client wrapper**

Create `lib/db/supabase.ts`:
```typescript
import { createClient, SupabaseClient } from '@supabase/supabase-js';

let cachedClient: SupabaseClient | null = null;

export function getSupabaseClient(): SupabaseClient {
  const url = process.env.SUPABASE_URL;
  const key = process.env.SUPABASE_SERVICE_ROLE_KEY;

  if (!url) {
    throw new Error('Missing required env var: SUPABASE_URL');
  }
  if (!key) {
    throw new Error('Missing required env var: SUPABASE_SERVICE_ROLE_KEY');
  }

  if (!cachedClient) {
    cachedClient = createClient(url, key);
  }
  return cachedClient;
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `npm test -- supabase`
Expected: all 3 tests PASS

- [ ] **Step 5: Write the SQL schema migration**

Create `supabase/migrations/0001_init.sql`:
```sql
create extension if not exists vector;

create table corpus_chunks (
  id uuid primary key default gen_random_uuid(),
  text text not null,
  embedding vector(384) not null,
  source_url text not null,
  doc_type text not null,
  scheme text,
  source_kind text not null check (source_kind in ('official', 'internal_fee_explainer')),
  last_checked_at timestamptz not null default now()
);

create table reviews (
  id uuid primary key default gen_random_uuid(),
  raw_text text not null,
  week_of date not null,
  uploaded_at timestamptz not null default now()
);

create table weekly_pulse (
  id uuid primary key default gen_random_uuid(),
  week_of date not null,
  top_themes jsonb not null,
  quotes jsonb not null,
  key_observation text not null,
  action_ideas jsonb not null,
  word_count integer not null,
  created_at timestamptz not null default now()
);

create table fee_explainer (
  id uuid primary key default gen_random_uuid(),
  week_of date not null,
  fee_name text not null,
  bullets jsonb not null,
  source_urls jsonb not null,
  last_checked_at timestamptz not null default now(),
  created_at timestamptz not null default now()
);

create table calendar_slots (
  id uuid primary key default gen_random_uuid(),
  start timestamptz not null,
  "end" timestamptz not null,
  is_available boolean not null default true
);

create table bookings (
  id uuid primary key default gen_random_uuid(),
  booking_code text not null unique,
  topic text not null,
  slot_start timestamptz not null,
  slot_end timestamptz not null,
  status text not null check (status in ('held', 'confirmed', 'rescheduled', 'cancelled')),
  created_at timestamptz not null default now()
);

create table pending_actions (
  id uuid primary key default gen_random_uuid(),
  tool_name text not null check (tool_name in ('doc_append', 'calendar_hold', 'email_draft')),
  input jsonb not null,
  status text not null default 'pending' check (status in ('pending', 'approved', 'rejected')),
  created_at timestamptz not null default now(),
  resolved_at timestamptz
);

create table shared_doc_log (
  id uuid primary key default gen_random_uuid(),
  entry jsonb not null,
  created_at timestamptz not null default now()
);

create table email_drafts (
  id uuid primary key default gen_random_uuid(),
  advisor_name text not null,
  advisor_email text not null,
  subject text not null,
  body text not null,
  booking_code text not null,
  created_at timestamptz not null default now()
);

create table eval_results (
  id uuid primary key default gen_random_uuid(),
  suite text not null check (suite in ('rag', 'adversarial', 'tone_structure')),
  run_at timestamptz not null default now(),
  results jsonb not null,
  pass_fail boolean not null
);
```

- [ ] **Step 6: Apply the migration**

This is a manual infra step, not a code step: open the Supabase SQL Editor for your project and run the contents of `supabase/migrations/0001_init.sql`. Confirm no errors and that all 9 tables appear under Table Editor.

- [ ] **Step 7: Commit**

```bash
git add lib/db supabase/migrations
git commit -m "feat: add Supabase client wrapper and schema migration"
```

---

### Task 4: Gemini and Groq client wrappers

**Files:**
- Create: `lib/llm/gemini.ts`
- Test: `lib/llm/gemini.test.ts`
- Create: `lib/voice/groq.ts`
- Test: `lib/voice/groq.test.ts`

**Interfaces:**
- Produces: `generateText(prompt: string): Promise<string>` from `lib/llm/gemini.ts` — consumed by Phase 1 (FAQ), Phase 2 (Pulse/Fee Explainer), Phase 3 (voice intent), Phase 4 (email draft market context).
- Produces: `transcribeAudio(audioBuffer: Buffer): Promise<string>` from `lib/voice/groq.ts` — consumed by Phase 3.

- [ ] **Step 1: Write the failing test for the Gemini wrapper**

Create `lib/llm/gemini.test.ts`:
```typescript
import { describe, it, expect, vi, beforeEach } from 'vitest';

const mockGenerateContent = vi.fn();

vi.mock('@google/generative-ai', () => ({
  GoogleGenerativeAI: vi.fn().mockImplementation(() => ({
    getGenerativeModel: () => ({ generateContent: mockGenerateContent }),
  })),
}));

describe('generateText', () => {
  beforeEach(() => {
    process.env.GEMINI_API_KEY = 'test-key';
    mockGenerateContent.mockReset();
  });

  it('throws a clear error if GEMINI_API_KEY is missing', async () => {
    delete process.env.GEMINI_API_KEY;
    const { generateText } = await import('./gemini');
    await expect(generateText('hello')).rejects.toThrow(/GEMINI_API_KEY/);
  });

  it('returns the model response text', async () => {
    mockGenerateContent.mockResolvedValue({
      response: { text: () => 'The exit load is 0% after 1 year.' },
    });
    const { generateText } = await import('./gemini');
    const result = await generateText('What is the exit load?');
    expect(result).toBe('The exit load is 0% after 1 year.');
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npm test -- gemini`
Expected: FAIL with "Cannot find module './gemini'"

- [ ] **Step 3: Write the Gemini wrapper**

Create `lib/llm/gemini.ts`:
```typescript
import { GoogleGenerativeAI } from '@google/generative-ai';

export async function generateText(prompt: string): Promise<string> {
  const apiKey = process.env.GEMINI_API_KEY;
  if (!apiKey) {
    throw new Error('Missing required env var: GEMINI_API_KEY');
  }

  const genAI = new GoogleGenerativeAI(apiKey);
  const model = genAI.getGenerativeModel({ model: 'gemini-2.0-flash' });
  const result = await model.generateContent(prompt);
  return result.response.text();
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `npm test -- gemini`
Expected: both tests PASS

- [ ] **Step 5: Write the failing test for the Groq wrapper**

Create `lib/voice/groq.test.ts`:
```typescript
import { describe, it, expect, vi, beforeEach } from 'vitest';

const mockCreate = vi.fn();

vi.mock('groq-sdk', () => ({
  default: vi.fn().mockImplementation(() => ({
    audio: { transcriptions: { create: mockCreate } },
  })),
}));

describe('transcribeAudio', () => {
  beforeEach(() => {
    process.env.GROQ_API_KEY = 'test-key';
    mockCreate.mockReset();
  });

  it('throws a clear error if GROQ_API_KEY is missing', async () => {
    delete process.env.GROQ_API_KEY;
    const { transcribeAudio } = await import('./groq');
    await expect(transcribeAudio(Buffer.from('audio'))).rejects.toThrow(/GROQ_API_KEY/);
  });

  it('returns the transcribed text', async () => {
    mockCreate.mockResolvedValue({ text: 'I want to book a call about my SIP mandate.' });
    const { transcribeAudio } = await import('./groq');
    const result = await transcribeAudio(Buffer.from('fake-audio-bytes'));
    expect(result).toBe('I want to book a call about my SIP mandate.');
  });
});
```

- [ ] **Step 6: Run test to verify it fails**

Run: `npm test -- groq`
Expected: FAIL with "Cannot find module './groq'"

- [ ] **Step 7: Write the Groq wrapper**

Create `lib/voice/groq.ts`:
```typescript
import Groq from 'groq-sdk';
import { toFile } from 'groq-sdk/uploads';

export async function transcribeAudio(audioBuffer: Buffer): Promise<string> {
  const apiKey = process.env.GROQ_API_KEY;
  if (!apiKey) {
    throw new Error('Missing required env var: GROQ_API_KEY');
  }

  const client = new Groq({ apiKey });
  const response = await client.audio.transcriptions.create({
    file: await toFile(audioBuffer, 'audio.webm'),
    model: 'whisper-large-v3',
  });
  return response.text;
}
```

- [ ] **Step 8: Run test to verify it passes**

Run: `npm test -- groq`
Expected: both tests PASS

- [ ] **Step 9: Commit**

```bash
git add lib/llm lib/voice
git commit -m "feat: add Gemini and Groq client wrappers"
```

---

### Task 5: Deploy the empty scaffold to Vercel

**Files:**
- Modify: `app/page.tsx`
- Create: `.env.example`

**Interfaces:**
- Consumes: nothing new.
- Produces: a live public URL, confirming the deploy pipeline works before any feature code is added on top of it.

- [ ] **Step 1: Write a minimal home page**

Modify `app/page.tsx`:
```tsx
export default function Home() {
  return (
    <main>
      <h1>Mutual Fund Advisor Intelligence Suite</h1>
      <p>Deployment scaffold is live.</p>
    </main>
  );
}
```

- [ ] **Step 2: Document required environment variables**

Create `.env.example`:
```
SUPABASE_URL=
SUPABASE_SERVICE_ROLE_KEY=
GEMINI_API_KEY=
GROQ_API_KEY=
```

- [ ] **Step 3: Run the full test suite and a production build locally**

Run:
```bash
npm test
npm run build
```
Expected: all tests PASS; build completes with no errors.

- [ ] **Step 4: Deploy to Vercel**

This is a manual infra step: push the repo to a git remote (GitHub), import the project into Vercel, set the four environment variables from `.env.example` in the Vercel project settings (Production + Preview), and trigger a deploy. Confirm the resulting public URL shows the "Deployment scaffold is live." page.

- [ ] **Step 5: Commit**

```bash
git add app/page.tsx .env.example
git commit -m "chore: minimal home page and env var documentation for initial deploy"
```

---

## Phase 0 Exit Criteria

- `npm test` and `npx tsc --noEmit` both pass cleanly.
- `data/source-manifest.json` validates against the schema with ≥30 real, collected entries.
- Supabase project has all 9 tables from `0001_init.sql`, with the `vector` extension enabled.
- A public Vercel URL serves the placeholder home page.
- `lib/types.ts`, `lib/db/supabase.ts`, `lib/llm/gemini.ts`, and `lib/voice/groq.ts` are in place and ready for Phase 1 to build on.
