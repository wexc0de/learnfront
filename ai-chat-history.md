# AI vestluse ajalugu

Tööriist: Claude (claude.ai), mudel Claude Sonnet 5.5.
Isikuandmed (nimi, e-post) on eemaldatud.

## Kasutaja

Lisas õpetaja ülesande tekstifaili (Canvas API õpetus learnfront projektis) ja kirjutas
(eesti keeles): "See on õpetaja kodutöö, see on minu repo. Tee kõik mida saad teha ja kui
ma pean midagi lisama või muutma, kirjuta."

## Claude

- Proovis repo lisada GitHubi ühenduse kaudu; see ebaõnnestus, sest GitHubi kontot pole
  lingitud. Kloonis repo avalikult ja tegi töö kohalikus koopias.
- Uuris projekti (Vue + Vite + vue-router, lehed `src/pages/`, marsruudid failinimedest).
- Kirjutas `CanvasExample.vue` peatükkide kaupa, iga peatükk eraldi commit:
  1. Drawing shapes
  2. Applying styles and colors
  3. Drawing text
  4. Using images (+ eraldi commit pildi `public/landscape.png` kohta)
  5. Transformations
  6. Compositing and clipping
  7. Basic animations (päikesesüsteem ja kell, peatatakse `onUnmounted`-is)
  8. Advanced animations (põrkav pall)
  9. Pixel manipulation
- Testis lehte Playwrightiga: 11 lõuendit joonistub, konsoolis vigu pole, pärast lehelt
  lahkumist `requestAnimationFrame` enam ei kutsuta.
- Leidis pildinäites vea (tiled pildid ei ilmunud) ja parandas eraldi commitiga.
- Kirjutas README (peatükkide tabel, Optimizing canvas nõuanded, AI kasutus).

Märkus: see fail on vestluse kokkuvõte. Kui õpetaja nõuab täielikku eksporti, tuleks
vestlus claude.ai-st eksportida ja selle faili asemele panna.
