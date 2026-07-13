# Phase 2: Review Intelligence & Weekly Pulse — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Process a raw reviews CSV into a format-validated Weekly Product Pulse and Fee Explainer, then append the Fee Explainer to the M1 RAG corpus so it becomes retrievable — demonstrating the refresh mechanism the spec requires.

**Architecture:** CSV rows are parsed and stored, then a small Gemini-driven pipeline extracts themes/quotes/the most-confused fee, generates the two structured outputs, and a rule-based validator enforces the exact format contracts (regenerating once on failure). The Fee Explainer's bullets are then chunked, embedded, and inserted into `corpus_chunks` with `source_kind='internal_fee_explainer'`, reusing Phase 1's chunking/embedding utilities.

**Tech Stack:** Same as prior phases — Gemini Flash, local transformers.js embeddings, Supabase.

## Global Constraints

(Repeated from Phase 0/1 — every task's requirements implicitly include this section.)

- Weekly Pulse: ≤250 words, exactly 3 action ideas, at least 1 direct user quote, no PII.
- Fee Explainer: exactly 6 bullets, exactly 2 official source URLs (drawn only from the source manifest), a "Last checked:" date stamp, neutral tone.
- The Fee Explainer must be appended to the same RAG corpus used by M1 (`corpus_chunks`), making it retrievable by the FAQ engine.
- Reviews CSV is 30-50 rows, synthetic, spanning the last 8-12 weeks — clearly documented as simulated, not real user data.
- No hallucinated facts; Fee Explainer source URLs must exist in `data/source-manifest.json`.

---

### Task 1: Shared PII detection utility

**Files:**
- Create: `lib/shared/pii.ts`
- Test: `lib/shared/pii.test.ts`

**Interfaces:**
- Produces: `containsPii(text: string): boolean` — consumed by Task 4 (Pulse quote redaction), Phase 3 (voice transcript PII deflection), and Phase 6 (Tone & Structure eval "no PII" check).

- [ ] **Step 1: Write the failing test**

Create `lib/shared/pii.test.ts`:
```typescript
import { describe, it, expect } from 'vitest';
import { containsPii } from './pii';

describe('containsPii', () => {
  it('detects a 10-digit Indian phone number', () => {
    expect(containsPii('Call me at 9876543210 please')).toBe(true);
  });

  it('detects an email address', () => {
    expect(containsPii('Reach me at jane.doe@example.com')).toBe(true);
  });

  it('detects a PAN-formatted string', () => {
    expect(containsPii('My PAN is ABCDE1234F')).toBe(true);
  });

  it('detects a long digit sequence (account/aadhaar-like)', () => {
    expect(containsPii('My account number is 123456789012')).toBe(true);
  });

  it('returns false for ordinary factual text', () => {
    expect(containsPii('The exit load is 0% after 1 year.')).toBe(false);
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npm test -- pii`
Expected: FAIL with "Cannot find module './pii'"

- [ ] **Step 3: Write `containsPii`**

Create `lib/shared/pii.ts`:
```typescript
const PATTERNS: RegExp[] = [
  /\b[6-9]\d{9}\b/, // Indian mobile numbers
  /\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}\b/, // email
  /\b[A-Z]{5}[0-9]{4}[A-Z]\b/, // PAN
  /\b\d{12,}\b/, // long digit sequences (account/aadhaar-like)
];

export function containsPii(text: string): boolean {
  return PATTERNS.some((pattern) => pattern.test(text));
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `npm test -- pii`
Expected: all 5 tests PASS

- [ ] **Step 5: Commit**

```bash
git add lib/shared
git commit -m "feat: add shared PII detection utility"
```

---

### Task 2: Reviews CSV parsing and storage

**Files:**
- Create: `lib/reviews/parse.ts`
- Test: `lib/reviews/parse.test.ts`
- Create: `data/reviews.csv`

**Interfaces:**
- Consumes: `getSupabaseClient` from `lib/db/supabase.ts`.
- Produces: `parseReviewsCsv(csvText: string): { rawText: string; weekOf: string }[]` and `storeReviews(rows: { rawText: string; weekOf: string }[]): Promise<number>` — consumed by the API route (Task 7).

- [ ] **Step 1: Write the failing test for CSV parsing**

Create `lib/reviews/parse.test.ts`:
```typescript
import { describe, it, expect } from 'vitest';
import { parseReviewsCsv } from './parse';

describe('parseReviewsCsv', () => {
  it('parses rows with review_text and week_of columns', () => {
    const csv = 'review_text,week_of\n"I did not expect this exit load fee",2026-06-08\n"SIP setup was confusing",2026-06-15';
    const rows = parseReviewsCsv(csv);
    expect(rows).toHaveLength(2);
    expect(rows[0]).toEqual({
      rawText: 'I did not expect this exit load fee',
      weekOf: '2026-06-08',
    });
  });

  it('handles quoted fields containing commas', () => {
    const csv = 'review_text,week_of\n"Confusing, unclear exit load rules",2026-06-08';
    const rows = parseReviewsCsv(csv);
    expect(rows[0].rawText).toBe('Confusing, unclear exit load rules');
  });

  it('throws a clear error when required columns are missing', () => {
    const csv = 'comment,date\n"some text",2026-06-08';
    expect(() => parseReviewsCsv(csv)).toThrow(/review_text/);
  });

  it('returns an empty array for a header-only CSV', () => {
    const csv = 'review_text,week_of\n';
    expect(parseReviewsCsv(csv)).toEqual([]);
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npm test -- reviews/parse`
Expected: FAIL with "Cannot find module './parse'"

- [ ] **Step 3: Write `parseReviewsCsv`**

Create `lib/reviews/parse.ts`:
```typescript
function parseCsvLine(line: string): string[] {
  const fields: string[] = [];
  let current = '';
  let inQuotes = false;

  for (let i = 0; i < line.length; i++) {
    const char = line[i];
    if (char === '"') {
      inQuotes = !inQuotes;
    } else if (char === ',' && !inQuotes) {
      fields.push(current);
      current = '';
    } else {
      current += char;
    }
  }
  fields.push(current);
  return fields.map((f) => f.trim());
}

export function parseReviewsCsv(csvText: string): { rawText: string; weekOf: string }[] {
  const lines = csvText.split('\n').filter((line) => line.trim().length > 0);
  if (lines.length === 0) {
    return [];
  }

  const header = parseCsvLine(lines[0]);
  const textIdx = header.indexOf('review_text');
  const weekIdx = header.indexOf('week_of');

  if (textIdx === -1) {
    throw new Error('CSV is missing required column: review_text');
  }
  if (weekIdx === -1) {
    throw new Error('CSV is missing required column: week_of');
  }

  return lines.slice(1).map((line) => {
    const fields = parseCsvLine(line);
    return { rawText: fields[textIdx], weekOf: fields[weekIdx] };
  });
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `npm test -- reviews/parse`
Expected: all 4 tests PASS

- [ ] **Step 5: Write the failing test for storage**

Add to `lib/reviews/parse.test.ts`:
```typescript
import { vi, beforeEach } from 'vitest';
import { storeReviews } from './parse';

const mockInsert = vi.fn();
vi.mock('../db/supabase', () => ({
  getSupabaseClient: () => ({ from: () => ({ insert: mockInsert }) }),
}));

describe('storeReviews', () => {
  beforeEach(() => {
    mockInsert.mockReset().mockResolvedValue({ error: null });
  });

  it('inserts all rows and returns the count', async () => {
    const count = await storeReviews([
      { rawText: 'a review', weekOf: '2026-06-08' },
      { rawText: 'another review', weekOf: '2026-06-15' },
    ]);
    expect(count).toBe(2);
    expect(mockInsert).toHaveBeenCalledWith([
      { raw_text: 'a review', week_of: '2026-06-08' },
      { raw_text: 'another review', week_of: '2026-06-15' },
    ]);
  });

  it('throws if the insert errors', async () => {
    mockInsert.mockResolvedValue({ error: { message: 'db down' } });
    await expect(storeReviews([{ rawText: 'x', weekOf: '2026-06-08' }])).rejects.toThrow(/db down/);
  });
});
```

- [ ] **Step 6: Run test to verify it fails**

Run: `npm test -- reviews/parse`
Expected: FAIL — `storeReviews` is not exported

- [ ] **Step 7: Write `storeReviews`**

Append to `lib/reviews/parse.ts`:
```typescript
import { getSupabaseClient } from '../db/supabase';

export async function storeReviews(rows: { rawText: string; weekOf: string }[]): Promise<number> {
  const supabase = getSupabaseClient();
  const { error } = await supabase
    .from('reviews')
    .insert(rows.map((r) => ({ raw_text: r.rawText, week_of: r.weekOf })));

  if (error) {
    throw new Error(`Failed to store reviews: ${error.message}`);
  }
  return rows.length;
}
```

- [ ] **Step 8: Run test to verify it passes**

Run: `npm test -- reviews/parse`
Expected: all 6 tests PASS

- [ ] **Step 9: Research/writing task — create the synthetic reviews CSV (not a code step)**

Create `data/reviews.csv` with 30-50 rows, columns `review_text,week_of`, spanning 8-12 distinct weeks (use `2026-04-27` through `2026-07-06` as the week-of dates). Write plausible, varied reviews about the 3-5 scoped schemes that surface: exit-load confusion (make this the clear majority theme so Fee Explainer generation has an unambiguous target), SIP mandate/setup confusion, and capital gains statement download difficulty. Clearly document in the repo README (Phase 7) that this data is synthetically generated for the capstone, not real user data. Example rows:
```csv
review_text,week_of
"I got charged an exit load I did not expect when I redeemed early from the Flexi Cap Fund",2026-06-08
"The app does not clearly explain what exit load means before I invest",2026-06-08
"Setting up my SIP mandate took three tries and no one explained why it failed",2026-06-15
"I could not find where to download my capital gains statement for tax filing",2026-06-22
```

- [ ] **Step 10: Commit**

```bash
git add lib/reviews data/reviews.csv
git commit -m "feat: add reviews CSV parsing/storage and synthetic reviews dataset"
```

---

### Task 3: Weekly Pulse generation and validation

**Files:**
- Create: `lib/reviews/pulse.ts`
- Test: `lib/reviews/pulse.test.ts`

**Interfaces:**
- Consumes: `generateText` (Phase 0 Task 4), `containsPii` (Task 1), `WeeklyPulse` (Phase 0 Task 1).
- Produces: `validatePulse(pulse: WeeklyPulse): { valid: boolean; errors: string[] }` and `generateWeeklyPulse(reviewTexts: string[], weekOf: string): Promise<WeeklyPulse>` — consumed by the API route (Task 7) and Phase 6's Tone & Structure eval.

- [ ] **Step 1: Write the failing test for `validatePulse`**

Create `lib/reviews/pulse.test.ts`:
```typescript
import { describe, it, expect } from 'vitest';
import { validatePulse } from './pulse';
import type { WeeklyPulse } from '../types';

function basePulse(overrides: Partial<WeeklyPulse> = {}): WeeklyPulse {
  return {
    id: '1',
    weekOf: '2026-06-08',
    topThemes: ['exit load confusion'],
    quotes: ['I did not expect this exit load fee'],
    keyObservation: 'Users are confused about exit loads.',
    actionIdeas: ['Clarify fee page', 'Add FAQ entry', 'Notify support team'],
    wordCount: 30,
    createdAt: '2026-07-08',
    ...overrides,
  };
}

describe('validatePulse', () => {
  it('passes a well-formed pulse', () => {
    expect(validatePulse(basePulse())).toEqual({ valid: true, errors: [] });
  });

  it('fails when word count exceeds 250', () => {
    const result = validatePulse(basePulse({ wordCount: 251 }));
    expect(result.valid).toBe(false);
    expect(result.errors).toContain('word count exceeds 250');
  });

  it('fails when action ideas count is not exactly 3', () => {
    const result = validatePulse(
      basePulse({ actionIdeas: ['only one'] as unknown as [string, string, string] }),
    );
    expect(result.valid).toBe(false);
    expect(result.errors).toContain('action ideas must be exactly 3');
  });

  it('fails when there are no quotes', () => {
    const result = validatePulse(basePulse({ quotes: [] }));
    expect(result.valid).toBe(false);
    expect(result.errors).toContain('at least 1 quote is required');
  });

  it('fails when any text field contains PII', () => {
    const result = validatePulse(basePulse({ quotes: ['call me at 9876543210'] }));
    expect(result.valid).toBe(false);
    expect(result.errors).toContain('PII detected in output');
  });

  it('fails when a quote is not found in the source reviews (fabrication check)', () => {
    const reviewTexts = ['I did not expect this exit load fee', 'SIP setup was confusing'];
    const result = validatePulse(
      basePulse({ quotes: ['This quote was never actually said by anyone'] }),
      reviewTexts,
    );
    expect(result.valid).toBe(false);
    expect(result.errors).toContain('quote not found in source reviews (possible fabrication)');
  });

  it('passes when every quote is a substring of an actual source review', () => {
    const reviewTexts = ['I did not expect this exit load fee', 'SIP setup was confusing'];
    const result = validatePulse(basePulse(), reviewTexts);
    expect(result.valid).toBe(true);
  });

  it('skips the fabrication check when reviewTexts is not provided (e.g. eval-time re-validation of a historical row)', () => {
    const result = validatePulse(basePulse({ quotes: ['anything at all'] }));
    expect(result.valid).toBe(true);
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npm test -- reviews/pulse`
Expected: FAIL with "Cannot find module './pulse'"

- [ ] **Step 3: Write `validatePulse`**

Create `lib/reviews/pulse.ts`:
```typescript
import { containsPii } from '../shared/pii';
import type { WeeklyPulse } from '../types';

export function validatePulse(
  pulse: WeeklyPulse,
  reviewTexts?: string[],
): { valid: boolean; errors: string[] } {
  const errors: string[] = [];

  if (pulse.wordCount > 250) {
    errors.push('word count exceeds 250');
  }
  if (pulse.actionIdeas.length !== 3) {
    errors.push('action ideas must be exactly 3');
  }
  if (pulse.quotes.length < 1) {
    errors.push('at least 1 quote is required');
  }

  const allText = [pulse.keyObservation, ...pulse.topThemes, ...pulse.quotes, ...pulse.actionIdeas];
  if (allText.some((t) => containsPii(t))) {
    errors.push('PII detected in output');
  }

  if (reviewTexts) {
    const fabricated = pulse.quotes.some(
      (quote) => !reviewTexts.some((review) => review.includes(quote)),
    );
    if (fabricated) {
      errors.push('quote not found in source reviews (possible fabrication)');
    }
  }

  return { valid: errors.length === 0, errors };
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `npm test -- reviews/pulse`
Expected: all 8 tests PASS (5 format checks + 3 fabrication-check tests)

- [ ] **Step 5: Write the failing test for generation with a retry-on-invalid path**

Add to `lib/reviews/pulse.test.ts`:
```typescript
import { vi, beforeEach } from 'vitest';
import { generateWeeklyPulse } from './pulse';

const mockGenerateText = vi.fn();
vi.mock('../llm/gemini', () => ({ generateText: mockGenerateText }));

describe('generateWeeklyPulse', () => {
  const reviews = [
    'I did not expect this exit load fee',
    'The exit load rules are unclear to me',
    'SIP setup was confusing',
  ];

  beforeEach(() => {
    mockGenerateText.mockReset();
  });

  it('returns a valid pulse on the first generation attempt', async () => {
    mockGenerateText.mockResolvedValueOnce(
      JSON.stringify({
        topThemes: ['exit load confusion'],
        quotes: ['I did not expect this exit load fee'],
        keyObservation: 'Users are confused about exit loads.',
        actionIdeas: ['Clarify fee page', 'Add FAQ entry', 'Notify support team'],
        wordCount: 20,
      }),
    );

    const pulse = await generateWeeklyPulse(reviews, '2026-06-08');
    expect(pulse.actionIdeas).toHaveLength(3);
    expect(mockGenerateText).toHaveBeenCalledTimes(1);
  });

  it('retries once with a stricter prompt if the first attempt is invalid, then succeeds', async () => {
    mockGenerateText
      .mockResolvedValueOnce(
        JSON.stringify({
          topThemes: ['exit load confusion'],
          quotes: ['I did not expect this exit load fee'],
          keyObservation: 'Users are confused.',
          actionIdeas: ['Only one idea'],
          wordCount: 20,
        }),
      )
      .mockResolvedValueOnce(
        JSON.stringify({
          topThemes: ['exit load confusion'],
          quotes: ['I did not expect this exit load fee'],
          keyObservation: 'Users are confused.',
          actionIdeas: ['Clarify fee page', 'Add FAQ entry', 'Notify support team'],
          wordCount: 20,
        }),
      );

    const pulse = await generateWeeklyPulse(reviews, '2026-06-08');
    expect(pulse.actionIdeas).toHaveLength(3);
    expect(mockGenerateText).toHaveBeenCalledTimes(2);
  });

  it('throws if generation is still invalid after the retry', async () => {
    mockGenerateText.mockResolvedValue(
      JSON.stringify({
        topThemes: [],
        quotes: [],
        keyObservation: 'x',
        actionIdeas: [],
        wordCount: 20,
      }),
    );

    await expect(generateWeeklyPulse(reviews, '2026-06-08')).rejects.toThrow(
      /failed validation after retry/,
    );
  });
});
```

- [ ] **Step 6: Run test to verify it fails**

Run: `npm test -- reviews/pulse`
Expected: FAIL — `generateWeeklyPulse` is not exported

- [ ] **Step 7: Write `generateWeeklyPulse`**

Append to `lib/reviews/pulse.ts`:
```typescript
import { generateText } from '../llm/gemini';

interface RawPulseJson {
  topThemes: string[];
  quotes: string[];
  keyObservation: string;
  actionIdeas: string[];
  wordCount: number;
}

function extractJson(raw: string): RawPulseJson {
  const match = raw.match(/\{[\s\S]*\}/);
  if (!match) {
    throw new Error('No JSON object found in generation output');
  }
  return JSON.parse(match[0]);
}

function buildPrompt(reviewTexts: string[], strict: boolean): string {
  const base = [
    'You are analyzing mutual fund customer reviews to produce a Weekly Product Pulse.',
    'Return ONLY a JSON object with keys: topThemes (string[]), quotes (string[], each an exact substring of a review below),',
    'keyObservation (string), actionIdeas (string[], EXACTLY 3 items), wordCount (number, total words across all text fields, must be <= 250).',
    'Never include phone numbers, emails, PAN numbers, or account numbers in any field.',
    `Reviews:\n${reviewTexts.map((r) => `- ${r}`).join('\n')}`,
  ];
  if (strict) {
    base.push('IMPORTANT: actionIdeas must contain EXACTLY 3 items, quotes must contain at least 1 item.');
  }
  return base.join('\n');
}

export async function generateWeeklyPulse(
  reviewTexts: string[],
  weekOf: string,
): Promise<import('../types').WeeklyPulse> {
  for (const attempt of [0, 1]) {
    const raw = await generateText(buildPrompt(reviewTexts, attempt === 1));
    const parsed = extractJson(raw);

    const candidate: import('../types').WeeklyPulse = {
      id: '',
      weekOf,
      topThemes: parsed.topThemes,
      quotes: parsed.quotes,
      keyObservation: parsed.keyObservation,
      actionIdeas: parsed.actionIdeas as [string, string, string],
      wordCount: parsed.wordCount,
      createdAt: new Date().toISOString(),
    };

    const { valid } = validatePulse(candidate, reviewTexts);
    if (valid) {
      return candidate;
    }
  }

  throw new Error('Weekly Pulse generation failed validation after retry');
}
```

- [ ] **Step 8: Run test to verify it passes**

Run: `npm test -- reviews/pulse`
Expected: all 11 tests PASS (8 from Step 4 + 3 generation tests)

- [ ] **Step 9: Commit**

```bash
git add lib/reviews/pulse.ts lib/reviews/pulse.test.ts
git commit -m "feat: add Weekly Pulse generation with format validation and retry"
```

---

### Task 4: Fee Explainer generation and validation

**Files:**
- Create: `lib/reviews/fee-explainer.ts`
- Test: `lib/reviews/fee-explainer.test.ts`

**Interfaces:**
- Consumes: `generateText` (Phase 0 Task 4), `containsPii` (Task 1), `FeeExplainer` (Phase 0 Task 1).
- Produces: `validateFeeExplainer(fee: FeeExplainer, allowedUrls: string[]): { valid: boolean; errors: string[] }` and `generateFeeExplainer(reviewTexts: string[], allowedUrls: string[], weekOf: string): Promise<FeeExplainer>` — consumed by the API route (Task 7) and the corpus refresh (Task 5).

- [ ] **Step 1: Write the failing test for `validateFeeExplainer`**

Create `lib/reviews/fee-explainer.test.ts`:
```typescript
import { describe, it, expect } from 'vitest';
import { validateFeeExplainer } from './fee-explainer';
import type { FeeExplainer } from '../types';

const allowedUrls = ['https://www.amfiindia.com/investor-corner', 'https://www.ppfas.com/factsheet.pdf'];

function baseFee(overrides: Partial<FeeExplainer> = {}): FeeExplainer {
  return {
    id: '1',
    weekOf: '2026-06-08',
    feeName: 'Exit Load',
    bullets: ['a', 'b', 'c', 'd', 'e', 'f'],
    sourceUrls: [allowedUrls[0], allowedUrls[1]],
    lastCheckedAt: '2026-07-08',
    createdAt: '2026-07-08',
    ...overrides,
  };
}

describe('validateFeeExplainer', () => {
  it('passes a well-formed fee explainer', () => {
    expect(validateFeeExplainer(baseFee(), allowedUrls)).toEqual({ valid: true, errors: [] });
  });

  it('fails when bullets count is not exactly 6', () => {
    const result = validateFeeExplainer(
      baseFee({ bullets: ['a', 'b'] as unknown as FeeExplainer['bullets'] }),
      allowedUrls,
    );
    expect(result.errors).toContain('bullets must be exactly 6');
  });

  it('fails when source URLs count is not exactly 2', () => {
    const result = validateFeeExplainer(
      baseFee({ sourceUrls: [allowedUrls[0]] as unknown as FeeExplainer['sourceUrls'] }),
      allowedUrls,
    );
    expect(result.errors).toContain('source URLs must be exactly 2');
  });

  it('fails when a source URL is not in the allowed manifest list', () => {
    const result = validateFeeExplainer(
      baseFee({ sourceUrls: [allowedUrls[0], 'https://not-in-manifest.com'] }),
      allowedUrls,
    );
    expect(result.errors).toContain('source URL not found in manifest: https://not-in-manifest.com');
  });

  it('fails when a bullet contains PII', () => {
    const result = validateFeeExplainer(
      baseFee({ bullets: ['call 9876543210', 'b', 'c', 'd', 'e', 'f'] }),
      allowedUrls,
    );
    expect(result.errors).toContain('PII detected in output');
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npm test -- fee-explainer`
Expected: FAIL with "Cannot find module './fee-explainer'"

- [ ] **Step 3: Write `validateFeeExplainer`**

Create `lib/reviews/fee-explainer.ts`:
```typescript
import { containsPii } from '../shared/pii';
import type { FeeExplainer } from '../types';

export function validateFeeExplainer(
  fee: FeeExplainer,
  allowedUrls: string[],
): { valid: boolean; errors: string[] } {
  const errors: string[] = [];

  if (fee.bullets.length !== 6) {
    errors.push('bullets must be exactly 6');
  }
  if (fee.sourceUrls.length !== 2) {
    errors.push('source URLs must be exactly 2');
  } else {
    for (const url of fee.sourceUrls) {
      if (!allowedUrls.includes(url)) {
        errors.push(`source URL not found in manifest: ${url}`);
      }
    }
  }

  if (fee.bullets.some((b) => containsPii(b))) {
    errors.push('PII detected in output');
  }

  return { valid: errors.length === 0, errors };
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `npm test -- fee-explainer`
Expected: all 5 tests PASS

- [ ] **Step 5: Write the failing test for generation**

Add to `lib/reviews/fee-explainer.test.ts`:
```typescript
import { vi, beforeEach } from 'vitest';
import { generateFeeExplainer } from './fee-explainer';

const mockGenerateText = vi.fn();
vi.mock('../llm/gemini', () => ({ generateText: mockGenerateText }));

describe('generateFeeExplainer', () => {
  const reviews = ['I did not expect this exit load fee', 'Exit load rules are unclear'];

  beforeEach(() => {
    mockGenerateText.mockReset();
  });

  it('returns a valid fee explainer on the first attempt', async () => {
    mockGenerateText.mockResolvedValueOnce(
      JSON.stringify({
        feeName: 'Exit Load',
        bullets: ['a', 'b', 'c', 'd', 'e', 'f'],
        sourceUrls: allowedUrls,
      }),
    );
    const fee = await generateFeeExplainer(reviews, allowedUrls, '2026-06-08');
    expect(fee.bullets).toHaveLength(6);
    expect(fee.sourceUrls).toEqual(allowedUrls);
    expect(fee.lastCheckedAt).toBeTruthy();
  });

  it('throws if generation is still invalid after retry', async () => {
    mockGenerateText.mockResolvedValue(
      JSON.stringify({ feeName: 'Exit Load', bullets: ['only one'], sourceUrls: [] }),
    );
    await expect(generateFeeExplainer(reviews, allowedUrls, '2026-06-08')).rejects.toThrow(
      /failed validation after retry/,
    );
  });
});

const allowedUrls = ['https://www.amfiindia.com/investor-corner', 'https://www.ppfas.com/factsheet.pdf'];
```

- [ ] **Step 6: Run test to verify it fails**

Run: `npm test -- fee-explainer`
Expected: FAIL — `generateFeeExplainer` is not exported

- [ ] **Step 7: Write `generateFeeExplainer`**

Append to `lib/reviews/fee-explainer.ts`:
```typescript
import { generateText } from '../llm/gemini';
import type { FeeExplainer } from '../types';

function extractJson(raw: string): { feeName: string; bullets: string[]; sourceUrls: string[] } {
  const match = raw.match(/\{[\s\S]*\}/);
  if (!match) {
    throw new Error('No JSON object found in generation output');
  }
  return JSON.parse(match[0]);
}

function buildPrompt(reviewTexts: string[], allowedUrls: string[], strict: boolean): string {
  const base = [
    'You are writing a Fee Explainer for the single most-confused fee found in these mutual fund reviews.',
    'Return ONLY a JSON object with keys: feeName (string), bullets (string[], EXACTLY 6 items, plain language, neutral tone),',
    `sourceUrls (string[], EXACTLY 2 items, chosen ONLY from this allowed list: ${JSON.stringify(allowedUrls)}).`,
    'Never include phone numbers, emails, PAN numbers, or account numbers in any field.',
    `Reviews:\n${reviewTexts.map((r) => `- ${r}`).join('\n')}`,
  ];
  if (strict) {
    base.push('IMPORTANT: bullets must be EXACTLY 6 items, sourceUrls must be EXACTLY 2 items from the allowed list.');
  }
  return base.join('\n');
}

export async function generateFeeExplainer(
  reviewTexts: string[],
  allowedUrls: string[],
  weekOf: string,
): Promise<FeeExplainer> {
  for (const attempt of [0, 1]) {
    const raw = await generateText(buildPrompt(reviewTexts, allowedUrls, attempt === 1));
    const parsed = extractJson(raw);

    const candidate: FeeExplainer = {
      id: '',
      weekOf,
      feeName: parsed.feeName,
      bullets: parsed.bullets as FeeExplainer['bullets'],
      sourceUrls: parsed.sourceUrls as FeeExplainer['sourceUrls'],
      lastCheckedAt: new Date().toISOString(),
      createdAt: new Date().toISOString(),
    };

    const { valid } = validateFeeExplainer(candidate, allowedUrls);
    if (valid) {
      return candidate;
    }
  }

  throw new Error('Fee Explainer generation failed validation after retry');
}
```

- [ ] **Step 8: Run test to verify it passes**

Run: `npm test -- fee-explainer`
Expected: all 7 tests PASS

- [ ] **Step 9: Commit**

```bash
git add lib/reviews/fee-explainer.ts lib/reviews/fee-explainer.test.ts
git commit -m "feat: add Fee Explainer generation with format validation and retry"
```

---

### Task 5: Corpus refresh mechanism (Fee Explainer → RAG)

**Files:**
- Create: `lib/rag/refresh.ts`
- Test: `lib/rag/refresh.test.ts`

**Interfaces:**
- Consumes: `chunkText`, `embedText` (Phase 1 Task 1), `getSupabaseClient` (Phase 0 Task 3), `FeeExplainer` (Phase 0 Task 1).
- Produces: `refreshCorpusWithFeeExplainer(fee: FeeExplainer): Promise<{ inserted: number }>` — this is the refresh mechanism the spec requires being demonstrated, consumed by the API route (Task 7).

- [ ] **Step 1: Write the failing test**

Create `lib/rag/refresh.test.ts`:
```typescript
import { describe, it, expect, vi, beforeEach } from 'vitest';
import { refreshCorpusWithFeeExplainer } from './refresh';
import type { FeeExplainer } from '../types';

const mockUpsert = vi.fn();
vi.mock('../db/supabase', () => ({
  getSupabaseClient: () => ({ from: () => ({ upsert: mockUpsert }) }),
}));
vi.mock('../embeddings/local', () => ({
  embedText: async () => new Array(384).fill(0.02),
}));

const fee: FeeExplainer = {
  id: '1',
  weekOf: '2026-06-08',
  feeName: 'Exit Load',
  bullets: [
    'An exit load is a fee charged when you redeem units early.',
    'It typically applies within the first 1 year of investment.',
    'The rate is disclosed in the scheme\'s KIM/SID.',
    'It reduces your redemption amount, not your invested amount.',
    'It does not apply after the specified holding period.',
    'Check your specific scheme document for the exact rate.',
  ],
  sourceUrls: ['https://www.amfiindia.com/investor-corner', 'https://www.ppfas.com/factsheet.pdf'],
  lastCheckedAt: '2026-07-08',
  createdAt: '2026-07-08',
};

describe('refreshCorpusWithFeeExplainer', () => {
  beforeEach(() => {
    mockUpsert.mockReset().mockResolvedValue({ error: null });
  });

  it('inserts one corpus_chunks row per bullet, tagged as internal_fee_explainer', async () => {
    const result = await refreshCorpusWithFeeExplainer(fee);
    expect(result.inserted).toBe(6);
    expect(mockUpsert).toHaveBeenCalledTimes(6);
    const firstCallArg = mockUpsert.mock.calls[0][0];
    expect(firstCallArg.source_kind).toBe('internal_fee_explainer');
    expect(firstCallArg.source_url).toBe(fee.sourceUrls[0]);
  });

  it('throws if any insert errors', async () => {
    mockUpsert.mockResolvedValueOnce({ error: null }).mockResolvedValueOnce({ error: { message: 'insert failed' } });
    await expect(refreshCorpusWithFeeExplainer(fee)).rejects.toThrow(/insert failed/);
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npm test -- rag/refresh`
Expected: FAIL with "Cannot find module './refresh'"

- [ ] **Step 3: Write `refreshCorpusWithFeeExplainer`**

Create `lib/rag/refresh.ts`:
```typescript
import { embedText } from '../embeddings/local';
import { getSupabaseClient } from '../db/supabase';
import type { FeeExplainer } from '../types';

export async function refreshCorpusWithFeeExplainer(
  fee: FeeExplainer,
): Promise<{ inserted: number }> {
  const supabase = getSupabaseClient();
  let inserted = 0;

  for (const bullet of fee.bullets) {
    const embedding = await embedText(bullet);
    const { error } = await supabase.from('corpus_chunks').upsert({
      text: bullet,
      embedding,
      source_url: fee.sourceUrls[0],
      doc_type: 'fee_explainer',
      scheme: null,
      source_kind: 'internal_fee_explainer',
      last_checked_at: fee.lastCheckedAt,
    });

    if (error) {
      throw new Error(`Failed to refresh corpus with fee explainer bullet: ${error.message}`);
    }
    inserted += 1;
  }

  return { inserted };
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `npm test -- rag/refresh`
Expected: both tests PASS

- [ ] **Step 5: Commit**

```bash
git add lib/rag/refresh.ts lib/rag/refresh.test.ts
git commit -m "feat: add Fee Explainer to RAG corpus refresh mechanism"
```

---

### Task 6: API route and Pulse UI view

**Files:**
- Create: `app/api/reviews/process/route.ts`
- Test: `app/api/reviews/process/route.test.ts`
- Create: `app/(dashboard)/pulse/page.tsx`

**Interfaces:**
- Consumes: `parseReviewsCsv`/`storeReviews` (Task 2), `generateWeeklyPulse` (Task 3), `generateFeeExplainer` (Task 4), `refreshCorpusWithFeeExplainer` (Task 5), `validateManifest` (Phase 0 Task 2).
- Produces: `POST /api/reviews/process` accepting `{ csvText: string, weekOf: string }`, returning `{ pulse: WeeklyPulse, feeExplainer: FeeExplainer, refreshedChunks: number }` — this is the demo beat "review CSV being processed into a Weekly Pulse and Fee Explainer."

- [ ] **Step 1: Write the failing test for the API route**

Create `app/api/reviews/process/route.test.ts`:
```typescript
import { describe, it, expect, vi, beforeEach } from 'vitest';

const mockParseReviewsCsv = vi.fn();
const mockStoreReviews = vi.fn();
const mockGenerateWeeklyPulse = vi.fn();
const mockGenerateFeeExplainer = vi.fn();
const mockRefreshCorpus = vi.fn();

vi.mock('../../../../lib/reviews/parse', () => ({
  parseReviewsCsv: mockParseReviewsCsv,
  storeReviews: mockStoreReviews,
}));
vi.mock('../../../../lib/reviews/pulse', () => ({ generateWeeklyPulse: mockGenerateWeeklyPulse }));
vi.mock('../../../../lib/reviews/fee-explainer', () => ({
  generateFeeExplainer: mockGenerateFeeExplainer,
}));
vi.mock('../../../../lib/rag/refresh', () => ({
  refreshCorpusWithFeeExplainer: mockRefreshCorpus,
}));

import { POST } from './route';

describe('POST /api/reviews/process', () => {
  beforeEach(() => {
    mockParseReviewsCsv.mockReset().mockReturnValue([{ rawText: 'a review', weekOf: '2026-06-08' }]);
    mockStoreReviews.mockReset().mockResolvedValue(1);
    mockGenerateWeeklyPulse.mockReset().mockResolvedValue({ id: '1', actionIdeas: ['a', 'b', 'c'] });
    mockGenerateFeeExplainer.mockReset().mockResolvedValue({ id: '1', bullets: new Array(6).fill('b') });
    mockRefreshCorpus.mockReset().mockResolvedValue({ inserted: 6 });
  });

  it('returns 400 when csvText is missing', async () => {
    const req = new Request('http://localhost/api/reviews/process', {
      method: 'POST',
      body: JSON.stringify({ weekOf: '2026-06-08' }),
    });
    const res = await POST(req);
    expect(res.status).toBe(400);
  });

  it('processes the CSV and returns pulse + fee explainer + refresh count', async () => {
    const req = new Request('http://localhost/api/reviews/process', {
      method: 'POST',
      body: JSON.stringify({ csvText: 'review_text,week_of\n"x",2026-06-08', weekOf: '2026-06-08' }),
    });
    const res = await POST(req);
    const body = await res.json();

    expect(res.status).toBe(200);
    expect(body.refreshedChunks).toBe(6);
    expect(mockRefreshCorpus).toHaveBeenCalled();
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npm test -- app/api/reviews`
Expected: FAIL with "Cannot find module './route'"

- [ ] **Step 3: Write the API route**

Create `app/api/reviews/process/route.ts`:
```typescript
import { readFileSync } from 'fs';
import { parseReviewsCsv, storeReviews } from '../../../../lib/reviews/parse';
import { generateWeeklyPulse } from '../../../../lib/reviews/pulse';
import { generateFeeExplainer } from '../../../../lib/reviews/fee-explainer';
import { refreshCorpusWithFeeExplainer } from '../../../../lib/rag/refresh';
import { validateManifest } from '../../../../lib/sources/manifest-schema';

export async function POST(req: Request): Promise<Response> {
  const body = await req.json();
  const { csvText, weekOf } = body as { csvText?: string; weekOf?: string };

  if (!csvText || !weekOf) {
    return Response.json({ error: 'csvText and weekOf are required' }, { status: 400 });
  }

  const rows = parseReviewsCsv(csvText);
  await storeReviews(rows);

  const reviewTexts = rows.map((r) => r.rawText);
  const manifest = validateManifest(JSON.parse(readFileSync('data/source-manifest.json', 'utf-8')));
  const allowedUrls = manifest.map((m) => m.url);

  const pulse = await generateWeeklyPulse(reviewTexts, weekOf);
  const feeExplainer = await generateFeeExplainer(reviewTexts, allowedUrls, weekOf);
  const { inserted } = await refreshCorpusWithFeeExplainer(feeExplainer);

  return Response.json({ pulse, feeExplainer, refreshedChunks: inserted }, { status: 200 });
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `npm test -- app/api/reviews`
Expected: both tests PASS

- [ ] **Step 5: Write the Pulse UI page**

Create `app/(dashboard)/pulse/page.tsx`:
```tsx
'use client';

import { useState } from 'react';
import type { WeeklyPulse, FeeExplainer } from '../../../lib/types';

export default function PulsePage() {
  const [csvText, setCsvText] = useState('');
  const [pulse, setPulse] = useState<WeeklyPulse | null>(null);
  const [feeExplainer, setFeeExplainer] = useState<FeeExplainer | null>(null);
  const [loading, setLoading] = useState(false);

  async function handleProcess() {
    setLoading(true);
    const res = await fetch('/api/reviews/process', {
      method: 'POST',
      body: JSON.stringify({ csvText, weekOf: new Date().toISOString().slice(0, 10) }),
    });
    const data = await res.json();
    setPulse(data.pulse);
    setFeeExplainer(data.feeExplainer);
    setLoading(false);
  }

  return (
    <main>
      <h1>Weekly Pulse</h1>
      <textarea
        value={csvText}
        onChange={(e) => setCsvText(e.target.value)}
        placeholder="Paste reviews CSV here..."
        rows={6}
      />
      <button onClick={handleProcess} disabled={loading}>
        Process Reviews
      </button>

      {pulse && (
        <section>
          <h2>Top Themes</h2>
          <ul>
            {pulse.topThemes.map((theme) => (
              <li key={theme}>{theme}</li>
            ))}
          </ul>
          <h2>Quotes</h2>
          <ul>
            {pulse.quotes.map((q) => (
              <li key={q}>&ldquo;{q}&rdquo;</li>
            ))}
          </ul>
          <p>{pulse.keyObservation}</p>
          <h2>Action Ideas</h2>
          <ol>
            {pulse.actionIdeas.map((idea) => (
              <li key={idea}>{idea}</li>
            ))}
          </ol>
        </section>
      )}

      {feeExplainer && (
        <section>
          <h2>Fee Explainer: {feeExplainer.feeName}</h2>
          <ul>
            {feeExplainer.bullets.map((bullet) => (
              <li key={bullet}>{bullet}</li>
            ))}
          </ul>
          <p>Last checked: {feeExplainer.lastCheckedAt}</p>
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
git add "app/api/reviews" "app/(dashboard)/pulse"
git commit -m "feat: add review processing API route and Pulse UI page"
```

---

## Phase 2 Exit Criteria

- Processing `data/reviews.csv` produces a Weekly Pulse and Fee Explainer that both pass their validators on the first or second (retried) attempt.
- The Fee Explainer's bullets appear in `corpus_chunks` with `source_kind='internal_fee_explainer'` immediately after processing.
- Asking the M1 FAQ engine the fee-related question before vs. after this refresh demonstrably changes the answer (this is the required "refresh mechanism" demo beat — verify manually by re-running Phase 1's FAQ flow against the same question before and after this phase's processing step).
