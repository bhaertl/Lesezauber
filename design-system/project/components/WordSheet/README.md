# WordSheet

A bottom sheet that explains one word in one child-friendly sentence, with "Vorlesen" and "Schließen".

- A `.card.sheet` fixed 16px above the bottom edge, centred, `min(560px, 92vw)` wide, `sheet` shadow. (The preview shows it in place.)
- Explanation: one sentence, present tense, no new hard words ("Kleine Tipps, die beim Finden helfen.").
- Never covers the word itself; close returns focus to the word.
