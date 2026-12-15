# Start


- Bun
- Vite
- Vue
- Sass
- Bulma
- vue-router
- axios

## Canvas API õpetus

Leht `src/pages/CanvasExample.vue` (avaneb aadressil `/canvasexample`) sisaldab MDN-i
[Canvas API õpetuse](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial)
näiteid. Igal peatükil on oma pealkiri ja oma `<canvas>`.

| Peatükk | Mis näites on |
| --- | --- |
| Basic usage | tunnis tehtud roheline ristkülik ja ring |
| Drawing shapes | ristkülikud, kolmnurk, kaared, ruut- ja Bézier' kõverad, `Path2D` |
| Applying styles and colors | värvid, läbipaistvus, joone stiilid, gradiendid, mustrid, varjud |
| Drawing text | `fillText`, `strokeText`, fondid, `textAlign`, `textBaseline`, `measureText` |
| Using images | `drawImage` originaalsuuruses, skaleerimine, lõikamine (`public/landscape.png`) |
| Transformations | `save`/`restore`, `translate`, `rotate`, `scale`, `transform` |
| Compositing and clipping | kõik `globalCompositeOperation` väärtused, `clip` ringi ja tähega |
| Basic animations | päikesesüsteem ja kell (`requestAnimationFrame`) |
| Advanced animations | põrkav pall: kiirus, gravitatsioon, hiirega juhtimine |
| Pixel manipulation | värvivalija, halltoonid, inverteerimine, seepia (`getImageData`/`putImageData`) |

Animatsioonid hoiavad `requestAnimationFrame` tagastatud id-d meeles ja peatatakse
`onUnmounted`-is `cancelAnimationFrame`-iga, nii et need ei jookse edasi teistel lehtedel.
Pikslitega töötav pilt on projekti `public/` kaustast, seega ei teki CORS-i probleemi.

## Optimizing canvas: nõuanded

1. **Korduvad kujundid joonista ette ajutisele lõuendile.** Mustri näites
   (Applying styles and colors) joonistatakse väike plaat üks kord eraldi `<canvas>`-ele ja
   seda korratakse `createPattern`-iga, mitte ei joonistata ringe sadu kordi uuesti.
   Samamoodi kasutab compositing näide ajutisi lõuendeid.
2. **`willReadFrequently: true`, kui `getImageData` käib tihti.** Pixel manipulation näites
   loeb värvivalija pikslit iga hiireliigutusega, seega küsitakse kontekst valikuga
   `getContext("2d", { willReadFrequently: true })`, et pikslid oleksid muutmällu.
3. **Kasutaksin täisarvulisi koordinaate ja lõuendi sagedast puhastamist kitsamalt.**
   Murdkoordinaatidega joonistamine nõuab anti-aliasing'ut, seega ümardaksin asukohad
   (`Math.round`) ja animatsioonis puhastaksin `clearRect`-iga ainult liikuva osa, mitte
   kogu lõuendit. Staatilise tausta paneksin eraldi lõuendile kihina.

## AI kasutamine

- Tööriist: Claude (claude.ai)
- Mudel: Claude Sonnet 5.5
- Vestluse ajalugu: [`ai-chat-history.md`](ai-chat-history.md)

AI kirjutas näited ja README; kõik näited jooksutasin ja kontrollisin brauseris.
