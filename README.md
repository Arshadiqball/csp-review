# csp-review

People reviewing script sources in a content security policy.

Every source is on the approved list.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/csp-review
```

Manual:

```bash
cp -r skills/csp-review ~/.claude/skills/csp-review
```

## Command

```bash
python skills/csp-review/scripts/check.py check skills/csp-review/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
