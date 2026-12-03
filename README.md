# decision-deadline

People putting the decision in the first sentence.

The first sentence uses a word from the priority. One question at most.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/decision-deadline
```

Manual:

```bash
cp -r skills/decision-deadline ~/.claude/skills/decision-deadline
```

## Command

```bash
python skills/decision-deadline/scripts/check.py check skills/decision-deadline/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
