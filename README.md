# past-paper-exam-prep-template

A template that tells an AI agent how to turn past papers into one exam prep page, for students who are short on time.

**[Open the live example](https://yangchenghan2515.github.io/past-paper-exam-prep-template/)**. The course, papers, and questions in it are invented.

## What the page does

1. **Shows what comes up most.** A table lists each topic with its marks in every paper and how many papers asked it. Pick how much time is left, and the page suggests which topics to start with.
2. **Teaches, then tests straight away.** Each topic gives what to know, the common slip, and a short routine. The questions on that topic come right after, with hidden answers.

You can mark questions "Got it" or "Shaky", and show only the shaky ones. You can print the whole page to A4 with answers, or only the shaky questions.

## How the agent checks its work

After writing the page, the agent runs three review passes:

- **Formulas and answers:** compares every formula with the image of the original page and recomputes every answer.
- **Coverage:** lists the questions again from the papers and matches them with the page.
- **Readability:** tries to solve each question using only the page, and reports anything unclear.

## Use it

The template follows the `SKILL.md` format and is written for [OpenDesign](https://github.com/nexu-io/open-design), where I have [proposed it](https://github.com/nexu-io/open-design/discussions/10234). You can also give this folder to a coding agent that can open images:

> Follow SKILL.md in this folder. My exam is tomorrow. Make an exam prep page from the past papers in `<folder>`.

The page can be in English or Chinese.

## Limits

- These are instructions, not a program. The agent runs the checks, so results can vary.
- Tested once with invented questions and once with three small papers made as page images. Not yet tested with real scanned papers, or with a full page in Chinese.
- Past papers show what was asked before, not what will be asked next.
- Past papers may be under copyright. Check before you share a page made from them.

## Files

| File | Purpose |
|---|---|
| `SKILL.md` | Instructions for the agent |
| `example.html` | Finished example, one file, works offline |
| `references/checklist.md` | Checks to pass before handing over the page |

## License

[Apache-2.0](LICENSE). If you share this work or a modified version, keep `LICENSE`, `NOTICE`, and the copyright lines.
