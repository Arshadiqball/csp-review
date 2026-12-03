---
name: csp-review
description: "Checks that every CSP source is on the approved list. Use when reviewing script-src."
license: MIT
---

# CSP sources

Every source is on the approved list.

This is for People reviewing script sources in a content security policy. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the spec, schema, or allow list first. The draft may use only names and numbers copied from it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "schema": [
    "'self'",
    "https://app.example",
    "https://cdn.example"
  ],
  "used": [
    "'self'",
    "https://app.example"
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
