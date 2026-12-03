# token-review

People reviewing which claims a token carries.

Every claim is on the token schema.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/token-review
```

Manual:

```bash
cp -r skills/token-review ~/.claude/skills/token-review
```

## Command

```bash
python skills/token-review/scripts/check.py check skills/token-review/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
