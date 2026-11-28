# Mein Geschichtenzauber

Eine Lese-App für Grundschulkinder, die auf dem iPad gut zu bedienen ist. Die Kinder stellen sich ihre eigenen Geschichten zusammen und beantworten danach Verständnisfragen.

## Funktionen

- **Lese-Mission:** Eine kurze Einstufung ordnet jedes Kind einer von drei Lesestufen zu.
- **14 Themenreisen:** Detektiv, Natur, Freundschaft, Tierschule, Helden des Alltags, Weltall, Zauberschule, Zeitreise, Dazugehören, Mut, Zirkus, Zuhause, Fabeln und Schatzsuche.
- **Eigene Geschichten:** Die Kinder wählen Namen, Ort und Gegenstand aus. Zu jeder Geschichte malt die App ein eigenes Bild.
- **Lesehilfen:** Schriftgröße und Zeilenabstand lassen sich einstellen, es gibt einen Fokus-Modus und Worterklärungen. Die Geschichte kann auch vorgelesen werden.
- **Bereich für Lehrkräfte:** Er ist mit einer PIN geschützt (voreingestellt ist `1234`). Dort werden die Kinder verwaltet und ihre Ergebnisse angezeigt.

## Starten

Es ist alles in einer einzigen Datei enthalten: `index.html`. Man öffnet sie einfach im Browser, oder man stellt sie über GitHub Pages bereit (Einstellungen → Pages → Branch `main`, Ordner `/`).

## Hinweise

- Ursprünglich ist die App ein Artifact auf claude.ai. Nur dort schreibt die KI die Geschichten selbst und liest sie mit der Claude-Stimme vor.
- Außerhalb von claude.ai verwendet die App fertige Geschichten-Vorlagen. Vorgelesen wird dann mit der Sprachausgabe des Browsers.
- Alle Daten bleiben im `localStorage` des Geräts. Nichts wird an einen Server geschickt.
