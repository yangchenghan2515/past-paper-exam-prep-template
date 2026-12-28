---
name: past-paper-exam-prep
en_name: "Last-Minute Exam Prep"
zh_name: "极限备考"
description: |
  A last-minute exam prep page built from past papers, for students who are
  short on time. Shows which topics come up most, teaches each one briefly
  with its common slip, and puts the exam questions on it directly below.
  Separate review passes check formulas against the page images, look for
  missing questions, and test whether the page can be followed. Use when the
  brief mentions "last-minute exam prep", "exam revision", "cram sheet",
  "past papers", "revision sheet", or "考前冲刺". Not for slide-based lessons,
  full course notes, or flashcards.
en_description: |
  Turns past papers into one page for students short on time: the most-tested topics first, each followed by its exam questions.
zh_description: |
  把历年真题做成一页，给考前时间紧的学生：最常考的考点排在前面，每个考点讲完马上做真题。
triggers:
  - "last-minute exam prep"
  - "cram sheet"
  - "exam revision"
  - "revision sheet"
  - "exam prep page"
  - "past papers"
  - "study sheet"
  - "备考"
  - "考前冲刺"
  - "期末复习"
od:
  mode: prototype
  platform: desktop
  scenario: education
  preview:
    type: html
    entry: index.html
  design_system:
    requires: true
    sections: [color, typography, layout, components]
  craft:
    requires: [typography, typography-hierarchy, color, anti-ai-slop, accessibility-baseline, rtl-and-bidi]
  example_prompt: "My probability exam is tomorrow. Make a last-minute exam prep page. Invent three short mock papers of 20 marks each, covering Bayes' rule, binomial and Poisson counts, expectation and variance, and the normal approximation. Label them as mock papers."
  example_prompt_i18n:
    zh-CN: "我明天考概率论，帮我做一份极限备考页。自拟三份各 20 分的模拟卷，覆盖贝叶斯公式、二项与泊松分布、期望与方差、正态近似，并标明是模拟卷。"
---

# Last-Minute Exam Prep

Produce one HTML page that saves a student time when the exam is close. It does
two things:

1. Show which topics come up most, and what to know for each.
2. Put the exam questions on a topic directly after its explanation and common
   slip, so the student practises at once.

Cut anything that serves neither. The page should feel like the exam paper
itself: a ruled margin, question references, marks in square brackets, and one
marking pen. The pen is the accent color: red in the example, or whatever the
design system uses.

## Workflow

### 1. Read the reference files

- `example.html`: the finished sheet. Reuse its CSS, markup, and script.
- `references/checklist.md`: the gates to pass before handoff.

Map the active DESIGN.md onto the `:root` tokens in `example.html`. Do not add
a second accent color. If the design system's accent is hard to read as text,
darken it until it reaches 4.5:1 on `--surface`. Without a DESIGN.md, keep the
tokens from `example.html`.

Write the page in the language of the brief, even though `example.html` is in
English. Set `<html lang>` to match, and translate every label, button, and
string in the script. For a Chinese page, use `lang="zh-CN"`: the stylesheet
then switches to looser leading and Chinese fonts. Keep past questions in the
language of the original paper unless the user asks for a translation.

### 2. Collect the questions

From the brief or the attached papers, list every question with its paper,
number, marks, and answer.

- Read scanned pages, formulas, and figures from the page image. A PDF's text
  layer drops minus signs, exponents, and indices without an error, so use it
  only to find the page.
- With real papers, copy the question and the official answer. Do not change
  numbers or units. If there is no official answer, solve it and label it
  "Worked answer, not from the paper". Use the same label for steps you add to an
  official answer.
- If an official answer looks wrong, keep it, and put your own result and
  reasoning beside it.
- If the brief gives a subject but no papers, write short mock questions,
  solve each one twice, and say on the cover that they are invented.
- On the cover, show exam length and allowed materials only if the brief gives
  them. Otherwise drop the field.
- Never guess marks. If any question's marks are unknown, count questions
  instead of marks on the whole page: in the map, the "worth" lines, and the
  advice. Set `data-unit="questions"` on the table, because the script shows
  that word; write it in the page's language. Rename the Marks column, and show `[?]` where a question's marks
  are missing.

### 3. Group by topic

Aim for 3 to 8 topics. Put each question under exactly one topic. Order topics
by total marks. Break ties by the number of papers that asked the topic, then by
course order. If a topic needs a fact from a later one, state that fact in one
line where it is used; do not move the topic.

### 4. Build the marks map

One row per topic, one column per paper, then total marks and how many papers
asked it. Every total must equal the sum of its cells. Set `--max` on the table
to the largest single cell; it scales the shading. Show a topic that was not asked as `–`, not `0`.

Under the heading, say what the numbers are. For real past papers, add that they
show what has been asked before, not what will be asked next.

Each "Time left" radio value is a number of leading topics:

- One evening: the fewest that reach half of all marks (or questions).
- One day: the fewest that reach three quarters.
- Several days: all topics.

If two options give the same number, drop the shorter one. Update the checked
option, the ticked rows, and the first advice sentence to match. The advice may
say what carried marks. It must not predict what will be asked.

### 5. Write each topic

Keep this order, and drop a part rather than pad it:

1. **Heading and worth**: how many papers asked it, and its marks.
2. **Know by heart**: only what must be recalled. Use MathML for formulas, so
   the page needs no script or CDN.
3. **Common slip**, next to the formula it breaks: the wrong statement struck
   through, then the correction in one or two sentences.
4. **Routine**: 3 to 5 steps, each starting with a verb or a decision.
5. **Wording that points here**: short phrases as the papers use them.
6. **Smallest example**: one worked case with the simplest possible numbers.
7. **Questions**: reference, question, `[marks]`, and the answer inside
   `<details>`. Give each question a unique `id`; the self-check uses it. If a
   question needs its figure, crop it from the paper and embed it as a data URI
   with alt text that describes what is drawn, including labels and coordinates,
   but not the conclusion.

### 6. Review with fresh eyes

Run three reviews after the page is written. Give each one to a separate agent
that did not write the page. If you cannot start one, do each review as its own
pass, working from the sources instead of from memory.

1. **Formulas and answers.** Open the image of each source page and compare
   every formula, sign, index, unit, and figure value with the page. Recompute
   every answer, including the official ones.
2. **Coverage.** List the questions again from the papers, without looking at
   the page. Then match the two lists. Every question appears once, and every
   topic they test has a section.
3. **Readability.** The reviewer gets only the page. For each question, they try
   to solve it from the section above it, with the answer closed. They report
   undefined symbols, missing steps, and anything they had to guess.

With mock papers there is no source image, so the first review only recomputes
the answers and the second checks the marks. Fix what the reviews find, and
check each fix against the source.

### 7. Check and hand off

Run every P0 gate in `references/checklist.md` and fix failures. In the summary,
say what the reviews found and fixed, and list anything you could not verify.
Never claim that the page covers everything the exam could ask.

## Output contract

Filesystem runs write the finished page to the canonical project file,
normally `index.html`, followed by one short summary. Do not also print the
source or emit an `<artifact>` block.

Runs without filesystem tools emit the page once:

```
<artifact identifier="exam-prep-slug" type="text/html" title="Subject: last-minute exam prep">
<!doctype html>
<html>...</html>
</artifact>
```
