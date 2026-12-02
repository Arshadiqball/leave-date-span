---
name: leave-date-span
description: "Checks a leave request against the dates on the HR note. Use when asking for parental or medical leave dates, not for medical advice."
license: MIT
---

# Leave dates

The return date is after the start date, and both dates are in the note.

This is for People requesting leave dates HR already discussed. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the start date, the end date, and the note that names both.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "start": "2026-11-02",
  "end": "2027-02-01",
  "note": "Leave from 2026-11-02 through 2027-02-01."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the two dates and the note. Do not send it.

Ask: Ship it, or change it?
