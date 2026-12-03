# pricing-page-claim

People writing a price line from the price list.

Every number in the draft is already in the notes.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/pricing-page-claim
```

Manual:

```bash
cp -r skills/pricing-page-claim ~/.claude/skills/pricing-page-claim
```

## Command

```bash
python skills/pricing-page-claim/scripts/check.py check skills/pricing-page-claim/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
