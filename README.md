# sbom-check

People listing components that are in the SBOM.

Every component is in the SBOM.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/sbom-check
```

Manual:

```bash
cp -r skills/sbom-check ~/.claude/skills/sbom-check
```

## Command

```bash
python skills/sbom-check/scripts/check.py check skills/sbom-check/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
