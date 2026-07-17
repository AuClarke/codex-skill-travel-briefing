# Travel Brief Schema

Use this reference when the task needs a structured ledger, spreadsheet, PDF, or save-ready folder.

## Evidence Ledger

| Field | Required | Notes |
|---|---:|---|
| `category` | yes | Transport, stay, entry, activity, transfer, or other. |
| `status` | yes | `confirmed`, `user-stated`, `missing`, or `needs-clarification`. |
| `date_or_range` | yes | Preserve the date range exactly as supplied. |
| `location_or_route` | yes | Use airport/station codes when available. |
| `traveler` | when applicable | Keep travelers separate when references differ. |
| `provider_or_property` | when known | Airline, hotel, operator, or authority. |
| `reference` | when known | PNR, booking ID, order number, or form number. |
| `local_time` | for transport | Write both departure and arrival and state local-time context. |
| `source` | yes | Original filename, message, or URL. |
| `notes` | no | Cancellation deadline, pickup details, inclusions, conflict, or gap. |

## Timeline Tests

- Every overnight date has one confirmed stay or a `missing` item.
- Every route begins where the prior route or stay ends.
- Every traveler is covered on every necessary transport leg.
- Every separate ticket is mapped to a named traveler.
- Every early departure has a feasible overnight location and transfer plan.
- Every border crossing has its required declaration and supporting documents marked as confirmed or missing.

## Reader-Facing Formats

Use plain language for references:

```text
2026-08-04 | Island A -> City B | AB123 | 17:05 -> 18:25 local time
Traveler One: PNR ABC123
Traveler Two: PNR DEF456
```

Avoid this unreadable form:

```text
PNR ABC123   PNR DEF456
```

## Privacy Rule

Keep passports, phone numbers, email addresses, full booking PDFs, QR codes, payment details, and real PNRs in the user's private storage only. Public examples must use fictional names and references.
