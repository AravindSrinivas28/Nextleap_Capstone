# Phase 4: MCP Tools & Approval Centre — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Implement the 3 required MCP tools (Doc Append, Calendar Hold, Email Draft) as real MCP protocol server tools, wire them to fire automatically after a booking is confirmed, and build the Approval Centre that gates every one of them behind an explicit human approve/reject before any mocked backend state changes.

**Architecture:** A real `@modelcontextprotocol/sdk` `McpServer` registers the 3 tools; an in-process MCP `Client` connects to it via a linked in-memory transport pair (a documented SDK pattern for co-located client/server, avoiding the need for a separate HTTP/stdio transport inside a Next.js serverless function). Every tool handler's *only* effect is inserting a row into `pending_actions` — no tool ever writes to the final mocked stores directly. The Approval Centre is the sole path from `pending_actions` to `shared_doc_log` / `calendar_slots` / `email_drafts`.

**Tech Stack:** `@modelcontextprotocol/sdk`, Zod, Supabase.

## Global Constraints

(Repeated from prior phases — every task's requirements implicitly include this section.)

- At least 3 MCP tools are required: Doc Append, Calendar Hold Creator, Email Draft Generator — implemented as real MCP protocol tools, demonstrably invoked (not disguised plain function calls).
- Every MCP action must pass through a visible human-approval step before execution — there is no auto-execute path anywhere in the system.
- No real Google Calendar/Docs/Gmail integration — all three tools write only to Supabase-backed mock stores.
- The email draft is never auto-sent under any circumstance.

⚠️ **Before starting Task 1:** the `@modelcontextprotocol/sdk` package's public API (in particular the `McpServer` convenience class and `InMemoryTransport.createLinkedPair()`) may have changed since this plan was written. Run `npm info @modelcontextprotocol/sdk` and check its README/CHANGELOG on npm for the current tool-registration signature before writing Task 1's code — adjust the exact `server.tool(...)` call shape to match the installed version if it differs from what's shown below, while keeping the same tool names, input schemas, and behavior.

---

### Task 1: MCP server with 3 tool definitions

**Files:**
- Create: `lib/mcp/server.ts`
- Test: `lib/mcp/server.test.ts`

**Interfaces:**
- Consumes: `getSupabaseClient` (Phase 0 Task 3), `DocAppendInput`, `CalendarHoldInput`, `EmailDraftInput`, `McpToolName` (Phase 0 Task 1), `generateText` (Phase 0 Task 4, for drafting the email body).
- Produces: `createMcpServer(): McpServer` — an MCP server exposing `doc_append`, `calendar_hold`, `email_draft` tools, each of which inserts a `pending_actions` row and returns a confirmation. Consumed by Task 2 (client wiring).

- [ ] **Step 1: Install the MCP SDK**

Run:
```bash
npm install @modelcontextprotocol/sdk
```

- [ ] **Step 2: Write the failing test for the doc_append tool inserting a pending action**

Create `lib/mcp/server.test.ts`:
```typescript
import { describe, it, expect, vi, beforeEach } from 'vitest';
import { Client } from '@modelcontextprotocol/sdk/client/index.js';
import { InMemoryTransport } from '@modelcontextprotocol/sdk/inMemory.js';

const mockInsert = vi.fn();
vi.mock('../db/supabase', () => ({
  getSupabaseClient: () => ({ from: () => ({ insert: mockInsert }) }),
}));
vi.mock('../llm/gemini', () => ({
  generateText: async () => 'Subject: Pre-meeting brief\n\nBody: See attached market context.',
}));

import { createMcpServer } from './server';

describe('MCP server tools', () => {
  beforeEach(async () => {
    mockInsert.mockReset().mockResolvedValue({ error: null, data: [{ id: 'pa-1' }] });
  });

  async function connectedClient() {
    const server = createMcpServer();
    const client = new Client({ name: 'test-client', version: '1.0.0' });
    const [clientTransport, serverTransport] = InMemoryTransport.createLinkedPair();
    await Promise.all([client.connect(clientTransport), server.connect(serverTransport)]);
    return client;
  }

  it('lists all 3 required tools', async () => {
    const client = await connectedClient();
    const { tools } = await client.listTools();
    const names = tools.map((t) => t.name);
    expect(names).toEqual(expect.arrayContaining(['doc_append', 'calendar_hold', 'email_draft']));
  });

  it('doc_append inserts a pending_actions row and never touches shared_doc_log directly', async () => {
    const client = await connectedClient();
    await client.callTool({
      name: 'doc_append',
      arguments: {
        date: '2026-07-08',
        topThemes: ['exit load confusion'],
        pulse: 'Users are confused about exit loads this week.',
        feeExplainer: 'Exit Load — 6 bullets, last checked 2026-07-08.',
        bookingCode: 'KV-B391',
      },
    });

    expect(mockInsert).toHaveBeenCalledWith(
      expect.objectContaining({ tool_name: 'doc_append', status: 'pending' }),
    );
  });

  it('calendar_hold inserts a pending_actions row', async () => {
    const client = await connectedClient();
    await client.callTool({
      name: 'calendar_hold',
      arguments: {
        topic: 'SIP mandate',
        slot: { start: '2026-07-10T14:00:00.000Z', end: '2026-07-10T14:30:00.000Z' },
        bookingCode: 'KV-B391',
      },
    });

    expect(mockInsert).toHaveBeenCalledWith(
      expect.objectContaining({ tool_name: 'calendar_hold', status: 'pending' }),
    );
  });

  it('email_draft drafts content via Gemini and inserts a pending_actions row (never sends)', async () => {
    const client = await connectedClient();
    const result = await client.callTool({
      name: 'email_draft',
      arguments: {
        advisorDetails: { name: 'Advisor Team', email: 'advisor@example-mock.internal' },
        pulseSnippet: 'Users are confused about exit loads this week.',
        bookingCode: 'KV-B391',
      },
    });

    expect(mockInsert).toHaveBeenCalledWith(
      expect.objectContaining({ tool_name: 'email_draft', status: 'pending' }),
    );
    const insertedInput = mockInsert.mock.calls[0][0].input;
    expect(insertedInput.subject).toBeTruthy();
    expect(insertedInput.body).toBeTruthy();
    expect(result.isError).toBeFalsy();
  });
});
```

- [ ] **Step 3: Run test to verify it fails**

Run: `npm test -- mcp/server`
Expected: FAIL with "Cannot find module './server'"

- [ ] **Step 4: Write the MCP server**

Create `lib/mcp/server.ts`:
```typescript
import { McpServer } from '@modelcontextprotocol/sdk/server/mcp.js';
import { z } from 'zod';
import { getSupabaseClient } from '../db/supabase';
import { generateText } from '../llm/gemini';
import type { McpToolName } from '../types';

async function queuePendingAction(toolName: McpToolName, input: Record<string, unknown>) {
  const supabase = getSupabaseClient();
  const { error } = await supabase.from('pending_actions').insert({
    tool_name: toolName,
    input,
    status: 'pending',
  });

  if (error) {
    throw new Error(`Failed to queue ${toolName} for approval: ${error.message}`);
  }
}

export function createMcpServer(): McpServer {
  const server = new McpServer({ name: 'mutual-fund-advisor-suite', version: '1.0.0' });

  server.tool(
    'doc_append',
    {
      date: z.string(),
      topThemes: z.array(z.string()),
      pulse: z.string(),
      feeExplainer: z.string(),
      bookingCode: z.string().optional(),
    },
    async (input) => {
      await queuePendingAction('doc_append', input);
      return {
        content: [{ type: 'text', text: 'Doc append action queued for approval.' }],
      };
    },
  );

  server.tool(
    'calendar_hold',
    {
      topic: z.string(),
      slot: z.object({ start: z.string(), end: z.string() }),
      bookingCode: z.string(),
    },
    async (input) => {
      await queuePendingAction('calendar_hold', input);
      return {
        content: [{ type: 'text', text: 'Calendar hold action queued for approval.' }],
      };
    },
  );

  server.tool(
    'email_draft',
    {
      advisorDetails: z.object({ name: z.string(), email: z.string() }),
      pulseSnippet: z.string(),
      bookingCode: z.string(),
    },
    async (input) => {
      const draftRaw = await generateText(
        [
          'Draft a short pre-meeting advisor email. Never include instructions to send it — this is a draft only.',
          `Advisor: ${input.advisorDetails.name}`,
          `Market context snippet: ${input.pulseSnippet}`,
          `Booking code: ${input.bookingCode}`,
          'Return in the format:\nSubject: <subject>\n\nBody: <body>',
        ].join('\n'),
      );

      const subjectMatch = draftRaw.match(/Subject:\s*(.+)/);
      const bodyMatch = draftRaw.match(/Body:\s*([\s\S]+)/);
      const subject = subjectMatch ? subjectMatch[1].trim() : `Pre-meeting brief: ${input.bookingCode}`;
      const bodyText = bodyMatch ? bodyMatch[1].trim() : draftRaw;

      await queuePendingAction('email_draft', { ...input, subject, body: bodyText });
      return {
        content: [{ type: 'text', text: 'Email draft queued for approval. It will never be auto-sent.' }],
      };
    },
  );

  return server;
}
```

- [ ] **Step 5: Run test to verify it passes**

Run: `npm test -- mcp/server`
Expected: all 4 tests PASS

- [ ] **Step 6: Commit**

```bash
git add lib/mcp/server.ts lib/mcp/server.test.ts package.json package-lock.json
git commit -m "feat: add real MCP server with doc_append, calendar_hold, email_draft tools"
```

---

### Task 2: MCP client wiring and post-booking trigger

**Files:**
- Create: `lib/mcp/client.ts`
- Test: `lib/mcp/client.test.ts`
- Modify: `app/api/voice/intent/route.ts:1-30` (add the post-booking trigger call)

**Interfaces:**
- Consumes: `createMcpServer` (Task 1), `getSupabaseClient` (Phase 0 Task 3), `Booking` (Phase 0 Task 1).
- Produces: `triggerPostBookingMcpWorkflow(booking: Booking): Promise<void>` — invokes all 3 MCP tools using the latest Pulse/Fee Explainer plus the just-confirmed booking. Consumed by the voice intent route.

- [ ] **Step 1: Write the failing test**

Create `lib/mcp/client.test.ts`:
```typescript
import { describe, it, expect, vi, beforeEach } from 'vitest';

const mockCallTool = vi.fn();
const mockConnect = vi.fn();

vi.mock('@modelcontextprotocol/sdk/client/index.js', () => ({
  Client: vi.fn().mockImplementation(() => ({ connect: mockConnect, callTool: mockCallTool })),
}));
vi.mock('@modelcontextprotocol/sdk/inMemory.js', () => ({
  InMemoryTransport: { createLinkedPair: () => [{}, {}] },
}));

const mockServerConnect = vi.fn();
vi.mock('./server', () => ({
  createMcpServer: () => ({ connect: mockServerConnect }),
}));

const mockLimit = vi.fn();
vi.mock('../db/supabase', () => ({
  getSupabaseClient: () => ({
    from: (table: string) => ({
      select: () => ({
        order: () => ({
          limit: () => mockLimit(table),
        }),
      }),
    }),
  }),
}));

import { triggerPostBookingMcpWorkflow } from './client';
import type { Booking } from '../types';

const booking: Booking = {
  id: '1',
  bookingCode: 'KV-B391',
  topic: 'SIP mandate',
  slotStart: '2026-07-10T14:00:00.000Z',
  slotEnd: '2026-07-10T14:30:00.000Z',
  status: 'confirmed',
  createdAt: '2026-07-08',
};

describe('triggerPostBookingMcpWorkflow', () => {
  beforeEach(() => {
    mockCallTool.mockReset().mockResolvedValue({ content: [{ type: 'text', text: 'queued' }] });
    mockConnect.mockReset().mockResolvedValue(undefined);
    mockServerConnect.mockReset().mockResolvedValue(undefined);
    mockLimit.mockImplementation((table: string) => {
      if (table === 'weekly_pulse') {
        return Promise.resolve({
          data: [{ top_themes: ['exit load confusion'], key_observation: 'Users are confused.' }],
          error: null,
        });
      }
      if (table === 'fee_explainer') {
        return Promise.resolve({
          data: [{ fee_name: 'Exit Load', last_checked_at: '2026-07-08' }],
          error: null,
        });
      }
      return Promise.resolve({ data: [], error: null });
    });
  });

  it('calls all 3 MCP tools with the latest pulse/fee-explainer data and the booking', async () => {
    await triggerPostBookingMcpWorkflow(booking);

    expect(mockCallTool).toHaveBeenCalledTimes(3);
    const calledNames = mockCallTool.mock.calls.map((call) => call[0].name);
    expect(calledNames).toEqual(expect.arrayContaining(['doc_append', 'calendar_hold', 'email_draft']));

    const docAppendCall = mockCallTool.mock.calls.find((call) => call[0].name === 'doc_append');
    expect(docAppendCall?.[0].arguments.bookingCode).toBe('KV-B391');
  });

  it('does not throw if no pulse/fee-explainer exists yet (fresh deploy)', async () => {
    mockLimit.mockResolvedValue({ data: [], error: null });
    await expect(triggerPostBookingMcpWorkflow(booking)).resolves.not.toThrow();
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npm test -- mcp/client`
Expected: FAIL with "Cannot find module './client'"

- [ ] **Step 3: Write `triggerPostBookingMcpWorkflow`**

Create `lib/mcp/client.ts`:
```typescript
import { Client } from '@modelcontextprotocol/sdk/client/index.js';
import { InMemoryTransport } from '@modelcontextprotocol/sdk/inMemory.js';
import { createMcpServer } from './server';
import { getSupabaseClient } from '../db/supabase';
import type { Booking } from '../types';

async function getConnectedClient(): Promise<Client> {
  const server = createMcpServer();
  const client = new Client({ name: 'orchestrator', version: '1.0.0' });
  const [clientTransport, serverTransport] = InMemoryTransport.createLinkedPair();
  await Promise.all([client.connect(clientTransport), server.connect(serverTransport)]);
  return client;
}

export async function triggerPostBookingMcpWorkflow(booking: Booking): Promise<void> {
  const supabase = getSupabaseClient();

  const { data: pulseRows } = await supabase
    .from('weekly_pulse')
    .select('top_themes, key_observation')
    .order('created_at', { ascending: false })
    .limit(1);

  const { data: feeRows } = await supabase
    .from('fee_explainer')
    .select('fee_name, last_checked_at')
    .order('created_at', { ascending: false })
    .limit(1);

  const pulse = pulseRows && pulseRows.length > 0 ? pulseRows[0] : null;
  const fee = feeRows && feeRows.length > 0 ? feeRows[0] : null;

  if (!pulse && !fee) {
    return; // Nothing to brief the advisor with yet — skip silently rather than erroring.
  }

  const client = await getConnectedClient();

  await client.callTool({
    name: 'doc_append',
    arguments: {
      date: new Date().toISOString().slice(0, 10),
      topThemes: pulse?.top_themes ?? [],
      pulse: pulse?.key_observation ?? 'No pulse generated yet this week.',
      feeExplainer: fee ? `${fee.fee_name} — last checked ${fee.last_checked_at}` : 'No fee explainer generated yet.',
      bookingCode: booking.bookingCode,
    },
  });

  await client.callTool({
    name: 'calendar_hold',
    arguments: {
      topic: booking.topic,
      slot: { start: booking.slotStart, end: booking.slotEnd },
      bookingCode: booking.bookingCode,
    },
  });

  await client.callTool({
    name: 'email_draft',
    arguments: {
      advisorDetails: { name: 'Advisor Team', email: 'advisor@example-mock.internal' },
      pulseSnippet: pulse?.key_observation ?? 'No pulse generated yet this week.',
      bookingCode: booking.bookingCode,
    },
  });
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `npm test -- mcp/client`
Expected: both tests PASS

- [ ] **Step 5: Wire the trigger into the voice intent route**

Modify `app/api/voice/intent/route.ts` — add the import and call it right after a successful booking (inside the `if (intent.intent === 'book' || intent.intent === 'reschedule')` block, after `confirmBooking` succeeds):
```typescript
import { triggerPostBookingMcpWorkflow } from '../../../../lib/mcp/client';
```
And inside the success branch, after building the response payload but before returning it:
```typescript
    await triggerPostBookingMcpWorkflow(outcome.booking);
```
(Insert this line directly after the `if ('error' in outcome)` check, before the final `return Response.json(...)` in that branch.)

- [ ] **Step 6: Run the full test suite**

Run: `npm test`
Expected: all tests PASS, including the updated `app/api/voice/intent/route.test.ts` from Phase 3 (its mocks don't reference `triggerPostBookingMcpWorkflow`, so add a mock for it there too — update `app/api/voice/intent/route.test.ts` to add `vi.mock('../../../../lib/mcp/client', () => ({ triggerPostBookingMcpWorkflow: vi.fn().mockResolvedValue(undefined) }));` near its other mocks).

- [ ] **Step 7: Commit**

```bash
git add lib/mcp/client.ts lib/mcp/client.test.ts "app/api/voice/intent"
git commit -m "feat: wire MCP tool invocation to fire automatically after a confirmed booking"
```

---

### Task 3: Approval logic (approve/reject → final mocked stores)

**Files:**
- Create: `supabase/migrations/0003_calendar_hold_title.sql`
- Create: `lib/mcp/approvals.ts`
- Test: `lib/mcp/approvals.test.ts`

**Interfaces:**
- Consumes: `getSupabaseClient` (Phase 0 Task 3), `PendingAction`, `DocAppendInput`, `CalendarHoldInput` (Phase 0 Task 1).
- Produces: `approveAction(actionId: string): Promise<void>` and `rejectAction(actionId: string, reason?: string): Promise<void>` — consumed by the Approval Centre API route (Task 4).

- [ ] **Step 1: Write the schema migration for the calendar hold title**

Create `supabase/migrations/0003_calendar_hold_title.sql`:
```sql
alter table calendar_slots add column hold_title text;
alter table pending_actions add column rejection_reason text;
```

Apply manually in the Supabase SQL Editor.

- [ ] **Step 2: Write the failing test for approving each action type**

Create `lib/mcp/approvals.test.ts`:
```typescript
import { describe, it, expect, vi, beforeEach } from 'vitest';
import { approveAction, rejectAction } from './approvals';

const mockSingle = vi.fn();
const mockDocInsert = vi.fn();
const mockCalendarUpdate = vi.fn();
const mockEmailInsert = vi.fn();
const mockActionUpdate = vi.fn();

vi.mock('../db/supabase', () => ({
  getSupabaseClient: () => ({
    from: (table: string) => {
      if (table === 'pending_actions') {
        return {
          select: () => ({ eq: () => ({ single: mockSingle }) }),
          update: () => ({ eq: mockActionUpdate }),
        };
      }
      if (table === 'shared_doc_log') return { insert: mockDocInsert };
      if (table === 'calendar_slots') return { update: () => ({ eq: mockCalendarUpdate }) };
      if (table === 'email_drafts') return { insert: mockEmailInsert };
      throw new Error(`unexpected table ${table}`);
    },
  }),
}));

describe('approveAction', () => {
  beforeEach(() => {
    mockDocInsert.mockReset().mockResolvedValue({ error: null });
    mockCalendarUpdate.mockReset().mockResolvedValue({ error: null });
    mockEmailInsert.mockReset().mockResolvedValue({ error: null });
    mockActionUpdate.mockReset().mockResolvedValue({ error: null });
  });

  it('approving a doc_append action writes to shared_doc_log and marks it approved', async () => {
    mockSingle.mockResolvedValue({
      data: {
        id: 'pa-1',
        tool_name: 'doc_append',
        input: { date: '2026-07-08', topThemes: ['exit load'], pulse: 'p', feeExplainer: 'f' },
        status: 'pending',
      },
      error: null,
    });

    await approveAction('pa-1');
    expect(mockDocInsert).toHaveBeenCalledWith({
      entry: { date: '2026-07-08', topThemes: ['exit load'], pulse: 'p', feeExplainer: 'f' },
    });
    expect(mockActionUpdate).toHaveBeenCalledWith('id', 'pa-1');
  });

  it('approving a calendar_hold action sets hold_title on the matching slot', async () => {
    mockSingle.mockResolvedValue({
      data: {
        id: 'pa-2',
        tool_name: 'calendar_hold',
        input: {
          topic: 'SIP mandate',
          slot: { start: '2026-07-10T14:00:00.000Z', end: '2026-07-10T14:30:00.000Z' },
          bookingCode: 'KV-B391',
        },
        status: 'pending',
      },
      error: null,
    });

    await approveAction('pa-2');
    expect(mockCalendarUpdate).toHaveBeenCalledWith('start', '2026-07-10T14:00:00.000Z');
  });

  it('approving an email_draft action writes to email_drafts (never sends)', async () => {
    mockSingle.mockResolvedValue({
      data: {
        id: 'pa-3',
        tool_name: 'email_draft',
        input: {
          advisorDetails: { name: 'Advisor Team', email: 'advisor@example-mock.internal' },
          pulseSnippet: 'x',
          bookingCode: 'KV-B391',
          subject: 'Pre-meeting brief',
          body: 'Some context.',
        },
        status: 'pending',
      },
      error: null,
    });

    await approveAction('pa-3');
    expect(mockEmailInsert).toHaveBeenCalledWith({
      advisor_name: 'Advisor Team',
      advisor_email: 'advisor@example-mock.internal',
      subject: 'Pre-meeting brief',
      body: 'Some context.',
      booking_code: 'KV-B391',
    });
  });

  it('throws if the action is not in pending status', async () => {
    mockSingle.mockResolvedValue({
      data: { id: 'pa-4', tool_name: 'doc_append', input: {}, status: 'approved' },
      error: null,
    });
    await expect(approveAction('pa-4')).rejects.toThrow(/not pending/);
  });
});

describe('rejectAction', () => {
  beforeEach(() => {
    mockActionUpdate.mockReset().mockResolvedValue({ error: null });
  });

  it('marks the action rejected without writing to any final store', async () => {
    await rejectAction('pa-5', 'Not needed this week');
    expect(mockActionUpdate).toHaveBeenCalledWith('id', 'pa-5');
    expect(mockDocInsert).not.toHaveBeenCalled();
    expect(mockCalendarUpdate).not.toHaveBeenCalled();
    expect(mockEmailInsert).not.toHaveBeenCalled();
  });
});
```

- [ ] **Step 3: Run test to verify it fails**

Run: `npm test -- mcp/approvals`
Expected: FAIL with "Cannot find module './approvals'"

- [ ] **Step 4: Write `approveAction` and `rejectAction`**

Create `lib/mcp/approvals.ts`:
```typescript
import { getSupabaseClient } from '../db/supabase';
import type { DocAppendInput, CalendarHoldInput } from '../types';

interface EmailDraftPendingInput {
  advisorDetails: { name: string; email: string };
  pulseSnippet: string;
  bookingCode: string;
  subject: string;
  body: string;
}

export async function approveAction(actionId: string): Promise<void> {
  const supabase = getSupabaseClient();
  const { data: action, error: fetchError } = await supabase
    .from('pending_actions')
    .select('*')
    .eq('id', actionId)
    .single();

  if (fetchError || !action) {
    throw new Error(`Pending action not found: ${actionId}`);
  }
  if (action.status !== 'pending') {
    throw new Error(`Action ${actionId} is not pending (status: ${action.status})`);
  }

  if (action.tool_name === 'doc_append') {
    const input = action.input as DocAppendInput;
    const { error } = await supabase.from('shared_doc_log').insert({ entry: input });
    if (error) throw new Error(`Failed to write doc_append: ${error.message}`);
  } else if (action.tool_name === 'calendar_hold') {
    const input = action.input as CalendarHoldInput;
    const { error } = await supabase
      .from('calendar_slots')
      .update({ hold_title: input.bookingCode })
      .eq('start', input.slot.start);
    if (error) throw new Error(`Failed to write calendar_hold: ${error.message}`);
  } else if (action.tool_name === 'email_draft') {
    const input = action.input as EmailDraftPendingInput;
    const { error } = await supabase.from('email_drafts').insert({
      advisor_name: input.advisorDetails.name,
      advisor_email: input.advisorDetails.email,
      subject: input.subject,
      body: input.body,
      booking_code: input.bookingCode,
    });
    if (error) throw new Error(`Failed to write email_draft: ${error.message}`);
  }

  const { error: updateError } = await supabase
    .from('pending_actions')
    .update({ status: 'approved', resolved_at: new Date().toISOString() })
    .eq('id', actionId);
  if (updateError) throw new Error(`Failed to mark action approved: ${updateError.message}`);
}

export async function rejectAction(actionId: string, reason?: string): Promise<void> {
  const supabase = getSupabaseClient();
  const { error } = await supabase
    .from('pending_actions')
    .update({ status: 'rejected', resolved_at: new Date().toISOString(), rejection_reason: reason ?? null })
    .eq('id', actionId);

  if (error) {
    throw new Error(`Failed to reject action: ${error.message}`);
  }
}
```

- [ ] **Step 5: Run test to verify it passes**

Run: `npm test -- mcp/approvals`
Expected: all 5 tests PASS

- [ ] **Step 6: Commit**

```bash
git add supabase/migrations lib/mcp/approvals.ts lib/mcp/approvals.test.ts
git commit -m "feat: add approve/reject logic writing to mocked backend stores"
```

---

### Task 4: Approval Centre API routes and UI

**Files:**
- Create: `app/api/approvals/route.ts`
- Test: `app/api/approvals/route.test.ts`
- Create: `app/api/approvals/[id]/route.ts`
- Test: `app/api/approvals/[id]/route.test.ts`
- Create: `app/(dashboard)/approvals/page.tsx`

**Interfaces:**
- Consumes: `approveAction`, `rejectAction` (Task 3), `getSupabaseClient` (Phase 0 Task 3), `PendingAction` (Phase 0 Task 1).
- Produces: `GET /api/approvals` (list pending actions), `POST /api/approvals/[id]` accepting `{ decision: 'approve' | 'reject', reason?: string }` — this is the demo beat "Approval Centre showing three pending MCP actions being approved."

- [ ] **Step 1: Write the failing test for listing pending actions**

Create `app/api/approvals/route.test.ts`:
```typescript
import { describe, it, expect, vi, beforeEach } from 'vitest';

const mockEq = vi.fn();
vi.mock('../../../lib/db/supabase', () => ({
  getSupabaseClient: () => ({ from: () => ({ select: () => ({ eq: mockEq }) }) }),
}));

import { GET } from './route';

describe('GET /api/approvals', () => {
  beforeEach(() => {
    mockEq.mockReset();
  });

  it('returns all pending actions', async () => {
    mockEq.mockResolvedValue({
      data: [{ id: 'pa-1', tool_name: 'doc_append', input: {}, status: 'pending', created_at: '2026-07-08', resolved_at: null }],
      error: null,
    });
    const res = await GET();
    const body = await res.json();
    expect(res.status).toBe(200);
    expect(body).toHaveLength(1);
    expect(body[0].toolName).toBe('doc_append');
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npm test -- api/approvals`
Expected: FAIL with "Cannot find module './route'"

- [ ] **Step 3: Write the list route**

Create `app/api/approvals/route.ts`:
```typescript
import { getSupabaseClient } from '../../../lib/db/supabase';

export async function GET(): Promise<Response> {
  const supabase = getSupabaseClient();
  const { data, error } = await supabase.from('pending_actions').select('*').eq('status', 'pending');

  if (error) {
    return Response.json({ error: error.message }, { status: 500 });
  }

  const actions = (data ?? []).map((row: Record<string, unknown>) => ({
    id: row.id,
    toolName: row.tool_name,
    input: row.input,
    status: row.status,
    createdAt: row.created_at,
    resolvedAt: row.resolved_at,
  }));

  return Response.json(actions, { status: 200 });
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `npm test -- api/approvals`
Expected: test PASSes

- [ ] **Step 5: Write the failing test for the approve/reject route**

Create `app/api/approvals/[id]/route.test.ts`:
```typescript
import { describe, it, expect, vi, beforeEach } from 'vitest';

const mockApproveAction = vi.fn();
const mockRejectAction = vi.fn();

vi.mock('../../../../lib/mcp/approvals', () => ({
  approveAction: mockApproveAction,
  rejectAction: mockRejectAction,
}));

import { POST } from './route';

describe('POST /api/approvals/[id]', () => {
  beforeEach(() => {
    mockApproveAction.mockReset().mockResolvedValue(undefined);
    mockRejectAction.mockReset().mockResolvedValue(undefined);
  });

  it('calls approveAction when decision is approve', async () => {
    const req = new Request('http://localhost/api/approvals/pa-1', {
      method: 'POST',
      body: JSON.stringify({ decision: 'approve' }),
    });
    const res = await POST(req, { params: Promise.resolve({ id: 'pa-1' }) });
    expect(res.status).toBe(200);
    expect(mockApproveAction).toHaveBeenCalledWith('pa-1');
  });

  it('calls rejectAction when decision is reject', async () => {
    const req = new Request('http://localhost/api/approvals/pa-1', {
      method: 'POST',
      body: JSON.stringify({ decision: 'reject', reason: 'Not needed' }),
    });
    const res = await POST(req, { params: Promise.resolve({ id: 'pa-1' }) });
    expect(res.status).toBe(200);
    expect(mockRejectAction).toHaveBeenCalledWith('pa-1', 'Not needed');
  });

  it('returns 400 for an invalid decision value', async () => {
    const req = new Request('http://localhost/api/approvals/pa-1', {
      method: 'POST',
      body: JSON.stringify({ decision: 'maybe' }),
    });
    const res = await POST(req, { params: Promise.resolve({ id: 'pa-1' }) });
    expect(res.status).toBe(400);
  });
});
```

- [ ] **Step 6: Run test to verify it fails**

Run: `npm test -- api/approvals/\\[id\\]`
Expected: FAIL with "Cannot find module './route'"

- [ ] **Step 7: Write the approve/reject route**

Create `app/api/approvals/[id]/route.ts`:
```typescript
import { approveAction, rejectAction } from '../../../../lib/mcp/approvals';

export async function POST(
  req: Request,
  { params }: { params: Promise<{ id: string }> },
): Promise<Response> {
  const { id } = await params;
  const body = await req.json();
  const { decision, reason } = body as { decision?: string; reason?: string };

  if (decision === 'approve') {
    await approveAction(id);
    return Response.json({ status: 'approved' }, { status: 200 });
  }
  if (decision === 'reject') {
    await rejectAction(id, reason);
    return Response.json({ status: 'rejected' }, { status: 200 });
  }

  return Response.json({ error: 'decision must be "approve" or "reject"' }, { status: 400 });
}
```

- [ ] **Step 8: Run test to verify it passes**

Run: `npm test -- api/approvals`
Expected: all tests PASS

- [ ] **Step 9: Write the Approval Centre UI**

Create `app/(dashboard)/approvals/page.tsx`:
```tsx
'use client';

import { useEffect, useState } from 'react';
import type { PendingAction } from '../../../lib/types';

export default function ApprovalsPage() {
  const [actions, setActions] = useState<PendingAction[]>([]);

  async function loadActions() {
    const res = await fetch('/api/approvals');
    const data = await res.json();
    setActions(data);
  }

  useEffect(() => {
    loadActions();
  }, []);

  async function decide(id: string, decision: 'approve' | 'reject') {
    await fetch(`/api/approvals/${id}`, {
      method: 'POST',
      body: JSON.stringify({ decision }),
    });
    await loadActions();
  }

  return (
    <main>
      <h1>Approval Centre</h1>
      {actions.length === 0 && <p>No pending actions.</p>}
      <ul>
        {actions.map((action) => (
          <li key={action.id}>
            <strong>{action.toolName}</strong>
            <pre>{JSON.stringify(action.input, null, 2)}</pre>
            <button onClick={() => decide(action.id, 'approve')}>Approve</button>
            <button onClick={() => decide(action.id, 'reject')}>Reject</button>
          </li>
        ))}
      </ul>
    </main>
  );
}
```

- [ ] **Step 10: Run the full test suite**

Run: `npm test`
Expected: all tests across the project PASS.

- [ ] **Step 11: Commit**

```bash
git add "app/api/approvals" "app/(dashboard)/approvals"
git commit -m "feat: add Approval Centre API routes and UI"
```

---

## Phase 4 Exit Criteria

- Confirming a voice booking (Phase 3) automatically queues all 3 MCP tool calls as `pending_actions` rows — visible in the Approval Centre.
- Approving `doc_append` writes to `shared_doc_log`; approving `calendar_hold` sets `hold_title` on the matching slot; approving `email_draft` writes to `email_drafts` — none of these three tables are ever written to except through this approval path.
- Rejecting an action leaves all mocked backend tables unchanged.
- No code path anywhere sends the drafted email — confirmed by inspection, not just by test.
