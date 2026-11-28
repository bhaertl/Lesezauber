# Field

A question-style form field: a large spoken-language label (`label.q`) above a roomy input, select or choice row.

- The label is a whole question in the child's words ("Wie heißt das Haustier, das deine Hauptfigur begleitet?"), 21px `--font-display`.
- Inputs and selects: `target-input` (54px) high, 19px text, `radius-input`, 2px `line` border on `card`.
- Two-way choices use `.gender`: equal-width labels with a 22px radio, `target-tab` high.
- `textarea` is for the teacher backup only and uses `--font-mono` at 15px.
- Offer "Zufallswerte auswählen" (sun, small) when a child is stuck.

The consumer supplies: a stable `id`, the question text, options.
