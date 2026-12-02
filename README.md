# leave-date-span

People requesting leave dates HR already discussed.

The return date is after the start date, and both dates are in the note.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/leave-date-span
```

Manual:

```bash
cp -r skills/leave-date-span ~/.claude/skills/leave-date-span
```

## Command

```bash
python skills/leave-date-span/scripts/check.py check skills/leave-date-span/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
