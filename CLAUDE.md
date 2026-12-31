# KlarKopfBildung – Homepage

Statische Website aus reinem HTML/CSS mit etwas Inline-JavaScript. Kein Framework, kein Paketmanager, kein Build-Schritt.

## Ausführen

```bash
python3 -m http.server 8000
```

Dann `http://localhost:8000/` öffnen.

## Testen

Es gibt keine automatischen Tests. Nach Änderungen im Browser prüfen:

- alle Seiten bei etwa 375 px und 1280 px Breite, ohne horizontales Scrollen
- heller und dunkler Modus
- keine 404 im Netzwerk-Tab (vor allem Schriften), keine Fehler in der Konsole
- auf der Startseite erscheinen fünf Antwortkarten (per JavaScript erzeugt)

## Veröffentlichen

GitHub Pages liefert laut README direkt aus dem Branch `claude/project-thread-o5ow9j`, Ordner `/`. Er ist auch der Standard-Branch: Ein Push dorthin geht live.

## Aufbau

- `index.html`: Startseite mit eigenem `<style>` und einem Skript am Ende, das die Antwortkarten in `#fan` einsetzt
- `impressum.html`, `datenschutz.html`: Rechtstexte, jeweils mit eigener Kopie der Grundstile
- `schule.html`, `ausbildung.html`, `familie.html`: Landingpages, verlinkt unter „Für wen“ auf der Startseite, gemeinsame Stile in `landing.css`
- `fonts/`: Fredoka (Überschriften) und Nunito (Text) als woff2, eingebunden über `fonts.css`; `url()` darin ist relativ zu `fonts/`
- `vorschau/`: Bilder für geteilte Links (`og:image`) und ihre Vorlage, Anleitung im README
- `sitemap.xml`: alle Seiten außer den Rechtstexten (`noindex`)
- `.nojekyll`: schaltet Jekyll auf GitHub Pages ab

## Konventionen

- Texte auf Deutsch. Die Marke heißt „KlarKopfBildung“, das Spiel „Klar im Kopf“.
- Farben nur über die CSS-Variablen in `:root`, je mit `light-dark(hell, dunkel)`. Ausnahme: die Kartenfarben im Skript. `--bg` und `--ink` stehen in `index.html`, beiden Rechtstexten und `landing.css` und müssen gleich bleiben. Ausnahme: `familie.html` nutzt die aktuelle Palette (Block `.familie` in `landing.css`).
- Nichts von externen Servern laden, keine Cookies, kein Tracking: Die Datenschutzerklärung sagt das zu. Ändert sich daran etwas, muss sie mit angepasst werden.
- Interne Links relativ, denn die Seite liegt unter einem Unterpfad (`/glowing-octo-couscous/`). Ausnahme: Canonical-Link, `og:url`, `og:image` und `sitemap.xml` brauchen vollständige Adressen.
- Barrierefreiheit erhalten: `aria-label`, `aria-hidden` bei Schmuck-SVGs, `prefers-reduced-motion`.
- Keine unbelegten Wirkungsversprechen. Der Abschnitt „Wo wir ehrlich stehen“ nennt nur Belegtes.
