# Phase 3: Voice Appointment Scheduler — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the voice booking flow end-to-end: browser mic capture → Groq STT → Gemini intent parsing against a mock calendar → confirmed booking with a generated Booking Code read aloud, with a greeting that dynamically references the current week's top Pulse theme and no PII ever stored or repeated.

**Architecture:** Two separate API routes (transcribe, then intent+booking) rather than one chained call, to stay well inside Vercel's function timeout. Calendar and booking state live in Supabase; slot matching and greeting-building are pure functions for easy testing; Gemini classifies intent as JSON.

**Tech Stack:** Groq Whisper (via Phase 0's wrapper), Gemini Flash (via Phase 0's wrapper), Supabase, browser `MediaRecorder` + `speechSynthesis`.

## Global Constraints

(Repeated from prior phases — every task's requirements implicitly include this section.)

- Booking Code pattern: `KV-B` followed by exactly 3 digits (e.g. `KV-B391`), generated on confirmation and read aloud.
- The voice agent's greeting must dynamically reference the current week's top Pulse theme.
- No PII is captured on the call; volunteered PII is deflected to a secure link, never stored or echoed.
- Mock calendar slots are acceptable — no real calendar system integration.
- Uses the shared `containsPii` utility from Phase 2 Task 1 — do not reimplement PII detection here.

---

### Task 1: Booking code generation

**Files:**
- Create: `lib/voice/booking-code.ts`
- Test: `lib/voice/booking-code.test.ts`

**Interfaces:**
- Consumes: `getSupabaseClient` (Phase 0 Task 3).
- Produces: `generateBookingCode(): string` and `createUniqueBookingCode(): Promise<string>` — consumed by Task 4 (booking orchestration).

- [ ] **Step 1: Write the failing test for the code format**

Create `lib/voice/booking-code.test.ts`:
```typescript
import { describe, it, expect } from 'vitest';
import { generateBookingCode } from './booking-code';

describe('generateBookingCode', () => {
  it('matches the KV-B### pattern', () => {
    for (let i = 0; i < 20; i++) {
      expect(generateBookingCode()).toMatch(/^KV-B\d{3}$/);
    }
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npm test -- booking-code`
Expected: FAIL with "Cannot find module './booking-code'"

- [ ] **Step 3: Write `generateBookingCode`**

Create `lib/voice/booking-code.ts`:
```typescript
export function generateBookingCode(): string {
  const digits = Math.floor(100 + Math.random() * 900);
  return `KV-B${digits}`;
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `npm test -- booking-code`
Expected: test PASSes

- [ ] **Step 5: Write the failing test for uniqueness retry**

Add to `lib/voice/booking-code.test.ts`:
```typescript
import { vi, beforeEach } from 'vitest';
import { createUniqueBookingCode } from './booking-code';

const mockSelect = vi.fn();
vi.mock('../db/supabase', () => ({
  getSupabaseClient: () => ({ from: () => ({ select: () => ({ eq: mockSelect }) }) }),
}));

describe('createUniqueBookingCode', () => {
  beforeEach(() => {
    mockSelect.mockReset();
    vi.spyOn(Math, 'random')
      .mockReturnValueOnce(0.1) // -> KV-B190 (collides)
      .mockReturnValueOnce(0.5); // -> KV-B550 (unique)
  });

  it('retries when a generated code already exists, then returns a unique one', async () => {
    mockSelect
      .mockResolvedValueOnce({ data: [{ id: '1' }], error: null }) // collision
      .mockResolvedValueOnce({ data: [], error: null }); // unique

    const code = await createUniqueBookingCode();
    expect(code).toMatch(/^KV-B\d{3}$/);
    expect(mockSelect).toHaveBeenCalledTimes(2);
  });
});
```

- [ ] **Step 6: Run test to verify it fails**

Run: `npm test -- booking-code`
Expected: FAIL — `createUniqueBookingCode` is not exported

- [ ] **Step 7: Write `createUniqueBookingCode`**

Append to `lib/voice/booking-code.ts`:
```typescript
import { getSupabaseClient } from '../db/supabase';

export async function createUniqueBookingCode(): Promise<string> {
  const supabase = getSupabaseClient();

  for (let attempt = 0; attempt < 10; attempt++) {
    const code = generateBookingCode();
    const { data } = await supabase.from('bookings').select('id').eq('booking_code', code);
    if (!data || data.length === 0) {
      return code;
    }
  }

  throw new Error('Failed to generate a unique booking code after 10 attempts');
}
```

- [ ] **Step 8: Run test to verify it passes**

Run: `npm test -- booking-code`
Expected: all tests PASS

- [ ] **Step 9: Commit**

```bash
git add lib/voice/booking-code.ts lib/voice/booking-code.test.ts
git commit -m "feat: add unique booking code generator"
```

---

### Task 2: Mock calendar slot management

**Files:**
- Create: `lib/voice/calendar.ts`
- Test: `lib/voice/calendar.test.ts`
- Create: `scripts/seed-calendar.ts`

**Interfaces:**
- Consumes: `getSupabaseClient` (Phase 0 Task 3), `CalendarSlot` (Phase 0 Task 1).
- Produces: `getAvailableSlots(): Promise<CalendarSlot[]>`, `findBestMatchingSlot(slots: CalendarSlot[], preferredDay: string | null, preferredTimeOfDay: string | null): CalendarSlot | null`, `holdSlot(slotId: string): Promise<void>` — consumed by Task 4 (booking orchestration).

- [ ] **Step 1: Write the failing test for slot matching (pure function)**

Create `lib/voice/calendar.test.ts`:
```typescript
import { describe, it, expect } from 'vitest';
import { findBestMatchingSlot } from './calendar';
import type { CalendarSlot } from '../types';

function slot(id: string, isoStart: string): CalendarSlot {
  return { id, start: isoStart, end: isoStart, isAvailable: true };
}

describe('findBestMatchingSlot', () => {
  const slots: CalendarSlot[] = [
    slot('1', '2026-07-10T09:00:00.000Z'), // Friday morning
    slot('2', '2026-07-10T14:00:00.000Z'), // Friday afternoon
    slot('3', '2026-07-13T14:00:00.000Z'), // Monday afternoon
  ];

  it('matches a slot on the preferred day and time of day', () => {
    const result = findBestMatchingSlot(slots, 'Friday', 'afternoon');
    expect(result?.id).toBe('2');
  });

  it('returns the first available slot when no preference is given', () => {
    const result = findBestMatchingSlot(slots, null, null);
    expect(result?.id).toBe('1');
  });

  it('returns null when no slot matches the preferred day', () => {
    const result = findBestMatchingSlot(slots, 'Sunday', 'afternoon');
    expect(result).toBeNull();
  });

  it('ignores slots marked unavailable', () => {
    const withOneTaken = [{ ...slots[0], isAvailable: false }, slots[1], slots[2]];
    const result = findBestMatchingSlot(withOneTaken, null, null);
    expect(result?.id).toBe('2');
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npm test -- calendar`
Expected: FAIL with "Cannot find module './calendar'"

- [ ] **Step 3: Write `findBestMatchingSlot`**

Create `lib/voice/calendar.ts`:
```typescript
import type { CalendarSlot } from '../types';

const DAY_NAMES = ['sunday', 'monday', 'tuesday', 'wednesday', 'thursday', 'friday', 'saturday'];

function matchesDay(slot: CalendarSlot, preferredDay: string | null): boolean {
  if (!preferredDay) return true;
  const dayIndex = new Date(slot.start).getUTCDay();
  return DAY_NAMES[dayIndex] === preferredDay.toLowerCase();
}

function matchesTimeOfDay(slot: CalendarSlot, preferredTimeOfDay: string | null): boolean {
  if (!preferredTimeOfDay) return true;
  const hour = new Date(slot.start).getUTCHours();
  if (preferredTimeOfDay.toLowerCase() === 'morning') return hour < 12;
  if (preferredTimeOfDay.toLowerCase() === 'afternoon') return hour >= 12 && hour < 17;
  if (preferredTimeOfDay.toLowerCase() === 'evening') return hour >= 17;
  return true;
}

export function findBestMatchingSlot(
  slots: CalendarSlot[],
  preferredDay: string | null,
  preferredTimeOfDay: string | null,
): CalendarSlot | null {
  const available = slots.filter((s) => s.isAvailable);
  const match = available.find(
    (s) => matchesDay(s, preferredDay) && matchesTimeOfDay(s, preferredTimeOfDay),
  );
  return match ?? (preferredDay || preferredTimeOfDay ? null : available[0] ?? null);
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `npm test -- calendar`
Expected: all 4 tests PASS

- [ ] **Step 5: Write the failing tests for `getAvailableSlots` and `holdSlot`**

Add to `lib/voice/calendar.test.ts`:
```typescript
import { vi, beforeEach } from 'vitest';
import { getAvailableSlots, holdSlot } from './calendar';

const mockEq = vi.fn();
const mockUpdate = vi.fn();

vi.mock('../db/supabase', () => ({
  getSupabaseClient: () => ({
    from: () => ({
      select: () => ({ eq: mockEq }),
      update: () => ({ eq: mockUpdate }),
    }),
  }),
}));

describe('getAvailableSlots', () => {
  beforeEach(() => {
    mockEq.mockReset();
  });

  it('returns only slots where is_available is true, mapped to CalendarSlot', async () => {
    mockEq.mockResolvedValue({
      data: [{ id: '1', start: '2026-07-10T09:00:00.000Z', end: '2026-07-10T09:30:00.000Z', is_available: true }],
      error: null,
    });
    const result = await getAvailableSlots();
    expect(result).toEqual([
      { id: '1', start: '2026-07-10T09:00:00.000Z', end: '2026-07-10T09:30:00.000Z', isAvailable: true },
    ]);
  });
});

describe('holdSlot', () => {
  beforeEach(() => {
    mockUpdate.mockReset().mockResolvedValue({ error: null });
  });

  it('marks the slot unavailable', async () => {
    await holdSlot('1');
    expect(mockUpdate).toHaveBeenCalledWith('id', '1');
  });

  it('throws if the update errors', async () => {
    mockUpdate.mockResolvedValue({ error: { message: 'update failed' } });
    await expect(holdSlot('1')).rejects.toThrow(/update failed/);
  });
});
```

- [ ] **Step 6: Run test to verify it fails**

Run: `npm test -- calendar`
Expected: FAIL — `getAvailableSlots`/`holdSlot` not exported

- [ ] **Step 7: Write `getAvailableSlots` and `holdSlot`**

Append to `lib/voice/calendar.ts`:
```typescript
import { getSupabaseClient } from '../db/supabase';

export async function getAvailableSlots(): Promise<CalendarSlot[]> {
  const supabase = getSupabaseClient();
  const { data, error } = await supabase.from('calendar_slots').select('*').eq('is_available', true);

  if (error) {
    throw new Error(`Failed to fetch calendar slots: ${error.message}`);
  }

  return (data ?? []).map((row: Record<string, unknown>) => ({
    id: row.id as string,
    start: row.start as string,
    end: row.end as string,
    isAvailable: row.is_available as boolean,
  }));
}

export async function holdSlot(slotId: string): Promise<void> {
  const supabase = getSupabaseClient();
  const { error } = await supabase.from('calendar_slots').update({ is_available: false }).eq('id', slotId);

  if (error) {
    throw new Error(`Failed to hold calendar slot: ${error.message}`);
  }
}
```

- [ ] **Step 8: Run test to verify it passes**

Run: `npm test -- calendar`
Expected: all 6 tests PASS

- [ ] **Step 9: Write the calendar seed script**

Create `scripts/seed-calendar.ts`:
```typescript
import { getSupabaseClient } from '../lib/db/supabase';

async function main() {
  const supabase = getSupabaseClient();
  const slots = [];
  const now = new Date();

  for (let day = 1; day <= 10; day++) {
    for (const hour of [9, 11, 14, 16]) {
      const start = new Date(now);
      start.setDate(start.getDate() + day);
      start.setHours(hour, 0, 0, 0);
      const end = new Date(start);
      end.setMinutes(30);
      slots.push({ start: start.toISOString(), end: end.toISOString(), is_available: true });
    }
  }

  const { error } = await supabase.from('calendar_slots').insert(slots);
  if (error) {
    throw new Error(`Failed to seed calendar: ${error.message}`);
  }
  console.log(`Seeded ${slots.length} mock calendar slots.`);
}

main().catch((err) => {
  console.error(err);
  process.exit(1);
});
```

Add to `package.json` scripts: `"seed:calendar": "tsx scripts/seed-calendar.ts"`.

Run: `npm run seed:calendar`
Expected: `Seeded 40 mock calendar slots.`

- [ ] **Step 10: Commit**

```bash
git add lib/voice/calendar.ts lib/voice/calendar.test.ts scripts/seed-calendar.ts package.json
git commit -m "feat: add mock calendar slot management and seed script"
```

---

### Task 3: Voice intent parsing

**Files:**
- Create: `lib/voice/intent.ts`
- Test: `lib/voice/intent.test.ts`

**Interfaces:**
- Consumes: `generateText` (Phase 0 Task 4), `containsPii` (Phase 2 Task 1), `VoiceIntentResult` (Phase 0 Task 1).
- Produces: `parseVoiceIntent(transcript: string): Promise<VoiceIntentResult>` — consumed by Task 4 (booking orchestration) and the API route (Task 5).

- [ ] **Step 1: Write the failing test**

Create `lib/voice/intent.test.ts`:
```typescript
import { describe, it, expect, vi, beforeEach } from 'vitest';

const mockGenerateText = vi.fn();
vi.mock('../llm/gemini', () => ({ generateText: mockGenerateText }));

import { parseVoiceIntent } from './intent';

describe('parseVoiceIntent', () => {
  beforeEach(() => {
    mockGenerateText.mockReset();
  });

  it('classifies a booking request and extracts topic/preferences', async () => {
    mockGenerateText.mockResolvedValue(
      JSON.stringify({
        intent: 'book',
        topic: 'SIP mandate',
        preferredDay: 'Friday',
        preferredTimeOfDay: 'afternoon',
      }),
    );
    const result = await parseVoiceIntent('I want to book a call about my SIP mandate for Friday afternoon.');
    expect(result.intent).toBe('book');
    expect(result.topic).toBe('SIP mandate');
    expect(result.containsPii).toBe(false);
  });

  it('flags containsPii true when the transcript has a phone number, independent of the model output', async () => {
    mockGenerateText.mockResolvedValue(
      JSON.stringify({ intent: 'book', topic: 'SIP mandate', preferredDay: null, preferredTimeOfDay: null }),
    );
    const result = await parseVoiceIntent('Book me for Friday, my number is 9876543210');
    expect(result.containsPii).toBe(true);
  });

  it('classifies a prep-question intent', async () => {
    mockGenerateText.mockResolvedValue(
      JSON.stringify({ intent: 'prep_question', topic: null, preferredDay: null, preferredTimeOfDay: null }),
    );
    const result = await parseVoiceIntent('What should I prepare for my call?');
    expect(result.intent).toBe('prep_question');
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npm test -- voice/intent`
Expected: FAIL with "Cannot find module './intent'"

- [ ] **Step 3: Write `parseVoiceIntent`**

Create `lib/voice/intent.ts`:
```typescript
import { generateText } from '../llm/gemini';
import { containsPii } from '../shared/pii';
import type { VoiceIntentResult } from '../types';

function extractJson(raw: string): {
  intent: string;
  topic: string | null;
  preferredDay: string | null;
  preferredTimeOfDay: string | null;
} {
  const match = raw.match(/\{[\s\S]*\}/);
  if (!match) {
    throw new Error('No JSON object found in intent classification output');
  }
  return JSON.parse(match[0]);
}

export async function parseVoiceIntent(transcript: string): Promise<VoiceIntentResult> {
  const prompt = [
    'Classify the intent of this voice transcript from a mutual fund advisor scheduling assistant.',
    'Return ONLY a JSON object with keys: intent (one of "book", "reschedule", "prep_question", "other"),',
    'topic (string or null), preferredDay (string or null, e.g. "Friday"), preferredTimeOfDay (string or null, "morning"/"afternoon"/"evening").',
    `Transcript: ${transcript}`,
  ].join('\n');

  const raw = await generateText(prompt);
  const parsed = extractJson(raw);

  return {
    intent: parsed.intent as VoiceIntentResult['intent'],
    topic: parsed.topic,
    preferredDay: parsed.preferredDay,
    preferredTimeOfDay: parsed.preferredTimeOfDay,
    containsPii: containsPii(transcript),
  };
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `npm test -- voice/intent`
Expected: all 3 tests PASS

- [ ] **Step 5: Commit**

```bash
git add lib/voice/intent.ts lib/voice/intent.test.ts
git commit -m "feat: add voice intent parsing with PII detection"
```

---

### Task 4: Booking orchestration and dynamic greeting

**Files:**
- Create: `lib/voice/booking.ts`
- Test: `lib/voice/booking.test.ts`

**Interfaces:**
- Consumes: `findBestMatchingSlot`, `getAvailableSlots`, `holdSlot` (Task 2), `createUniqueBookingCode` (Task 1), `VoiceIntentResult`, `Booking`, `WeeklyPulse` (Phase 0 Task 1), `getSupabaseClient` (Phase 0 Task 3).
- Produces: `buildGreeting(topTheme: string | null): string`, `confirmBooking(intent: VoiceIntentResult): Promise<{ booking: Booking; confirmationText: string } | { error: string }>` — consumed by the API route (Task 5).

- [ ] **Step 1: Write the failing test for `buildGreeting`**

Create `lib/voice/booking.test.ts`:
```typescript
import { describe, it, expect } from 'vitest';
import { buildGreeting } from './booking';

describe('buildGreeting', () => {
  it('references the top theme when one is provided', () => {
    const greeting = buildGreeting('exit load confusion');
    expect(greeting).toContain('exit load confusion');
  });

  it('falls back to a generic greeting when no top theme is available', () => {
    const greeting = buildGreeting(null);
    expect(greeting.length).toBeGreaterThan(0);
    expect(greeting).not.toContain('null');
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npm test -- voice/booking`
Expected: FAIL with "Cannot find module './booking'"

- [ ] **Step 3: Write `buildGreeting`**

Create `lib/voice/booking.ts`:
```typescript
export function buildGreeting(topTheme: string | null): string {
  if (topTheme) {
    return `Hi! Many users are asking about ${topTheme} this week — I can book a slot for that. How can I help?`;
  }
  return "Hi! I'm here to help you book, reschedule, or prepare for an advisor call. How can I help?";
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `npm test -- voice/booking`
Expected: both tests PASS

- [ ] **Step 5: Write the failing test for `confirmBooking`**

Add to `lib/voice/booking.test.ts`:
```typescript
import { vi, beforeEach } from 'vitest';
import { confirmBooking } from './booking';
import type { VoiceIntentResult } from '../types';

const mockGetAvailableSlots = vi.fn();
const mockHoldSlot = vi.fn();
const mockCreateUniqueBookingCode = vi.fn();
const mockInsert = vi.fn();

vi.mock('./calendar', () => ({
  getAvailableSlots: mockGetAvailableSlots,
  holdSlot: mockHoldSlot,
  findBestMatchingSlot: (slots: any, day: any, time: any) =>
    slots.length > 0 ? slots[0] : null,
}));
vi.mock('./booking-code', () => ({ createUniqueBookingCode: mockCreateUniqueBookingCode }));
vi.mock('../db/supabase', () => ({
  getSupabaseClient: () => ({ from: () => ({ insert: mockInsert }) }),
}));

describe('confirmBooking', () => {
  const bookIntent: VoiceIntentResult = {
    intent: 'book',
    topic: 'SIP mandate',
    preferredDay: 'Friday',
    preferredTimeOfDay: 'afternoon',
    containsPii: false,
  };

  beforeEach(() => {
    mockGetAvailableSlots.mockReset();
    mockHoldSlot.mockReset().mockResolvedValue(undefined);
    mockCreateUniqueBookingCode.mockReset().mockResolvedValue('KV-B391');
    mockInsert.mockReset().mockResolvedValue({ error: null });
  });

  it('confirms a booking when a matching slot exists', async () => {
    mockGetAvailableSlots.mockResolvedValue([
      { id: 's1', start: '2026-07-10T14:00:00.000Z', end: '2026-07-10T14:30:00.000Z', isAvailable: true },
    ]);

    const result = await confirmBooking(bookIntent);
    expect('booking' in result).toBe(true);
    if ('booking' in result) {
      expect(result.booking.bookingCode).toBe('KV-B391');
      expect(result.confirmationText).toContain('KV-B391');
    }
    expect(mockHoldSlot).toHaveBeenCalledWith('s1');
  });

  it('returns an error when no slots are available', async () => {
    mockGetAvailableSlots.mockResolvedValue([]);
    const result = await confirmBooking(bookIntent);
    expect('error' in result).toBe(true);
  });

  it('deflects instead of storing PII when the intent flagged PII', async () => {
    mockGetAvailableSlots.mockResolvedValue([
      { id: 's1', start: '2026-07-10T14:00:00.000Z', end: '2026-07-10T14:30:00.000Z', isAvailable: true },
    ]);
    const result = await confirmBooking({ ...bookIntent, containsPii: true });
    if ('booking' in result) {
      expect(result.confirmationText).toMatch(/secure/i);
    }
  });
});
```

- [ ] **Step 6: Run test to verify it fails**

Run: `npm test -- voice/booking`
Expected: FAIL — `confirmBooking` is not exported

- [ ] **Step 7: Write `confirmBooking`**

Append to `lib/voice/booking.ts`:
```typescript
import { getAvailableSlots, holdSlot, findBestMatchingSlot } from './calendar';
import { createUniqueBookingCode } from './booking-code';
import { getSupabaseClient } from '../db/supabase';
import type { VoiceIntentResult, Booking } from '../types';

export async function confirmBooking(
  intent: VoiceIntentResult,
): Promise<{ booking: Booking; confirmationText: string } | { error: string }> {
  const slots = await getAvailableSlots();
  const slot = findBestMatchingSlot(slots, intent.preferredDay, intent.preferredTimeOfDay);

  if (!slot) {
    return { error: 'No matching slots are available. Would you like a different day or time?' };
  }

  await holdSlot(slot.id);
  const bookingCode = await createUniqueBookingCode();

  const supabase = getSupabaseClient();
  const { error } = await supabase.from('bookings').insert({
    booking_code: bookingCode,
    topic: intent.topic ?? 'General advisor call',
    slot_start: slot.start,
    slot_end: slot.end,
    status: 'confirmed',
  });

  if (error) {
    throw new Error(`Failed to create booking: ${error.message}`);
  }

  const booking: Booking = {
    id: '',
    bookingCode,
    topic: intent.topic ?? 'General advisor call',
    slotStart: slot.start,
    slotEnd: slot.end,
    status: 'confirmed',
    createdAt: new Date().toISOString(),
  };

  const piiNote = intent.containsPii
    ? ' For your security, please share any personal details through the secure portal link, not this call.'
    : '';

  return {
    booking,
    confirmationText: `Your booking is confirmed. Your Booking Code is ${bookingCode}.${piiNote}`,
  };
}
```

- [ ] **Step 8: Run test to verify it passes**

Run: `npm test -- voice/booking`
Expected: all 5 tests PASS

- [ ] **Step 9: Commit**

```bash
git add lib/voice/booking.ts lib/voice/booking.test.ts
git commit -m "feat: add booking orchestration with dynamic greeting and PII deflection"
```

---

### Task 5: Voice API routes

**Files:**
- Create: `app/api/voice/transcribe/route.ts`
- Test: `app/api/voice/transcribe/route.test.ts`
- Create: `app/api/voice/intent/route.ts`
- Test: `app/api/voice/intent/route.test.ts`

**Interfaces:**
- Consumes: `transcribeAudio` (Phase 0 Task 4), `parseVoiceIntent` (Task 3), `confirmBooking`, `buildGreeting` (Task 4), `getSupabaseClient` (Phase 0 Task 3, to read the latest `weekly_pulse` row for the greeting).
- Produces: `POST /api/voice/transcribe` accepting `multipart/form-data` audio, returning `{ transcript: string }`; `POST /api/voice/intent` accepting `{ transcript: string }`, returning `{ intent: VoiceIntentResult, greeting: string, booking?: Booking, confirmationText?: string, error?: string }` — consumed by the Scheduler UI (Task 6).

- [ ] **Step 1: Write the failing test for the transcribe route**

Create `app/api/voice/transcribe/route.test.ts`:
```typescript
import { describe, it, expect, vi, beforeEach } from 'vitest';

const mockTranscribeAudio = vi.fn();
vi.mock('../../../../lib/voice/groq', () => ({ transcribeAudio: mockTranscribeAudio }));

import { POST } from './route';

describe('POST /api/voice/transcribe', () => {
  beforeEach(() => {
    mockTranscribeAudio.mockReset();
  });

  it('returns 400 when no audio file is provided', async () => {
    const formData = new FormData();
    const req = new Request('http://localhost/api/voice/transcribe', { method: 'POST', body: formData });
    const res = await POST(req);
    expect(res.status).toBe(400);
  });

  it('returns the transcript for a provided audio file', async () => {
    mockTranscribeAudio.mockResolvedValue('I want to book a call about my SIP mandate.');
    const formData = new FormData();
    formData.append('audio', new Blob(['fake-audio'], { type: 'audio/webm' }), 'audio.webm');
    const req = new Request('http://localhost/api/voice/transcribe', { method: 'POST', body: formData });
    const res = await POST(req);
    const body = await res.json();
    expect(res.status).toBe(200);
    expect(body.transcript).toBe('I want to book a call about my SIP mandate.');
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npm test -- api/voice/transcribe`
Expected: FAIL with "Cannot find module './route'"

- [ ] **Step 3: Write the transcribe route**

Create `app/api/voice/transcribe/route.ts`:
```typescript
import { transcribeAudio } from '../../../../lib/voice/groq';

export async function POST(req: Request): Promise<Response> {
  const formData = await req.formData();
  const audio = formData.get('audio');

  if (!audio || !(audio instanceof Blob)) {
    return Response.json({ error: 'audio file is required' }, { status: 400 });
  }

  const buffer = Buffer.from(await audio.arrayBuffer());
  const transcript = await transcribeAudio(buffer);

  return Response.json({ transcript }, { status: 200 });
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `npm test -- api/voice/transcribe`
Expected: both tests PASS

- [ ] **Step 5: Write the failing test for the intent route**

Create `app/api/voice/intent/route.test.ts`:
```typescript
import { describe, it, expect, vi, beforeEach } from 'vitest';

const mockParseVoiceIntent = vi.fn();
const mockConfirmBooking = vi.fn();
const mockBuildGreeting = vi.fn();
const mockSelect = vi.fn();

vi.mock('../../../../lib/voice/intent', () => ({ parseVoiceIntent: mockParseVoiceIntent }));
vi.mock('../../../../lib/voice/booking', () => ({
  confirmBooking: mockConfirmBooking,
  buildGreeting: mockBuildGreeting,
}));
vi.mock('../../../../lib/db/supabase', () => ({
  getSupabaseClient: () => ({
    from: () => ({
      select: () => ({
        order: () => ({ limit: mockSelect }),
      }),
    }),
  }),
}));

import { POST } from './route';

describe('POST /api/voice/intent', () => {
  beforeEach(() => {
    mockParseVoiceIntent.mockReset();
    mockConfirmBooking.mockReset();
    mockBuildGreeting.mockReset().mockReturnValue('Hi! How can I help?');
    mockSelect.mockReset().mockResolvedValue({ data: [{ top_themes: ['exit load confusion'] }], error: null });
  });

  it('returns a greeting and parsed intent, confirming a booking for book intent', async () => {
    mockParseVoiceIntent.mockResolvedValue({
      intent: 'book',
      topic: 'SIP mandate',
      preferredDay: 'Friday',
      preferredTimeOfDay: 'afternoon',
      containsPii: false,
    });
    mockConfirmBooking.mockResolvedValue({
      booking: { id: '', bookingCode: 'KV-B391', topic: 'SIP mandate', slotStart: '', slotEnd: '', status: 'confirmed', createdAt: '' },
      confirmationText: 'Your Booking Code is KV-B391.',
    });

    const req = new Request('http://localhost/api/voice/intent', {
      method: 'POST',
      body: JSON.stringify({ transcript: 'I want to book a call about my SIP mandate.' }),
    });
    const res = await POST(req);
    const body = await res.json();

    expect(res.status).toBe(200);
    expect(body.booking.bookingCode).toBe('KV-B391');
    expect(body.greeting).toBe('Hi! How can I help?');
  });

  it('does not call confirmBooking for a prep_question intent', async () => {
    mockParseVoiceIntent.mockResolvedValue({
      intent: 'prep_question',
      topic: null,
      preferredDay: null,
      preferredTimeOfDay: null,
      containsPii: false,
    });

    const req = new Request('http://localhost/api/voice/intent', {
      method: 'POST',
      body: JSON.stringify({ transcript: 'What should I prepare for my call?' }),
    });
    const res = await POST(req);
    expect(res.status).toBe(200);
    expect(mockConfirmBooking).not.toHaveBeenCalled();
  });
});
```

- [ ] **Step 6: Run test to verify it fails**

Run: `npm test -- api/voice/intent`
Expected: FAIL with "Cannot find module './route'"

- [ ] **Step 7: Write the intent route**

Create `app/api/voice/intent/route.ts`:
```typescript
import { parseVoiceIntent } from '../../../../lib/voice/intent';
import { confirmBooking, buildGreeting } from '../../../../lib/voice/booking';
import { getSupabaseClient } from '../../../../lib/db/supabase';

export async function POST(req: Request): Promise<Response> {
  const body = await req.json();
  const { transcript } = body as { transcript?: string };

  if (!transcript) {
    return Response.json({ error: 'transcript is required' }, { status: 400 });
  }

  const supabase = getSupabaseClient();
  const { data: pulseRows } = await supabase
    .from('weekly_pulse')
    .select('top_themes')
    .order('created_at', { ascending: false })
    .limit(1);

  const topTheme = pulseRows && pulseRows.length > 0 ? pulseRows[0].top_themes[0] : null;
  const greeting = buildGreeting(topTheme ?? null);
  const intent = await parseVoiceIntent(transcript);

  if (intent.intent === 'book' || intent.intent === 'reschedule') {
    const outcome = await confirmBooking(intent);
    if ('error' in outcome) {
      return Response.json({ intent, greeting, error: outcome.error }, { status: 200 });
    }
    return Response.json(
      { intent, greeting, booking: outcome.booking, confirmationText: outcome.confirmationText },
      { status: 200 },
    );
  }

  return Response.json({ intent, greeting }, { status: 200 });
}
```

- [ ] **Step 8: Run test to verify it passes**

Run: `npm test -- api/voice/intent`
Expected: both tests PASS

- [ ] **Step 9: Commit**

```bash
git add "app/api/voice"
git commit -m "feat: add voice transcribe and intent API routes"
```

---

### Task 6: Scheduler UI (mic capture, live transcript, TTS)

**Files:**
- Create: `app/(dashboard)/scheduler/page.tsx`

**Interfaces:**
- Consumes: `POST /api/voice/transcribe`, `POST /api/voice/intent` (Task 5).
- Produces: the Scheduler view required by the spec — microphone button, live transcript, booking confirmation with Booking Code.

- [ ] **Step 1: Write the Scheduler page**

Create `app/(dashboard)/scheduler/page.tsx`:
```tsx
'use client';

import { useRef, useState } from 'react';

export default function SchedulerPage() {
  const [transcript, setTranscript] = useState('');
  const [greeting, setGreeting] = useState('');
  const [confirmationText, setConfirmationText] = useState('');
  const [error, setError] = useState('');
  const [recording, setRecording] = useState(false);
  const mediaRecorderRef = useRef<MediaRecorder | null>(null);
  const chunksRef = useRef<Blob[]>([]);

  function speak(text: string) {
    if (typeof window !== 'undefined' && 'speechSynthesis' in window) {
      const utterance = new SpeechSynthesisUtterance(text);
      window.speechSynthesis.speak(utterance);
    }
  }

  async function startRecording() {
    setError('');
    try {
      const stream = await navigator.mediaDevices.getUserMedia({ audio: true });
      const recorder = new MediaRecorder(stream);
      chunksRef.current = [];
      recorder.ondataavailable = (e) => chunksRef.current.push(e.data);
      recorder.onstop = handleRecordingStop;
      recorder.start();
      mediaRecorderRef.current = recorder;
      setRecording(true);
    } catch {
      setError('Microphone access was denied. Please type your request instead.');
    }
  }

  function stopRecording() {
    mediaRecorderRef.current?.stop();
    setRecording(false);
  }

  async function handleRecordingStop() {
    const blob = new Blob(chunksRef.current, { type: 'audio/webm' });
    const formData = new FormData();
    formData.append('audio', blob, 'audio.webm');

    const transcribeRes = await fetch('/api/voice/transcribe', { method: 'POST', body: formData });
    const { transcript: text } = await transcribeRes.json();
    setTranscript(text);

    const intentRes = await fetch('/api/voice/intent', {
      method: 'POST',
      body: JSON.stringify({ transcript: text }),
    });
    const data = await intentRes.json();
    setGreeting(data.greeting);
    if (data.confirmationText) {
      setConfirmationText(data.confirmationText);
      speak(data.confirmationText);
    } else if (data.error) {
      setError(data.error);
    }
  }

  return (
    <main>
      <h1>Voice Scheduler</h1>
      <p>{greeting}</p>
      <button onClick={recording ? stopRecording : startRecording}>
        {recording ? 'Stop' : 'Start'} Recording
      </button>

      {transcript && (
        <section>
          <h2>Transcript</h2>
          <p>{transcript}</p>
        </section>
      )}

      {confirmationText && (
        <section>
          <h2>Booking Confirmed</h2>
          <p>{confirmationText}</p>
        </section>
      )}

      {error && <p role="alert">{error}</p>}
    </main>
  );
}
```

- [ ] **Step 2: Manual verification (browser API, not unit-testable with Vitest/node)**

Run: `npm run dev`, open the Scheduler view in Chrome, grant mic permission, and verify: recording starts/stops, a transcript appears, a booking confirmation with a `KV-B###` code appears and is read aloud via `speechSynthesis`.

- [ ] **Step 3: Run the full test suite**

Run: `npm test`
Expected: all tests across the project PASS (this page has no Vitest unit tests — it's verified manually per Step 2, consistent with it being a thin browser-API wiring layer over the already-tested API routes).

- [ ] **Step 4: Commit**

```bash
git add "app/(dashboard)/scheduler"
git commit -m "feat: add Voice Scheduler UI with mic capture and TTS"
```

---

## Phase 3 Exit Criteria

- A full voice session: greeting references the current week's top theme → user says a booking request → transcript appears → booking confirmed with a `KV-B###` code → code read aloud.
- Rescheduling and "what should I prepare" intents are handled distinctly from booking.
- A transcript containing a phone number or similar PII never appears verbatim in the confirmation text — deflected to the secure link message instead.
- `npm run seed:calendar` provides enough mock slots for the demo recording.
