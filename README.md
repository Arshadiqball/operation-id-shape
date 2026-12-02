# operation-id-shape

People naming an OpenAPI operation id.

The id matches lowercase words and hyphens.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/operation-id-shape
```

Manual:

```bash
cp -r skills/operation-id-shape ~/.claude/skills/operation-id-shape
```

## Command

```bash
python skills/operation-id-shape/scripts/check.py check skills/operation-id-shape/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
