# KlarKopfBildung – Homepage

Statische Homepage (eine Datei: `index.html`), kostenlos gehostet über GitHub Pages. Schriften liegen lokal unter `fonts/` (kein Google-Fonts-Abruf). Rechtstexte: `impressum.html`, `datenschutz.html`.

## Einschalten (einmalig)
1. Im Repository: Settings → Pages → „Deploy from a branch“ → Branch `claude/project-thread-o5ow9j`, Ordner `/ (root)` → Save.
2. Nach 1–2 Minuten ist die Seite unter `https://reneschaenderlein-creator.github.io/glowing-octo-couscous/` erreichbar.

## Eigene Domain (kostenlos verbinden)
Settings → Pages → „Custom domain“ eintragen, dann beim Domain-Anbieter DNS setzen:
- für `www.deinedomain.de`: CNAME auf `reneschaenderlein-creator.github.io`
- für `deinedomain.de`: A-Records auf 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153

Danach die alte Adresse in `sitemap.xml` und im `<head>` von `index.html`, `schule.html`, `ausbildung.html` und `familie.html` ersetzen (Canonical-Link, `og:url`, `og:image`).

## Vorschau für geteilte Links
Facebook, LinkedIn und andere lesen Titel, Text und Bild aus den `og:`-Angaben im `<head>`. Die Adressen darin müssen vollständig sein. Die Bilder liegen unter `vorschau/`, je Seite eines mit 1200 × 630 px.

Neue Seite:
1. In `vorschau/vorlage.html` unter `seiten` einen Eintrag ergänzen.
2. Lokalen Server starten, `vorschau/vorlage.html#name` in einem Fenster von 1200 × 630 px öffnen und als `vorschau/name.png` speichern.
3. Den Block von `canonical` bis `twitter:card` aus `schule.html` übernehmen und anpassen.
4. Die Seite in `sitemap.xml` eintragen.
