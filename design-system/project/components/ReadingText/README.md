# ReadingText

The story reader: a sticky toolbar of reading aids above a single 46em column of large, adjustable text.

- `.tools`: sticky, `bg` ground, 2px `line` bottom rule; small ghost buttons A−/A+, "Lesezeile", and a sky "Vorlesen".
- `.text p`: `--fs` (default 24px) and `--lh` (default 1.75) are set by the child; keep `max-width: reading-measure`.
- Focus mode (`.text.fokus`) dims all paragraphs to 22 % and highlights `p.on` on `fokus-bg`.
- Explained words are `.wort` buttons with a 3px dotted `sky` underline. Tapping opens the WordSheet.
- Picture above the text in `.pic` (16:9, 7px `card` mat, `frame` shadow).
