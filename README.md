# Anlex Planner

Osobní webový plánovač výletů a cest. Výchozí implementace vychází z projektu Železniční Silvestr 26 (verze 1.0).

## Funkce

- Přehled výletu a časový itinerář včetně přestupů a přestávek.
- Interaktivní mapa trasy (MapLibre GL JS).
- Responzivní rozhraní a podpora PWA.

## Spuštění

Statická aplikace v HTML, CSS a JavaScriptu bez nutnosti sestavení. V kořenové složce spusťte `python -m http.server 8000` a otevřete `http://localhost:8000`. Externí mapové podklady a knihovny vyžadují internet.

## Struktura

- `index.html` – rozhraní a výchozí itinerář.
- `app.js` – aplikační logika.
- `style.css` – vzhled.
- `manifest.webmanifest`, `sw.js`, `icon.svg` – PWA.
- PNG soubory – grafika vozidel.

## Další vývoj

Repozitář slouží jako základ univerzálního osobního plánovače. Původní itinerář zůstává výchozím příkladem; zobecnění aplikace bude předmětem dalšího vývoje.

Původní projekt: https://github.com/anlexcz/zeleznicnisilvestr26
