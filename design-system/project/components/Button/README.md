# Button

A chunky, pressable button with a solid "key" shadow that sinks 3px when tapped, sized for small fingers on an iPad.

## Variants
| Class | Colour | Use for |
|---|---|---|
| `.btn` | `coral` on `press-coral` | The one main step on a screen: "Jetzt Geschichte zaubern", "Weiter", "Fertig gelesen – zu den Fragen". |
| `.btn.sun` | `sun` / `sun-ink` | Starting something fun or repeating it: "Los geht’s", "Mission starten", "Noch eine Geschichte". |
| `.btn.sky` | `sky` | Helpers that support reading: "Vorlesen", "Zurück". |
| `.btn.ghost` | `card` + 2px `line` | Secondary or navigation: "Zur Übersicht", "Kind wechseln", "A−/A+". |
| `.sm` | any | Toolbars and dense rows. Height `target-sm` (44px), 17px label. |

## Rules
- Height is never below `target-sm`; default `target-md` (52px). Label: `--font-display`, 20px.
- One coral button per view. Pair it with at most one sun or ghost button.
- Labels are verbs or short phrases a child can say out loud ("Vorlesen", not "TTS").
- Icon-only buttons (A−, A+) need an `aria-label` ("Schrift kleiner").
- Destructive actions confirm in place: the label changes to "Wirklich löschen?" on first tap. No dialogs.
- `:disabled` drops to 45 % opacity.

## Accessibility
White on `coral` is 2.8:1 and on `sky` 3.5:1, below 4.5:1 for 20px text. Kept as in the app; see the README's Accessibility section before adding new coral or sky buttons.

The consumer supplies: the label, `data-act` (or a click handler), and a variant class.
