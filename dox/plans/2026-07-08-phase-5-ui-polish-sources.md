# Phase 5: UI Polish & Sources View — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Tie all 5 pillar views together under one navigation shell, add the required Sources view listing the full manifest, and pass an empty/loading/error-state audit across every view so nothing renders broken on a fresh deploy.

**Architecture:** A shared nav layout wraps the existing `(dashboard)` route group; a new Sources API route serves the validated manifest; each existing page gets a light empty-state pass.

**Tech Stack:** Next.js App Router layouts, existing Phase 0-4 code.

## Global Constraints

(Repeated from prior phases — every task's requirements implicitly include this section.)

- Single UI entry point — all pillars accessible from one app, five views total: FAQ, Weekly Pulse, Voice Scheduler, Approval Centre, Sources.
- Sources view lists the official URLs used by the RAG engine.
- No view may render a broken/undefined state before any data exists.

---

### Task 1: Navigation shell

**Files:**
- Create: `app/(dashboard)/layout.tsx`

**Interfaces:**
- Consumes: nothing new — pure layout wiring around the existing `faq`, `pulse`, `scheduler`, `approvals` pages (Phases 1-4) and the new `sources` page (Task 2).
- Produces: a persistent nav visible on every dashboard route.

- [ ] **Step 1: Write the shared dashboard layout**

Create `app/(dashboard)/layout.tsx`:
```tsx
import Link from 'next/link';
import type { ReactNode } from 'react';

export default function DashboardLayout({ children }: { children: ReactNode }) {
  return (
    <div>
      <nav>
        <Link href="/faq">FAQ</Link>
        <Link href="/pulse">Weekly Pulse</Link>
        <Link href="/scheduler">Voice Scheduler</Link>
        <Link href="/approvals">Approval Centre</Link>
        <Link href="/sources">Sources</Link>
      </nav>
      <div>{children}</div>
    </div>
  );
}
```

- [ ] **Step 2: Manual verification**

Run: `npm run dev`, visit `/faq`, `/pulse`, `/scheduler`, `/approvals`, `/sources` and confirm the nav bar with all 5 links renders on every page and each link navigates correctly.

- [ ] **Step 3: Run the full test suite**

Run: `npm test`
Expected: all tests PASS (this layout has no logic to unit test — verified manually per Step 2).

- [ ] **Step 4: Commit**

```bash
git add "app/(dashboard)/layout.tsx"
git commit -m "feat: add shared navigation shell across all dashboard views"
```

---

### Task 2: Sources API route and view

**Files:**
- Create: `app/api/sources/route.ts`
- Test: `app/api/sources/route.test.ts`
- Create: `app/(dashboard)/sources/page.tsx`

**Interfaces:**
- Consumes: `validateManifest` (Phase 0 Task 2).
- Produces: `GET /api/sources` returning the validated `SourceManifestEntry[]` — this is the "Sources section listing the official URLs used by the RAG engine" required by the spec.

- [ ] **Step 1: Write the failing test**

Create `app/api/sources/route.test.ts`:
```typescript
import { describe, it, expect, vi, beforeEach } from 'vitest';

const mockReadFileSync = vi.fn();
vi.mock('fs', () => ({ readFileSync: mockReadFileSync }));

import { GET } from './route';

describe('GET /api/sources', () => {
  beforeEach(() => {
    mockReadFileSync.mockReset();
  });

  it('returns the validated manifest entries', async () => {
    const entries = Array.from({ length: 30 }, (_, i) => ({
      url: `https://example.com/doc-${i}`,
      docType: 'amfi_sebi',
      scheme: null,
      addedAt: '2026-07-08',
      lastCheckedAt: '2026-07-08',
    }));
    mockReadFileSync.mockReturnValue(JSON.stringify(entries));

    const res = await GET();
    const body = await res.json();

    expect(res.status).toBe(200);
    expect(body).toHaveLength(30);
  });

  it('returns 500 with a clear error if the manifest fails validation', async () => {
    mockReadFileSync.mockReturnValue(JSON.stringify([{ url: 'not-a-url' }]));
    const res = await GET();
    expect(res.status).toBe(500);
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npm test -- api/sources`
Expected: FAIL with "Cannot find module './route'"

- [ ] **Step 3: Write the Sources route**

Create `app/api/sources/route.ts`:
```typescript
import { readFileSync } from 'fs';
import { validateManifest } from '../../../lib/sources/manifest-schema';

export async function GET(): Promise<Response> {
  try {
    const raw = readFileSync('data/source-manifest.json', 'utf-8');
    const manifest = validateManifest(JSON.parse(raw));
    return Response.json(manifest, { status: 200 });
  } catch (err) {
    const message = err instanceof Error ? err.message : 'Failed to load source manifest';
    return Response.json({ error: message }, { status: 500 });
  }
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `npm test -- api/sources`
Expected: both tests PASS

- [ ] **Step 5: Write the Sources UI page**

Create `app/(dashboard)/sources/page.tsx`:
```tsx
'use client';

import { useEffect, useState } from 'react';
import type { SourceManifestEntry } from '../../../lib/types';

export default function SourcesPage() {
  const [sources, setSources] = useState<SourceManifestEntry[]>([]);
  const [error, setError] = useState('');

  useEffect(() => {
    fetch('/api/sources')
      .then((res) => res.json())
      .then((data) => {
        if (Array.isArray(data)) {
          setSources(data);
        } else {
          setError(data.error ?? 'Failed to load sources');
        }
      });
  }, []);

  return (
    <main>
      <h1>Sources</h1>
      {error && <p role="alert">{error}</p>}
      {!error && sources.length === 0 && <p>Loading sources...</p>}
      <table>
        <thead>
          <tr>
            <th>URL</th>
            <th>Type</th>
            <th>Scheme</th>
            <th>Last Checked</th>
          </tr>
        </thead>
        <tbody>
          {sources.map((source) => (
            <tr key={source.url}>
              <td>
                <a href={source.url} target="_blank" rel="noreferrer">
                  {source.url}
                </a>
              </td>
              <td>{source.docType}</td>
              <td>{source.scheme ?? '—'}</td>
              <td>{source.lastCheckedAt}</td>
            </tr>
          ))}
        </tbody>
      </table>
    </main>
  );
}
```

- [ ] **Step 6: Run the full test suite**

Run: `npm test`
Expected: all tests PASS.

- [ ] **Step 7: Commit**

```bash
git add "app/api/sources" "app/(dashboard)/sources"
git commit -m "feat: add Sources API route and UI view"
```

---

### Task 3: Empty/loading/error state audit

**Files:**
- Modify: `app/(dashboard)/faq/page.tsx:1-40`
- Modify: `app/(dashboard)/pulse/page.tsx:1-30`
- Modify: `app/(dashboard)/approvals/page.tsx:1-20`

**Interfaces:**
- Consumes: nothing new — this task only adds guard rendering to existing pages.
- Produces: no view renders `undefined`/blank on first load, matching edge case SYS-05 from `dox/edge-cases-and-test-cases.md`.

- [ ] **Step 1: Add a "no answer yet" placeholder to the FAQ page**

Modify `app/(dashboard)/faq/page.tsx` — change the initial render (before `result` is set) to show a hint instead of nothing:
```tsx
      {!result && !loading && <p>Ask a question about the scoped schemes to get started.</p>}
      {loading && <p>Thinking...</p>}
```
Place this block immediately before the existing `{result && (...)}` block.

- [ ] **Step 2: Add a "no pulse yet" placeholder to the Pulse page**

Modify `app/(dashboard)/pulse/page.tsx` — add before the existing `{pulse && (...)}` block:
```tsx
      {!pulse && !loading && <p>Paste a reviews CSV and click Process Reviews to generate this week&apos;s Pulse.</p>}
      {loading && <p>Processing reviews...</p>}
```

- [ ] **Step 3: Confirm the Approvals page's empty state is already correct**

`app/(dashboard)/approvals/page.tsx` already renders `{actions.length === 0 && <p>No pending actions.</p>}` from Phase 4 Task 4 — no change needed. Verify this manually by visiting `/approvals` on a fresh deploy with no pending actions.

- [ ] **Step 4: Manual verification across all 5 views**

Run: `npm run dev`. On a database with no reviews/pulse/bookings/pending-actions yet, visit each of the 5 views and confirm every one shows a sensible message rather than a blank page or a JS error in the console.

- [ ] **Step 5: Run the full test suite**

Run: `npm test`
Expected: all tests PASS (these are presentational-only changes with no new testable logic).

- [ ] **Step 6: Commit**

```bash
git add "app/(dashboard)/faq/page.tsx" "app/(dashboard)/pulse/page.tsx"
git commit -m "fix: add empty/loading state messaging across FAQ and Pulse views"
```

---

## Phase 5 Exit Criteria

- All 5 views (FAQ, Pulse, Scheduler, Approval Centre, Sources) are reachable from a single persistent nav.
- The Sources view lists all manifest entries with URL, type, scheme, and last-checked date.
- No view shows a blank/broken screen on a fresh deploy before any data has been processed.
