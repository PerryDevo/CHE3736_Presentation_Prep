# CHE3736 SA2 presentation practice

A single-page, self-contained practice quiz to help students prepare for the SA2 group
comparative presentation on CHE3736 Computational Drug Design.

Everything is in `index.html`. There is no build step, no framework and no external
request of any kind — it works offline, and it will keep working years from now.

## What it contains

**Practice questions** — 34 multiple-choice questions across four topics:

| Topic | Questions | Covers |
|---|---|---|
| Format and expectations | 7 | Weighting, the three parts, Part A timing, the comparison matrix, backup slides |
| Your docking methods | 12 | Grid centring, redocking validation and RMSD, atom-type maps, what a binding energy is, cluster populations, waters, charges |
| Statistics | 7 | What GA runs are, what a p-value establishes, normality and test choice, Tukey intervals, reporting N and spread |
| ADME and toxicity | 8 | BOILED-Egg, inhibitor vs substrate, structural alerts, the 0.7 confidence threshold, applicability domain, integrating with docking |

Each round draws up to ten questions at random from the selected topics and shuffles the
answer options, so it is worth repeating. Every question carries a written explanation,
shown whether the answer was right or wrong, and misses are collected into a
"Worth another look" review at the end.

**Viva practice cards** — 14 open questions of the kind asked in Part C, each with the
points a good answer would cover, hidden until the student clicks. These are deliberately
prompts rather than model answers: the student's answer has to be about their own drug and
their own results.

## Publishing it on GitHub Pages

1. Create a new repository on GitHub — public, so Pages will serve it on a free account.
2. Upload `index.html` (and this `README.md` if you want it) to the root of the repository.
   The web interface works fine: **Add file → Upload files**, then **Commit changes**.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to *Deploy from a branch*, choose branch
   `main` and folder `/ (root)`, and click **Save**.
5. Wait a minute or two, then reload the Settings → Pages screen. The live address appears
   at the top, in the form:

   ```
   https://<your-github-username>.github.io/<repository-name>/
   ```

That address is what goes on MyLearning. Slide 12 of
`CHE3736_SA2_Presentation_Preparation.pptx` tells students a practice quiz is linked there.

To change a question later, edit `index.html` in GitHub (pencil icon) and commit —
Pages redeploys automatically within a minute.

## Editing the questions

The content is in two plain arrays near the top of the `<script>` block, so no JavaScript
knowledge is needed to add or reword a question.

```js
{t:"stats",                               // topic id: format | methods | stats | admet
 q:"Your Mann–Whitney test gives p = 0.03. That establishes:",
 o:["The score distributions differ under this scoring function",   // the correct one FIRST
    "That the analogue binds more strongly than the parent",
    "That the analogue would be more potent in a cell assay",
    "That the difference is biologically meaningful"],
 a:0,                                     // index of the correct option — keep this 0
 e:"A significant result tells you the model scored the two compounds differently."}
```

Write the correct option first and leave `a:0`. The page shuffles the options on every
round, so the correct answer is never in a predictable position for the student.

Viva cards are simpler:

```js
{q:"What is the biggest limitation of your work?",
 p:["Choose one and be specific, rather than listing everything",
    "Explain how it affects the particular conclusion you drew"]}
```

To add a topic, add an entry to `TOPICS` and use its `id` as the `t:` value on the new
questions. `const ROUND = 10` sets how many questions a round draws.

## Notes

- Nothing is collected, submitted or transmitted. A student's best score per topic is kept
  in their own browser's local storage so it can be shown on the topic cards; it never
  leaves the device and clearing site data removes it.
- Keyboard support: `1`–`4` to answer, `Enter` to continue.
- Designed to be readable on a phone, which is where most of this revision will happen.
- Tested in a headless Chromium pass covering a full ten-question round, topic selection,
  the results breakdown, the review list and the viva reveal, at both 1280 px and 390 px
  wide, with no console errors and no horizontal overflow.
- The numbers that appear in questions (−8.4 kcal/mol, RMSD 2.3 Å, p = 0.03, probability
  0.62) are invented teaching examples. They are not results for any drug assigned to a
  student, by design — the point is the reasoning, not the value.
