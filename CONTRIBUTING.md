# Contributing — ARA 2808 Time Chronicler · Empires

Contributions must keep chronology honest. Every date needs a calendar, an era and a source; a single year is a claim, a range is often the truth.

## Local-first
This agent runs locally first: timelines, synchronisms and notes stay on the device unless the user exports them. No required account, no required upload, no silent telemetry.

## i18n parity
Keep EN, PT-BR and ES in parity. A new prompt, label or guide section in one language must land in the other two in the same change. Date ranges and uncertainty words (“circa”, “cerca de”, “hacia”) must mean the same in all three.

## Tests
Run the test suite before proposing a change:

```bash
node tests/run.mjs
```

## Content rules
- Separate event, first record and later memory.
- Show the anchor: eclipse, coin sequence, embassy, dated letter.
- Never hide a disagreement between king lists; display both.
- Avoid presentism in era names; explain them instead.
