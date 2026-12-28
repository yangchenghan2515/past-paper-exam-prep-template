# Last-minute exam prep checklist

Run this before handoff. P0 = must pass, P1 = should pass.

## P0: content

- [ ] **Every question is on the page once.** For real papers, count the questions in the papers and the `.q` blocks; the numbers match. For mock papers, the marks in each paper add up to its stated total.
- [ ] **The marks map adds up.** Each row, each column, and the grand total equal the sum of their cells, and each topic's "worth" line repeats its row. "Asked in" counts the papers that asked the topic.
- [ ] **Answers are right.** Recompute each one. An official answer keeps its numbers and units; if it looks wrong, a labelled correction sits beside it.
- [ ] **Formulas match the page image.** Signs, exponents, indices, and units were compared with the image, not with extracted text.
- [ ] **One unit throughout.** The map, "worth" lines, and advice all count marks, or all count questions.
- [ ] **Practice follows teaching.** Each question sits in the section that explains how to solve it.
- [ ] **All three reviews ran**, and their findings are fixed or listed in the summary.
- [ ] **Origin is stated.** The cover names the papers used. Invented papers are called mock papers and labelled as invented, and nothing calls their questions "past" questions.
- [ ] **No predictions and no invented metrics.** Past marks describe past papers. Nothing says what "will" come up. Unknown values are `?`; `–` means the paper did not ask the topic.
- [ ] **The slip belongs to the formula beside it**, the struck-through line is actually wrong, and the strike is visible on screen, on formulas too.

## P0: page

- [ ] **Self-contained.** No CDN, remote font, remote image, or math library. Formulas are MathML or plain text.
- [ ] **One interface language.** `<html lang>`, labels, buttons, and script strings all match the brief. Past questions may keep the language of the paper.
- [ ] **Answers start closed** and open with the keyboard.
- [ ] **Each `.q` has a unique `id`**, and "Got it" / "Shaky" change the tally.
- [ ] **Printing shows every answer** and hides the bar and buttons. Look at every A4 page, in the print preview or an exported PDF, and check that no formula is cut off; clipping gives no error.
- [ ] **No raw hex outside `:root`.** Derive tints with `color-mix()`.
- [ ] **One accent, used as the marking pen only:** the tick, the slip, and the shaky state.
- [ ] **No `scrollIntoView()`.** It can move the host page around the preview.
- [ ] **No sideways page scroll at 375px.** A long formula scrolls inside its own box.
- [ ] **`data-od-id` on the cover, marks map, and every topic.**

## P1

- [ ] Routine steps fit on one or two lines each.
- [ ] Wording cues are phrases from the papers, not topic names.
- [ ] The smallest example can be followed without a calculator.
- [ ] Logical CSS properties throughout, so the margin and marks flip under `dir="rtl"`. Formulas stay left to right.
- [ ] No emoji, no rounded cards with a colored side border.
