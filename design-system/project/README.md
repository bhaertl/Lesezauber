# Geschichtenzauber

The design system of **Mein Geschichtenzauber**, a reading app for primary-school children (Grundschule) that runs first on the iPad. Children build their own stories by choosing a name, a place and an object, read them with adjustable reading aids, and answer comprehension questions. Teachers manage children and results in a PIN-protected area.

Everything here is extracted from the app's single file, `index.html` (repo `bhaertl/Lesezauber`). Class names in `components/bundle.css` match the app, so markup moves between the two unchanged.

The idea in one line: **a magic picture book.** Each theme journey (Themenreise) is a chapter, each story read is a book on the shelf.

## Voice and copy

The app talks to a 6–10-year-old like a warm, encouraging teacher. It is German, uses *du*, and keeps sentences short.

- **Address the child directly.** "Hallo Mia!", "Welche Reise machst du heute?", "Diese Woche fliegst du zu den Sternen!"
- **Buttons are spoken actions.** "Los geht’s", "Jetzt Geschichte zaubern", "Vorlesen", "Nächster Absatz", "Fertig gelesen – zu den Fragen". Never technical terms.
- **Form labels are whole questions.** "Wie heißt deine Hauptfigur?", "Wohin segelt das Boot?"
- **Theme intros** start with "Diese Woche …" and end by telling the child what to choose: "Bestimme, wer ermittelt, wo es passiert und was verschwunden ist."
- **Word explanations** are one plain sentence: *Steuer* – "Damit lenkt man ein Boot oder ein Schiff."
- **Errors** say what happened and what to do, without blame: "Die PIN stimmt nicht. Versuche es noch einmal."
- **Destructive actions** confirm in place ("Löschen" → "Wirklich löschen?"), never with a dialog.
- **Teacher copy** is plain and factual, with numbers: "Tipp: Liegt die Quote eines Kindes über längere Zeit über 85 %, lohnt sich eine höhere Lesestufe; unter 50 % eine niedrigere."
- No emoji in copy. The star ★ appears only next to a number.

### Reading levels (Lesestufen)
Content length and complexity follow three levels; components must hold all three.

| Level | Text | Questions |
|---|---|---|
| Lesestufe 1 | ~150 words, 5–6 paragraphs, sentences ≤ 8 words, known words only | 4 (3× finden, 1× verstehen) |
| Lesestufe 2 | ~250 words, 6–7 paragraphs, sentences ≤ 12 words, simple subordinate clauses | 5 (2× finden, 2× verstehen, 1× schlussfolgern) |
| Lesestufe 3 | ~380 words, 7–8 paragraphs, figurative language, inferences | 6 (2× finden, 2× verstehen, 2× schlussfolgern) |

## Colour

A paper-and-ink base with three toy-box action colours, plus one colour per theme journey.

- **Ground and ink.** `bg` (paper cream / night violet) behind everything, `card` for raised surfaces, `ink` (aubergine) for all text, `mute` for secondary text, `line` for every 2px border.
- **Actions.** `coral` is the main step, `sun` (with `sun-ink` text) is the cheerful start, `sky` is the reading helper and the focus ring. Each has a darker `*-press` colour for its key shadow.
- **Feedback.** `ok`/`ok-bg` and `bad`/`bad-bg` for quiz answers; `note-bg` and `err-bg` for message boxes. Errors are a warm peach, never alarm red.
- **Themes.** Fourteen `thema-*` colours, one per journey, used flat on bands, as icon fills and as a 13 % tint behind the heading icon chip.
- **Atmosphere.** The page ground carries two soft radial glows, `glow` (top right) and `glow2` (left). The mission card is the only gradient in the UI: `sky` → `mission-end` at 135°.
- **Avatars** cycle through `coral`, `sky`, `ok`, `thema-zauber`, `thema-haustier`, `bad`, `thema-weltraum`, `thema-zeitreise`.

Dark mode is a starry night: `bg` #1b1530, `card` #2a2246, `ink` #f6efe2. The action and theme colours stay the same in both themes.

## Typography

Two Google Fonts:

- **Andika** (`--font-body`), designed by SIL for beginning readers: single-storey *a* and *g*, clear *I/l/1*. All reading text and UI text.
- **Fredoka** (`--font-display`, weights 500/600) for headings, buttons, tabs, names. Rounded and friendly.

Load both with:
`https://fonts.googleapis.com/css2?family=Andika:wght@400;700&family=Fredoka:wght@500;600&display=swap`

Rules:
- Body is 18px / 1.55. Nothing a child reads is smaller than 15px (`small`).
- Story text defaults to 24px / 1.75 and the child can change it (A−/A+ step 2px, and line spacing). Build layouts that survive 32px+.
- Headings scale fluidly: `h1` clamp(34px, 5vw, 52px), `h2` clamp(26px, 3.4vw, 34px), `h3` 22px, all line-height 1.1 with `text-wrap: balance`.
- Reading column never exceeds `reading-measure` (46em).

## Layout and shape

- **iPad first.** One page wrapper (`.wrap`, max `page-max` 1100px), one reading column, big tiles. Everything wraps to one column under 600–700px.
- **Big targets.** Small buttons `target-sm` 44px, default `target-md` 52px, inputs `target-input` 54px, quiz answers `target-lg` 64px.
- **Spacing** steps: `space-6`, `space-8`, `space-12` (default gap), `space-18`, `space-24`. Use `gap` on flex/grid rows (`.row`, `.kids`, `.shelf`, `.opts`).
- **Soft corners that grow with size:** 10 (thumb) → 14 (inputs, notes) → 16 (buttons) → 18 (tiles) → 22 (cards) → 26 (bands, pictures) → 99 (pills).
- **Borders, not shadows.** Surfaces are separated by a 2px `line` border (3px on tiles and quiz options). Shadows have three jobs only: the solid key shadow under buttons (`press-*`), the hover `lift` on tiles, and the `frame` around story pictures. The word sheet floats with `sheet`.
- **Motion** is small and physical: buttons sink 3px on press, tiles lift 3px on hover, the loading book wobbles. All of it stops under `prefers-reduced-motion`.

## Iconography and illustration

- **Theme icons** (`assets/Icons/thema-*.svg`): flat, filled 100×100 shapes in the theme colour with white and `sun` (#ffc43d) details. No outlines, no gradients. In the app they are functions of the colour, so the same shape is reused on bands (white surroundings) and tiles.
- **Utility icons**: `buch` (open book, loading and empty states), `zauberstab` (wand in `ink`, the "new story" tile), `mission` (target, white on the mission gradient).
- **Hero** (`assets/Illustrations/hero-zauberbuch.svg`): the open magic book with rising stars, outlined in `ink` at 6px, the signature image of the home screen.
- **Story pictures** are generated per story from the child's choices: 800×450 flat vector scenes (sky gradient, hills, sun rays, clouds, a child figure with varied skin, hair and clothes). They sit in `.pic` with a 7px `card` mat and the `frame` shadow, slightly rotated (−1.6°) on the home hero.
- Icons never carry meaning alone: every icon sits beside a text label.

## Accessibility

Reading aids are part of the product, not extras: adjustable font size and line height, focus mode (Lesezeile) that dims all but one paragraph, tap-to-explain words, and read-aloud for stories, questions and words.

- Focus ring: 3px `sky` outline, 3px offset, on `:focus-visible` everywhere.
- Text on `bg`/`card` passes comfortably: `ink` 14:1, `mute` 5.2:1 (light) and 8.5:1 (dark).
- **Known contrast gaps, kept from the source.** White on `coral` buttons is 2.8:1 and on `sky` 3.5:1, below 4.5:1 for their 20px labels. `sky` tab labels on light `bg` are 3.3:1. White band text on some theme colours is low: `thema-haustier` 2.5:1, `thema-dazugehoeren` 3.3:1, `thema-freundschaft` 3.4:1, `thema-detektiv` 3.5:1. `line` borders (1.3:1) are decorative. Before adding new UI, prefer `sun` + `sun-ink` or `ghost` buttons for body-size labels, and use `thema-*` colours at heading size only.
- Right/wrong quiz states change border and fill but keep `ink` text, and always come with a written reply.

## Privacy

All data stays in the device's `localStorage`; nothing goes to a server. Children are shown by first name and initial only. The teacher area is behind a PIN (default `1234`) and offers a copy/paste backup.

## Not synced

- The app has no component library or build; components are documented as **static renditions** of the app's markup styled by `components/bundle.css`. There is no `bundle.js`.
- Fonts are hosted by Google Fonts; no font files are in the repo.
- Values that are `light-dark()` pairs in the app became two-theme tokens. Literal colours inside generated story pictures (skin, hair, clothing, scenery) are not tokens.
