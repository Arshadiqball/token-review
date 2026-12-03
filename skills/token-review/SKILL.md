---
name: token-review
description: "Checks that every claim is on the token schema. Use when reviewing an access token."
license: MIT
---

# Token claims

Every claim is on the token schema.

This is for People reviewing which claims a token carries. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the spec, schema, or allow list first. The draft may use only names and numbers copied from it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "schema": [
    "sub",
    "exp",
    "iss",
    "aud"
  ],
  "used": [
    "sub",
    "exp",
    "iss"
  ]
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the spec line it came from. Do not deploy, merge, or run it against production.

Ask: Ship it, or change it?
