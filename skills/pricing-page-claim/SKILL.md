---
name: pricing-page-claim
description: "Every number on the line is already in the price list. Use when writing a pricing line, a plan blurb, or a price claim."
license: MIT
---

# Pricing page claim

Every number in the draft is already in the notes.

This is for People writing a price line from the price list. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the notes. Use only numbers that appear there.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "notes": "The team plan is 40 a month.",
  "draft": "The team plan is 40 a month."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the note it came from.

Ask: Ship it, or change it?
