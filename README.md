# Travel Briefing Skill

Turn scattered travel confirmations into a verified, save-ready trip brief.

Use this skill when a trip is spread across booking PDFs, airline emails, screenshots, chat messages, or a raw itinerary. It helps Codex identify what is confirmed, what is missing, what needs clarification, and what needs action before departure.

## What It Checks

- Transport coverage for every traveler, including separately issued PNRs.
- Arrival and departure times in local time, next-stay feasibility, missing nights, and early-flight airport plans.
- Hotel, activity, cruise, cancellation, pickup, and third-party booking risks.
- Arrival declarations and other current official requirements when relevant.
- A Finder-ready copy of the materials, grouped into transport, stays, entry documents, tours, and missing items.

## Install

Copy the `travel-briefing/` directory into your Codex skills directory, then restart Codex so it can discover the new skill.

```bash
git clone https://github.com/AuClarke/codex-skill-travel-briefing.git
cp -R codex-skill-travel-briefing/travel-briefing ~/.codex/skills/
```

## Example Prompts

- `Use $travel-briefing to check these flight and hotel PDFs, tell me what is missing, and make a concise summary.`
- `Use $travel-briefing to turn my chat itinerary and booking documents into a day-by-day brief with a clear action list.`
- `Use $travel-briefing to create a Finder-ready folder with separate transport, hotel, entry, and tour documents.`

## Privacy

Keep actual passports, payment details, QR codes, phone numbers, emails, booking PDFs, and real PNRs in private storage. This repository contains only the reusable workflow.
