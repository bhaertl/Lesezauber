# StoryTile

A theme journey ("Themenreise") heading with its shelf of square story tiles: new, read, and locked states.

- `.thema`: section with a 2px `line` top rule; its `h3` carries a 46px icon chip (`span.ic`, `radius-input`) tinted with the theme colour at about 13 % (the app appends alpha `22` to the hex).
- `.shelf`: horizontal scroll row with snap, `space-12` gap.
- `.tile`: 150×150, 3px border, `radius-tile`, 74px icon, 15px title. Hover lifts 3px with `lift` (off under reduced motion).
- `.tile.new` ("Eine neue Geschichte erstellen", with the magic-wand icon) uses a `sun` border; `.tile.done` grows to 220px wide with the story's picture on top and an `ok` border.
- `.locked` themes show at 50 % opacity with the shelf hidden until a teacher unlocks them.

The consumer supplies: theme id (for icon and `thema-*` colour), tile title, the generated picture for read stories.
