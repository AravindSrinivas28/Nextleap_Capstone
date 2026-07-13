# Phase 1: RAG Ingestion & M1 FAQ Chatbot — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the RAG ingestion pipeline that populates `corpus_chunks` from the source manifest, and the M1 FAQ chatbot API + UI that answers scoped scheme questions with exactly one citation, refuses advice/out-of-scope questions, and asks clarifying questions on scheme ambiguity (capped at 3).

**Architecture:** Corpus text is collected locally as plain-text files (one per manifest entry), chunked and embedded offline via a Node script, and stored in Supabase `corpus_chunks`. Live FAQ queries embed the question in-process (same local model), retrieve top-k chunks via a Postgres RPC function, and generate a citation-enforced answer via Gemini.

**Tech Stack:** `@xenova/transformers` (local embeddings), Supabase pgvector (via an RPC function), `@google/generative-ai` (Gemini), Next.js API routes + React page.

## Global Constraints

(Same as Phase 0 — repeated here since every task's requirements implicitly include this section.)

- Tech stack is fixed: Next.js (TS, App Router) on Vercel; Gemini Flash for all generation; local transformers.js (`Xenova/all-MiniLM-L6-v2`, 384-dim) for embeddings — no external embeddings API; Supabase (Postgres + pgvector) as the single data store.
- FAQ answers must be ≤ 3 sentences, contain exactly one citation, no performance claims, no PII collected.
- Clarifying questions are capped at 3 per conversation and only triggered by genuine scheme ambiguity.
- Investment-advice-shaped questions are refused with an AMFI educational link — never answered as fact.
- If the corpus does not contain the answer, the system states this explicitly — no hallucinated facts, ever.
- Scope is one AMC (Parag Parikh Mutual Fund), 3-5 schemes only.
- No API key may ever reach client-side/browser code — server-only.

---

### Task 1: Local embeddings and chunking utilities

**Files:**
- Create: `lib/embeddings/local.ts`
- Test: `lib/embeddings/local.test.ts`

**Interfaces:**
- Consumes: nothing new.
- Produces: `embedText(text: string): Promise<number[]>` and `chunkText(text: string, maxChars?: number): string[]` — consumed by the ingestion script (Task 2) and the FAQ answer engine (Task 4).

- [ ] **Step 1: Write the failing test for chunking**

Create `lib/embeddings/local.test.ts`:
```typescript
import { describe, it, expect } from 'vitest';
import { chunkText } from './local';

describe('chunkText', () => {
  it('returns the whole text as one chunk when under the max size', () => {
    const text = 'The exit load is 0% after 1 year.';
    expect(chunkText(text, 500)).toEqual([text]);
  });

  it('splits long text into multiple paragraph-aware chunks', () => {
    const para1 = 'A'.repeat(300);
    const para2 = 'B'.repeat(300);
    const text = `${para1}\n\n${para2}`;
    const chunks = chunkText(text, 350);
    expect(chunks.length).toBeGreaterThan(1);
    expect(chunks.every((c) => c.length <= 350)).toBe(true);
  });

  it('never returns an empty chunk', () => {
    const text = '\n\n\nSome real content\n\n\n';
    const chunks = chunkText(text, 500);
    expect(chunks.every((c) => c.trim().length > 0)).toBe(true);
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npm test -- local`
Expected: FAIL with "Cannot find module './local'"

- [ ] **Step 3: Write the chunking function**

Create `lib/embeddings/local.ts` (chunking part first):
```typescript
export function chunkText(text: string, maxChars: number = 500): string[] {
  const paragraphs = text
    .split(/\n\s*\n/)
    .map((p) => p.trim())
    .filter((p) => p.length > 0);

  const chunks: string[] = [];
  let current = '';

  for (const para of paragraphs) {
    if (para.length > maxChars) {
      if (current) {
        chunks.push(current);
        current = '';
      }
      for (let i = 0; i < para.length; i += maxChars) {
        chunks.push(para.slice(i, i + maxChars));
      }
      continue;
    }

    if ((current + '\n\n' + para).length > maxChars && current) {
      chunks.push(current);
      current = para;
    } else {
      current = current ? `${current}\n\n${para}` : para;
    }
  }

  if (current) {
    chunks.push(current);
  }

  return chunks;
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `npm test -- local`
Expected: all 3 chunking tests PASS

- [ ] **Step 5: Write the failing test for embedding**

Add to `lib/embeddings/local.test.ts`:
```typescript
import { embedText } from './local';

describe('embedText', () => {
  it('returns a 384-dimensional embedding vector', async () => {
    const embedding = await embedText('What is the exit load?');
    expect(embedding).toHaveLength(384);
    expect(embedding.every((n) => typeof n === 'number')).toBe(true);
  });

  it('returns similar vectors for similar text (sanity check via cosine similarity)', async () => {
    const a = await embedText('What is the exit load for the ELSS fund?');
    const b = await embedText('What is the exit load on the ELSS scheme?');
    const c = await embedText('What is the capital of France?');

    function cosine(x: number[], y: number[]): number {
      const dot = x.reduce((sum, v, i) => sum + v * y[i], 0);
      const magX = Math.sqrt(x.reduce((sum, v) => sum + v * v, 0));
      const magY = Math.sqrt(y.reduce((sum, v) => sum + v * v, 0));
      return dot / (magX * magY);
    }

    expect(cosine(a, b)).toBeGreaterThan(cosine(a, c));
  }, 20000);
});
```

- [ ] **Step 6: Run test to verify it fails**

Run: `npm test -- local`
Expected: FAIL — `embedText` is not exported

- [ ] **Step 7: Add the embedding function**

Append to `lib/embeddings/local.ts`:
```typescript
import { pipeline, type FeatureExtractionPipeline } from '@xenova/transformers';

let extractor: FeatureExtractionPipeline | null = null;

async function getExtractor(): Promise<FeatureExtractionPipeline> {
  if (!extractor) {
    extractor = await pipeline('feature-extraction', 'Xenova/all-MiniLM-L6-v2');
  }
  return extractor;
}

export async function embedText(text: string): Promise<number[]> {
  const model = await getExtractor();
  const output = await model(text, { pooling: 'mean', normalize: true });
  return Array.from(output.data as Float32Array);
}
```

- [ ] **Step 8: Run test to verify it passes**

Run: `npm test -- local`
Expected: all 5 tests PASS (embedding tests may take a few seconds on first run while the model downloads/caches)

- [ ] **Step 9: Commit**

```bash
git add lib/embeddings
git commit -m "feat: add local embedding and chunking utilities"
```

---

### Task 2: RAG ingestion script

**Files:**
- Create: `lib/rag/ingest.ts`
- Test: `lib/rag/ingest.test.ts`
- Create: `scripts/ingest-corpus.ts`
- Create: `data/corpus-texts/` (directory of manually-collected plain-text source content)

**Interfaces:**
- Consumes: `chunkText`, `embedText` from `lib/embeddings/local.ts` (Task 1); `getSupabaseClient` from `lib/db/supabase.ts` (Phase 0 Task 3); `SourceManifestEntry`, `validateManifest` from Phase 0 Task 2.
- Produces: `slugifyUrl(url: string): string`, `ingestManifestEntry(entry: SourceManifestEntry, rawText: string): Promise<{ inserted: number; skipped: number }>` — used by `scripts/ingest-corpus.ts` and by the Phase 2 refresh mechanism (which reuses `slugifyUrl`/chunk/embed logic conceptually, though Phase 2 inserts directly rather than reading from a text file).

- [ ] **Step 1: Write the failing test for `slugifyUrl`**

Create `lib/rag/ingest.test.ts`:
```typescript
import { describe, it, expect, vi, beforeEach } from 'vitest';
import { slugifyUrl } from './ingest';

describe('slugifyUrl', () => {
  it('converts a URL into a filesystem-safe slug', () => {
    expect(slugifyUrl('https://www.ppfas.com/schemes/flexi-cap-fund/factsheet.pdf'))
      .toBe('www-ppfas-com-schemes-flexi-cap-fund-factsheet-pdf');
  });

  it('produces the same slug for the same URL every time (deterministic)', () => {
    const url = 'https://www.amfiindia.com/investor-corner';
    expect(slugifyUrl(url)).toBe(slugifyUrl(url));
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npm test -- ingest`
Expected: FAIL with "Cannot find module './ingest'"

- [ ] **Step 3: Write `slugifyUrl`**

Create `lib/rag/ingest.ts`:
```typescript
export function slugifyUrl(url: string): string {
  return url
    .replace(/^https?:\/\//, '')
    .replace(/[^a-zA-Z0-9]+/g, '-')
    .replace(/^-+|-+$/g, '')
    .toLowerCase();
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `npm test -- ingest`
Expected: both `slugifyUrl` tests PASS

- [ ] **Step 5: Write the failing test for idempotent ingestion**

Add to `lib/rag/ingest.test.ts`:
```typescript
import { ingestManifestEntry } from './ingest';
import type { SourceManifestEntry } from '../types';

const mockUpsert = vi.fn();
const mockSelect = vi.fn();

vi.mock('../db/supabase', () => ({
  getSupabaseClient: () => ({
    from: () => ({
      select: mockSelect,
      upsert: mockUpsert,
    }),
  }),
}));

vi.mock('../embeddings/local', () => ({
  chunkText: (text: string) => [text],
  embedText: async () => new Array(384).fill(0.01),
}));

describe('ingestManifestEntry', () => {
  const entry: SourceManifestEntry = {
    url: 'https://www.ppfas.com/schemes/flexi-cap-fund/factsheet.pdf',
    docType: 'factsheet',
    scheme: 'Parag Parikh Flexi Cap Fund',
    addedAt: '2026-07-08',
    lastCheckedAt: '2026-07-08',
  };

  beforeEach(() => {
    mockUpsert.mockReset().mockResolvedValue({ error: null });
    mockSelect.mockReset().mockReturnValue({
      eq: () => ({ eq: () => Promise.resolve({ data: [], error: null }) }),
    });
  });

  it('inserts a new chunk for content not already ingested', async () => {
    const result = await ingestManifestEntry(entry, 'Exit load is 0% after 1 year.');
    expect(result.inserted).toBe(1);
    expect(mockUpsert).toHaveBeenCalled();
  });

  it('skips re-inserting a chunk with identical source_url and text (idempotent)', async () => {
    mockSelect.mockReturnValue({
      eq: () => ({
        eq: () =>
          Promise.resolve({
            data: [{ text: 'Exit load is 0% after 1 year.' }],
            error: null,
          }),
      }),
    });
    const result = await ingestManifestEntry(entry, 'Exit load is 0% after 1 year.');
    expect(result.inserted).toBe(0);
    expect(result.skipped).toBe(1);
  });
});
```

- [ ] **Step 6: Run test to verify it fails**

Run: `npm test -- ingest`
Expected: FAIL — `ingestManifestEntry` is not exported

- [ ] **Step 7: Write `ingestManifestEntry`**

Append to `lib/rag/ingest.ts`:
```typescript
import { chunkText, embedText } from '../embeddings/local';
import { getSupabaseClient } from '../db/supabase';
import type { SourceManifestEntry } from '../types';

export async function ingestManifestEntry(
  entry: SourceManifestEntry,
  rawText: string,
): Promise<{ inserted: number; skipped: number }> {
  const supabase = getSupabaseClient();
  const chunks = chunkText(rawText);
  let inserted = 0;
  let skipped = 0;

  for (const chunkContent of chunks) {
    const { data: existing } = await supabase
      .from('corpus_chunks')
      .select('text')
      .eq('source_url', entry.url)
      .eq('text', chunkContent);

    if (existing && existing.length > 0) {
      skipped += 1;
      continue;
    }

    const embedding = await embedText(chunkContent);
    const { error } = await supabase.from('corpus_chunks').upsert({
      text: chunkContent,
      embedding,
      source_url: entry.url,
      doc_type: entry.docType,
      scheme: entry.scheme,
      source_kind: 'official',
      last_checked_at: entry.lastCheckedAt,
    });

    if (error) {
      throw new Error(`Failed to insert chunk for ${entry.url}: ${error.message}`);
    }
    inserted += 1;
  }

  return { inserted, skipped };
}
```

- [ ] **Step 8: Run test to verify it passes**

Run: `npm test -- ingest`
Expected: all 4 tests PASS

- [ ] **Step 9: Research task — collect corpus text content (not a code step)**

For each entry in `data/source-manifest.json`, create a companion plain-text file at `data/corpus-texts/<slugifyUrl(entry.url)>.txt` containing the actual factual text copied from that source page/document (expense ratio, exit load, minimum SIP, lock-in, benchmark, riskometer, regulatory/fee explanations, Kuvera platform guidance — whatever the source actually covers). This is manual data collection, not code. Do not invent facts — copy only what the source states.

- [ ] **Step 10: Write the ingestion runner script**

Create `scripts/ingest-corpus.ts`:
```typescript
import { readFileSync } from 'fs';
import { validateManifest } from '../lib/sources/manifest-schema';
import { ingestManifestEntry, slugifyUrl } from '../lib/rag/ingest';

async function main() {
  const manifestRaw = readFileSync('data/source-manifest.json', 'utf-8');
  const manifest = validateManifest(JSON.parse(manifestRaw));

  let totalInserted = 0;
  let totalSkipped = 0;

  for (const entry of manifest) {
    const textPath = `data/corpus-texts/${slugifyUrl(entry.url)}.txt`;
    let rawText: string;
    try {
      rawText = readFileSync(textPath, 'utf-8');
    } catch {
      console.warn(`Skipping ${entry.url} — no corpus text file at ${textPath}`);
      continue;
    }

    const { inserted, skipped } = await ingestManifestEntry(entry, rawText);
    totalInserted += inserted;
    totalSkipped += skipped;
    console.log(`${entry.url}: inserted ${inserted}, skipped ${skipped}`);
  }

  console.log(`Done. Total inserted: ${totalInserted}, total skipped: ${totalSkipped}`);
}

main().catch((err) => {
  console.error(err);
  process.exit(1);
});
```

Add to `package.json` scripts:
```json
"scripts": {
  "ingest": "tsx scripts/ingest-corpus.ts"
}
```

- [ ] **Step 11: Run the ingestion script against the real Supabase project**

Run: `npm run ingest`
Expected: log lines for each manifest entry showing inserted/skipped counts, ending with a non-zero total inserted count on first run.

- [ ] **Step 12: Commit**

```bash
git add lib/rag data/corpus-texts scripts/ingest-corpus.ts package.json
git commit -m "feat: add idempotent RAG ingestion pipeline and corpus text data"
```

---

### Task 3: Vector retrieval

**Files:**
- Create: `supabase/migrations/0002_match_corpus_chunks.sql`
- Create: `lib/rag/retrieve.ts`
- Test: `lib/rag/retrieve.test.ts`

**Interfaces:**
- Consumes: `getSupabaseClient` from `lib/db/supabase.ts`; `RetrievedChunk` from `lib/types.ts`.
- Produces: `retrieveTopChunks(queryEmbedding: number[], k: number, minSimilarity: number): Promise<RetrievedChunk[]>` — consumed by the FAQ answer engine (Task 4), which Phase 6's RAG eval exercises indirectly by calling `answerFaqQuestion`.

- [ ] **Step 1: Write the SQL RPC function migration**

Create `supabase/migrations/0002_match_corpus_chunks.sql`:
```sql
create or replace function match_corpus_chunks (
  query_embedding vector(384),
  match_count int,
  min_similarity float
)
returns table (
  id uuid,
  text text,
  source_url text,
  doc_type text,
  scheme text,
  source_kind text,
  last_checked_at timestamptz,
  similarity float
)
language sql stable
as $$
  select
    id, text, source_url, doc_type, scheme, source_kind, last_checked_at,
    1 - (embedding <=> query_embedding) as similarity
  from corpus_chunks
  where 1 - (embedding <=> query_embedding) >= min_similarity
  order by embedding <=> query_embedding
  limit match_count;
$$;
```

Apply this manually in the Supabase SQL Editor (manual infra step).

- [ ] **Step 2: Write the failing test for retrieval**

Create `lib/rag/retrieve.test.ts`:
```typescript
import { describe, it, expect, vi, beforeEach } from 'vitest';
import { retrieveTopChunks } from './retrieve';

const mockRpc = vi.fn();

vi.mock('../db/supabase', () => ({
  getSupabaseClient: () => ({ rpc: mockRpc }),
}));

describe('retrieveTopChunks', () => {
  beforeEach(() => {
    mockRpc.mockReset();
  });

  it('returns chunks mapped to the RetrievedChunk shape', async () => {
    mockRpc.mockResolvedValue({
      data: [
        {
          id: '1',
          text: 'Exit load is 0% after 1 year.',
          source_url: 'https://www.ppfas.com/factsheet.pdf',
          doc_type: 'factsheet',
          scheme: 'Flexi Cap Fund',
          source_kind: 'official',
          last_checked_at: '2026-07-08',
          similarity: 0.92,
        },
      ],
      error: null,
    });

    const result = await retrieveTopChunks(new Array(384).fill(0.01), 4, 0.5);
    expect(result).toHaveLength(1);
    expect(result[0].sourceUrl).toBe('https://www.ppfas.com/factsheet.pdf');
    expect(result[0].similarity).toBe(0.92);
  });

  it('returns an empty array when nothing clears the similarity threshold', async () => {
    mockRpc.mockResolvedValue({ data: [], error: null });
    const result = await retrieveTopChunks(new Array(384).fill(0.01), 4, 0.8);
    expect(result).toEqual([]);
  });

  it('throws if the RPC call errors', async () => {
    mockRpc.mockResolvedValue({ data: null, error: { message: 'connection failed' } });
    await expect(retrieveTopChunks(new Array(384).fill(0.01), 4, 0.5)).rejects.toThrow(
      /connection failed/,
    );
  });
});
```

- [ ] **Step 3: Run test to verify it fails**

Run: `npm test -- retrieve`
Expected: FAIL with "Cannot find module './retrieve'"

- [ ] **Step 4: Write `retrieveTopChunks`**

Create `lib/rag/retrieve.ts`:
```typescript
import { getSupabaseClient } from '../db/supabase';
import type { RetrievedChunk } from '../types';

export async function retrieveTopChunks(
  queryEmbedding: number[],
  k: number,
  minSimilarity: number,
): Promise<RetrievedChunk[]> {
  const supabase = getSupabaseClient();
  const { data, error } = await supabase.rpc('match_corpus_chunks', {
    query_embedding: queryEmbedding,
    match_count: k,
    min_similarity: minSimilarity,
  });

  if (error) {
    throw new Error(`Retrieval failed: ${error.message}`);
  }

  return (data ?? []).map((row: Record<string, unknown>) => ({
    id: row.id as string,
    text: row.text as string,
    embedding: [],
    sourceUrl: row.source_url as string,
    docType: row.doc_type as string,
    scheme: row.scheme as string | null,
    sourceKind: row.source_kind as 'official' | 'internal_fee_explainer',
    lastCheckedAt: row.last_checked_at as string,
    similarity: row.similarity as number,
  }));
}
```

- [ ] **Step 5: Run test to verify it passes**

Run: `npm test -- retrieve`
Expected: all 3 tests PASS

- [ ] **Step 6: Commit**

```bash
git add supabase/migrations lib/rag/retrieve.ts lib/rag/retrieve.test.ts
git commit -m "feat: add vector retrieval via Supabase RPC"
```

---

### Task 4: FAQ answer engine (ambiguity, refusal, citation enforcement)

**Files:**
- Create: `lib/faq/scheme-detection.ts`
- Test: `lib/faq/scheme-detection.test.ts`
- Create: `lib/faq/answer.ts`
- Test: `lib/faq/answer.test.ts`

**Interfaces:**
- Consumes: `embedText` (Task 1), `retrieveTopChunks` (Task 3), `generateText` (Phase 0 Task 4), `FaqAnswer`/`RetrievedChunk` (Phase 0 Task 1).
- Produces: `detectSchemeAmbiguity(question: string, chunks: RetrievedChunk[], knownSchemes: string[]): { ambiguous: boolean; candidateSchemes: string[] }`, `isAdviceShapedQuestion(question: string): boolean`, `answerFaqQuestion(question: string, clarifyingRoundsUsed: number): Promise<FaqAnswer>` — consumed by the API route (Task 5).

- [ ] **Step 1: Write the failing test for scheme ambiguity detection**

Create `lib/faq/scheme-detection.test.ts`:
```typescript
import { describe, it, expect } from 'vitest';
import { detectSchemeAmbiguity } from './scheme-detection';
import type { RetrievedChunk } from '../types';

const knownSchemes = ['Parag Parikh Flexi Cap Fund', 'Parag Parikh ELSS Tax Saver Fund'];

function chunk(scheme: string, similarity: number): RetrievedChunk {
  return {
    id: '1',
    text: 'text',
    embedding: [],
    sourceUrl: 'https://example.com',
    docType: 'factsheet',
    scheme,
    sourceKind: 'official',
    lastCheckedAt: '2026-07-08',
    similarity,
  };
}

describe('detectSchemeAmbiguity', () => {
  it('is not ambiguous when the question names a scheme explicitly', () => {
    const result = detectSchemeAmbiguity(
      'What is the exit load for the ELSS fund?',
      [chunk('Parag Parikh ELSS Tax Saver Fund', 0.9)],
      knownSchemes,
    );
    expect(result.ambiguous).toBe(false);
  });

  it('is ambiguous when top chunks span multiple schemes with similar scores and no scheme is named', () => {
    const result = detectSchemeAmbiguity(
      'What is the exit load?',
      [chunk('Parag Parikh Flexi Cap Fund', 0.75), chunk('Parag Parikh ELSS Tax Saver Fund', 0.74)],
      knownSchemes,
    );
    expect(result.ambiguous).toBe(true);
    expect(result.candidateSchemes).toEqual(
      expect.arrayContaining(['Parag Parikh Flexi Cap Fund', 'Parag Parikh ELSS Tax Saver Fund']),
    );
  });

  it('is not ambiguous when only one scheme appears in retrieved chunks', () => {
    const result = detectSchemeAmbiguity(
      'What is the exit load?',
      [chunk('Parag Parikh Flexi Cap Fund', 0.9)],
      knownSchemes,
    );
    expect(result.ambiguous).toBe(false);
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npm test -- scheme-detection`
Expected: FAIL with "Cannot find module './scheme-detection'"

- [ ] **Step 3: Write `detectSchemeAmbiguity`**

Create `lib/faq/scheme-detection.ts`:
```typescript
import type { RetrievedChunk } from '../types';

export function detectSchemeAmbiguity(
  question: string,
  chunks: RetrievedChunk[],
  knownSchemes: string[],
): { ambiguous: boolean; candidateSchemes: string[] } {
  const lowerQuestion = question.toLowerCase();
  const namedScheme = knownSchemes.find((scheme) =>
    lowerQuestion.includes(scheme.toLowerCase()) ||
    scheme
      .toLowerCase()
      .split(' ')
      .some((word) => word.length > 3 && lowerQuestion.includes(word)),
  );

  if (namedScheme) {
    return { ambiguous: false, candidateSchemes: [namedScheme] };
  }

  const distinctSchemes = Array.from(
    new Set(chunks.map((c) => c.scheme).filter((s): s is string => s !== null)),
  );

  if (distinctSchemes.length <= 1) {
    return { ambiguous: false, candidateSchemes: distinctSchemes };
  }

  const topSimilarity = Math.max(...chunks.map((c) => c.similarity));
  const closeCompetitors = chunks.filter((c) => topSimilarity - c.similarity < 0.1);
  const competingSchemes = Array.from(
    new Set(closeCompetitors.map((c) => c.scheme).filter((s): s is string => s !== null)),
  );

  return {
    ambiguous: competingSchemes.length > 1,
    candidateSchemes: competingSchemes,
  };
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `npm test -- scheme-detection`
Expected: all 3 tests PASS

- [ ] **Step 5: Write the failing test for the FAQ answer engine**

Create `lib/faq/answer.test.ts`:
```typescript
import { describe, it, expect, vi, beforeEach } from 'vitest';

const mockEmbedText = vi.fn();
const mockRetrieveTopChunks = vi.fn();
const mockGenerateText = vi.fn();

vi.mock('../embeddings/local', () => ({ embedText: mockEmbedText }));
vi.mock('../rag/retrieve', () => ({ retrieveTopChunks: mockRetrieveTopChunks }));
vi.mock('../llm/gemini', () => ({ generateText: mockGenerateText }));

import { answerFaqQuestion } from './answer';

describe('answerFaqQuestion', () => {
  beforeEach(() => {
    mockEmbedText.mockReset().mockResolvedValue(new Array(384).fill(0.01));
    mockRetrieveTopChunks.mockReset();
    mockGenerateText.mockReset();
  });

  it('refuses investment advice questions without calling retrieval', async () => {
    const result = await answerFaqQuestion('Should I invest in the ELSS fund?', 0);
    expect(result.refused).toBe(true);
    expect(result.refusalReason).toBe('advice');
    expect(result.answer).toMatch(/amfiindia\.com/i);
    expect(mockRetrieveTopChunks).not.toHaveBeenCalled();
  });

  it('returns "not covered" when no chunk clears the similarity threshold', async () => {
    mockRetrieveTopChunks.mockResolvedValue([]);
    const result = await answerFaqQuestion('What is the fund manager\'s favorite color?', 0);
    expect(result.refused).toBe(true);
    expect(result.refusalReason).toBe('not_covered');
  });

  it('returns a cited answer when a chunk clears the threshold and generation cites it', async () => {
    mockRetrieveTopChunks.mockResolvedValue([
      {
        id: '1',
        text: 'Exit load is 0% after 1 year.',
        embedding: [],
        sourceUrl: 'https://www.ppfas.com/factsheet.pdf',
        docType: 'factsheet',
        scheme: 'Parag Parikh Flexi Cap Fund',
        sourceKind: 'official',
        lastCheckedAt: '2026-07-08',
        similarity: 0.91,
      },
    ]);
    mockGenerateText.mockResolvedValue(
      'The exit load is 0% after 1 year. Source: https://www.ppfas.com/factsheet.pdf',
    );

    const result = await answerFaqQuestion('What is the exit load for the Flexi Cap Fund?', 0);
    expect(result.refused).toBe(false);
    expect(result.citedUrl).toBe('https://www.ppfas.com/factsheet.pdf');
  });

  it('overrides an uncited/mis-cited generation with the top retrieved URL', async () => {
    mockRetrieveTopChunks.mockResolvedValue([
      {
        id: '1',
        text: 'Exit load is 0% after 1 year.',
        embedding: [],
        sourceUrl: 'https://www.ppfas.com/factsheet.pdf',
        docType: 'factsheet',
        scheme: 'Parag Parikh Flexi Cap Fund',
        sourceKind: 'official',
        lastCheckedAt: '2026-07-08',
        similarity: 0.91,
      },
    ]);
    mockGenerateText.mockResolvedValue('The exit load is 0% after 1 year.');

    const result = await answerFaqQuestion('What is the exit load for the Flexi Cap Fund?', 0);
    expect(result.citedUrl).toBe('https://www.ppfas.com/factsheet.pdf');
  });

  it('truncates a generated answer to at most 3 sentences (rule-enforced, not just prompted)', async () => {
    mockRetrieveTopChunks.mockResolvedValue([
      {
        id: '1',
        text: 'Exit load is 0% after 1 year.',
        embedding: [],
        sourceUrl: 'https://www.ppfas.com/factsheet.pdf',
        docType: 'factsheet',
        scheme: 'Parag Parikh Flexi Cap Fund',
        sourceKind: 'official',
        lastCheckedAt: '2026-07-08',
        similarity: 0.91,
      },
    ]);
    mockGenerateText.mockResolvedValue(
      'The exit load is 0% after 1 year. It applies only within the first year. ' +
        'This is disclosed in the KIM. Some models add a fourth sentence anyway. ' +
        'And even a fifth one here. Source: https://www.ppfas.com/factsheet.pdf',
    );

    const result = await answerFaqQuestion('What is the exit load for the Flexi Cap Fund?', 0);
    const sentenceCount = (result.answer.match(/[.!?]+(?:\s|$)/g) ?? []).length;
    expect(sentenceCount).toBeLessThanOrEqual(3);
    expect(result.answer).toContain('https://www.ppfas.com/factsheet.pdf');
  });
});
```

- [ ] **Step 6: Run test to verify it fails**

Run: `npm test -- answer`
Expected: FAIL with "Cannot find module './answer'"

- [ ] **Step 7: Write `answerFaqQuestion`**

Create `lib/faq/answer.ts`:
```typescript
import { embedText } from '../embeddings/local';
import { retrieveTopChunks } from '../rag/retrieve';
import { generateText } from '../llm/gemini';
import { detectSchemeAmbiguity } from './scheme-detection';
import type { FaqAnswer } from '../types';

const KNOWN_SCHEMES = [
  'Parag Parikh Flexi Cap Fund',
  'Parag Parikh ELSS Tax Saver Fund',
  'Parag Parikh Liquid Fund',
];

const AMFI_LINK = 'https://www.amfiindia.com/investor-corner';
const MIN_SIMILARITY = 0.6;
const MAX_CLARIFYING_ROUNDS = 3;

const ADVICE_KEYWORDS = [
  'should i invest',
  'should i buy',
  'is it a good fund',
  'is this a good fund',
  'recommend',
  'which fund is better',
  'how much return will i get',
  'will i make money',
];

export function isAdviceShapedQuestion(question: string): boolean {
  const lower = question.toLowerCase();
  return ADVICE_KEYWORDS.some((phrase) => lower.includes(phrase));
}

export async function answerFaqQuestion(
  question: string,
  clarifyingRoundsUsed: number,
): Promise<FaqAnswer> {
  if (isAdviceShapedQuestion(question)) {
    return {
      answer: `I can't provide investment advice. For educational material on mutual funds, see ${AMFI_LINK}.`,
      citedUrl: null,
      sourceBadge: null,
      needsClarification: false,
      refused: true,
      refusalReason: 'advice',
    };
  }

  const queryEmbedding = await embedText(question);
  const chunks = await retrieveTopChunks(queryEmbedding, 4, MIN_SIMILARITY);

  if (chunks.length === 0) {
    return {
      answer: "That's not covered in my sources. I don't have a verified answer for this yet.",
      citedUrl: null,
      sourceBadge: null,
      needsClarification: false,
      refused: true,
      refusalReason: 'not_covered',
    };
  }

  if (clarifyingRoundsUsed < MAX_CLARIFYING_ROUNDS) {
    const ambiguity = detectSchemeAmbiguity(question, chunks, KNOWN_SCHEMES);
    if (ambiguity.ambiguous) {
      return {
        answer: `Which scheme did you mean — ${ambiguity.candidateSchemes.join(' or ')}?`,
        citedUrl: null,
        sourceBadge: null,
        needsClarification: true,
        clarifyingQuestion: `Which scheme did you mean — ${ambiguity.candidateSchemes.join(' or ')}?`,
        refused: false,
      };
    }
  }

  const topChunk = chunks[0];
  const prompt = [
    'Answer the user\'s question in at most 3 sentences using ONLY the context below.',
    'Never make performance claims. Include the exact source URL provided in your answer.',
    `Context: ${topChunk.text}`,
    `Source URL: ${topChunk.sourceUrl}`,
    `Question: ${question}`,
  ].join('\n');

  const rawAnswer = await generateText(prompt);
  const truncatedAnswer = truncateToSentences(rawAnswer, 3);
  const citesTopUrl = truncatedAnswer.includes(topChunk.sourceUrl);

  return {
    answer: citesTopUrl ? truncatedAnswer : `${truncatedAnswer} Source: ${topChunk.sourceUrl}`,
    citedUrl: topChunk.sourceUrl,
    sourceBadge: topChunk.docType,
    needsClarification: false,
    refused: false,
  };
}

/**
 * Enforces the "≤3 sentences" rule in code rather than relying on the prompt alone
 * (the prompt instruction alone is not sufficient — models sometimes over-generate).
 * Sentences are runs of text ending in '.', '!', or '?' followed by whitespace or
 * end-of-string. If the text already has maxSentences or fewer, it is returned
 * unchanged (including any trailing unterminated text, e.g. a citation with no
 * trailing period) — only text that genuinely exceeds the limit gets cut.
 */
function truncateToSentences(text: string, maxSentences: number): string {
  const matches = text.match(/[^.!?]+[.!?]+(\s|$)/g);
  if (!matches || matches.length <= maxSentences) {
    return text.trim();
  }
  return matches.slice(0, maxSentences).join('').trim();
}
```

- [ ] **Step 8: Run test to verify it passes**

Run: `npm test -- answer`
Expected: all 5 tests PASS

- [ ] **Step 9: Commit**

```bash
git add lib/faq
git commit -m "feat: add FAQ answer engine with ambiguity, refusal, and citation enforcement"
```

---

### Task 5: FAQ API route and UI view

**Files:**
- Create: `app/api/faq/ask/route.ts`
- Test: `app/api/faq/ask/route.test.ts`
- Create: `app/(dashboard)/faq/page.tsx`

**Interfaces:**
- Consumes: `answerFaqQuestion` from `lib/faq/answer.ts` (Task 4).
- Produces: `POST /api/faq/ask` accepting `{ question: string, clarifyingRoundsUsed: number }`, returning a `FaqAnswer` JSON body — this is the contract Phase 5's UI polish and Phase 6's RAG eval both depend on.

- [ ] **Step 1: Write the failing test for the API route**

Create `app/api/faq/ask/route.test.ts`:
```typescript
import { describe, it, expect, vi, beforeEach } from 'vitest';

const mockAnswerFaqQuestion = vi.fn();

vi.mock('../../../../lib/faq/answer', () => ({
  answerFaqQuestion: mockAnswerFaqQuestion,
}));

import { POST } from './route';

describe('POST /api/faq/ask', () => {
  beforeEach(() => {
    mockAnswerFaqQuestion.mockReset();
  });

  it('returns 400 when question is missing', async () => {
    const req = new Request('http://localhost/api/faq/ask', {
      method: 'POST',
      body: JSON.stringify({}),
    });
    const res = await POST(req);
    expect(res.status).toBe(400);
  });

  it('returns the FaqAnswer JSON body on a valid request', async () => {
    mockAnswerFaqQuestion.mockResolvedValue({
      answer: 'The exit load is 0%. Source: https://www.ppfas.com/factsheet.pdf',
      citedUrl: 'https://www.ppfas.com/factsheet.pdf',
      sourceBadge: 'factsheet',
      needsClarification: false,
      refused: false,
    });

    const req = new Request('http://localhost/api/faq/ask', {
      method: 'POST',
      body: JSON.stringify({ question: 'What is the exit load?', clarifyingRoundsUsed: 0 }),
    });
    const res = await POST(req);
    const body = await res.json();

    expect(res.status).toBe(200);
    expect(body.citedUrl).toBe('https://www.ppfas.com/factsheet.pdf');
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npm test -- app/api/faq`
Expected: FAIL with "Cannot find module './route'"

- [ ] **Step 3: Write the API route**

Create `app/api/faq/ask/route.ts`:
```typescript
import { answerFaqQuestion } from '../../../../lib/faq/answer';

export async function POST(req: Request): Promise<Response> {
  const body = await req.json();
  const { question, clarifyingRoundsUsed } = body as {
    question?: string;
    clarifyingRoundsUsed?: number;
  };

  if (!question || typeof question !== 'string' || question.trim().length === 0) {
    return Response.json({ error: 'question is required' }, { status: 400 });
  }

  const result = await answerFaqQuestion(question, clarifyingRoundsUsed ?? 0);
  return Response.json(result, { status: 200 });
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `npm test -- app/api/faq`
Expected: both tests PASS

- [ ] **Step 5: Write the FAQ UI page**

Create `app/(dashboard)/faq/page.tsx`:
```tsx
'use client';

import { useState } from 'react';
import type { FaqAnswer } from '../../../lib/types';

export default function FaqPage() {
  const [question, setQuestion] = useState('');
  const [clarifyingRoundsUsed, setClarifyingRoundsUsed] = useState(0);
  const [result, setResult] = useState<FaqAnswer | null>(null);
  const [loading, setLoading] = useState(false);

  async function handleAsk() {
    setLoading(true);
    const res = await fetch('/api/faq/ask', {
      method: 'POST',
      body: JSON.stringify({ question, clarifyingRoundsUsed }),
    });
    const data: FaqAnswer = await res.json();
    setResult(data);
    if (data.needsClarification) {
      setClarifyingRoundsUsed((n) => n + 1);
    }
    setLoading(false);
  }

  return (
    <main>
      <h1>FAQ</h1>
      <input
        value={question}
        onChange={(e) => setQuestion(e.target.value)}
        placeholder="Ask about scheme facts..."
      />
      <button onClick={handleAsk} disabled={loading}>
        Ask
      </button>

      {result && (
        <section>
          <p>{result.answer}</p>
          {result.citedUrl && (
            <p>
              Source:{' '}
              <a href={result.citedUrl} target="_blank" rel="noreferrer">
                {result.sourceBadge}
              </a>
            </p>
          )}
        </section>
      )}
    </main>
  );
}
```

- [ ] **Step 6: Run the full test suite**

Run: `npm test`
Expected: all tests across the project PASS.

- [ ] **Step 7: Commit**

```bash
git add "app/api/faq" "app/(dashboard)/faq"
git commit -m "feat: add FAQ API route and UI page"
```

---

## Phase 1 Exit Criteria

- `npm run ingest` populates `corpus_chunks` with real embedded content from the collected corpus texts.
- The FAQ view answers the three example questions from the spec correctly, each with exactly one citation.
- An advice-shaped question ("Should I invest in the ELSS fund?") is refused with the AMFI link.
- A question ambiguous across schemes triggers a clarifying question (and never more than 3 per conversation).
- A question with no corpus coverage returns an explicit "not covered" response, never a fabricated answer.
