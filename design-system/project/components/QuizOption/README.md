# QuizOption

A full-width answer button for the comprehension questions, with green and red feedback states and a dot progress row.

- `.opts` stacks options with `space-12`; each `.opt` is `target-lg` (64px), 21px text, 3px `line` border, `radius-tile`.
- After answering: `.r` (correct) gets `ok` border on `ok-bg`; `.f` (wrong) gets `bad` border on `bad-bg`. Text stays `ink`, so meaning never depends on colour alone; pair it with a written reply ("Super, das stimmt!").
- `.dots`: 16px circles, `sun` for answered, `line` for open.
- Offer "Im Text nachlesen" and "Frage vorlesen" as ghost small buttons under the question.
