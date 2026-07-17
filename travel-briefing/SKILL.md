---
name: travel-briefing
description: Use when a user provides travel bookings, PDFs, emails, screenshots, links, or a raw itinerary and needs a travel-document audit, gap check, day-by-day brief, document index, or save-ready travel folder.
---

# Travel Briefing

Turn scattered trip evidence into a brief that is safe to act on. Make confirmed facts, unknowns, and next actions easy to distinguish.

## Start With Evidence

State the goal, supplied sources, requested outputs, verification method, and boundary. Do not buy, cancel, submit an arrival form, or contact a provider unless explicitly asked.

Inventory all supplied files and links before recommending anything. Preserve originals. When making a Finder-ready bundle, copy or link files instead of moving them.

Create one ledger row per item. Record the source, status, date range, route/location, traveler, provider, reference, local times, cancellation deadline, and ambiguity. Use [the field schema](references/brief-schema.md) for structured output.

Use only these statuses:

- `confirmed`: supported by a source.
- `user-stated`: supplied in chat but not yet evidenced.
- `missing`: required but absent.
- `needs-clarification`: incomplete, conflicting, or unreadable.

Never promote `user-stated` to `confirmed` without evidence. Never invent confirmation numbers, hotel addresses, pickup arrangements, operating hours, or fees.

## Audit The Whole Trip

1. Reconcile every transport leg with its origin, destination, local times, next stay, and all travelers.
2. Map separately issued tickets to named travelers. Write `Name: PNR` in the reader-facing brief; never present an unexplained row of codes.
3. Compare hotel dates with transport dates. Flag missing nights, impossible transfers, and early flights without a feasible airport plan.
4. Flag high-risk evidence: third-party hotel orders, missing provider confirmation, blank pickup time, unclear inclusions, cancellation deadlines, and stale entry-form accommodation details.
5. Check current destination-specific declarations and rules through official sources when relevant. Keep the official URL and submission window.

Raise any gap that affects border entry, overnight stay, transport, transfer, or paid activity to the top action list with an owner and latest useful deadline.

## Draft The Brief

Keep this reading order, regardless of output medium:

1. Overview: travelers, date span, route, and document coverage.
2. Critical actions: priority, impact, owner, deadline, and resolution path.
3. Transport: date, route, identifier, local departure/arrival, and traveler-specific references.
4. Stays and activities: dates, nights, status, provider, and source file.
5. Border and safety checklist: only confirmed requirements plus clearly labeled checks.

For a day-by-day itinerary, use actual hotel locations and confirmed transport. Include time, transfer mode, expected duration, reservation dependency, weather/sea-condition fallback, and a short Plan B. Do not turn social-media ideas into bookings.

## Build A Save-Ready Folder

When requested, create a new convenience copy:

```text
00_brief-and-index/
01_transport/
02_stays/
03_entry-documents/
04_tours-and-cruises/
05_missing-items/
```

Put an index in `00_brief-and-index/` with folder purpose, outstanding items, and the untouched original-source location. Keep passports, phone numbers, payment details, QR codes, and real PNRs out of public repositories and examples.

## Verify Before Handoff

- Re-read representative source rows against the brief.
- Confirm every leg, traveler, overnight date, and document is covered or explicitly missing.
- Render and inspect every spreadsheet sheet, PDF page, or document page when layout matters.
- Read back created Notes, folders, messages, or reminders when requested.
- Report artifact paths, checks performed, and unresolved actions. Never claim a booking or submission without direct evidence.
