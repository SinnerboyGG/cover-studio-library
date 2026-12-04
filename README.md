# Cover Studio Library by SinnerboyGG

Elementi grafici ed effetti per copertine e grafiche social: lens flare, light leak, glow e luci
realistiche (lampadine, candele, sole, neon, fari), bokeh, raggi di luce, riflessi di luce (caustiche,
riflessi speculari, vetro, prisma, arcobaleno), scintille e fuochi d'artificio, fumo e nebbia,
fuoco ed energia, texture, sticker. Gli effetti di luce sono **su sfondo trasparente**: si applicano
direttamente su qualsiasi grafica.
Usati direttamente dal programma **Cover Studio by SinnerboyGG** (sezione *Libreria*).

## Licenza
- Elementi di **SinnerboyGG**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.it).
  Liberi anche per uso commerciale, **citando l'autore**:
  `Effetti: SinnerboyGG — Cover Studio Library (CC BY 4.0)`.
- Texture di terze parti: solo **CC0** (pubblico dominio), con fonte e autore in [CREDITI.md](CREDITI.md).

Vedi [LICENSE](LICENSE).

## Struttura
- `catalog.json` — elenco degli elementi letto dal programma.
- `thumbs/` — miniature WebP (lato lungo 400 px).
- `originals/` — file originali fino a 3200 px: **WebP con trasparenza** (effetti di luce, fumo),
  PNG (sticker), JPEG (texture). Il programma ne verifica dimensione e SHA-256 prima di usarli.
  Tutti i file portano autore, licenza e titolo nei metadati (EXIF + XMP, o testo PNG).

Tutti gli elementi sono generati in modo procedurale (nessuna foto o immagine di altri) dal
generatore `tools/library-gen` del programma, che scrive anche `catalog.json`.

## Formato di un elemento
```json
{
  "id": "flare-001",
  "name": "Riflesso anamorfico blu",
  "category": "lens-flares",
  "keywords": ["anamorfico", "lente"],
  "colors": ["blue", "white"],
  "background": "transparent",
  "blend": "screen",
  "width": 3200, "height": 1800,
  "thumb": "thumbs/flare-001.webp",
  "file": { "path": "originals/flare-001.webp", "size": 123456, "sha256": "…" },
  "source": {
    "origin": "generated",
    "title": "Riflesso anamorfico blu",
    "author": "SinnerboyGG",
    "license": "CC-BY-4.0",
    "url": null,
    "verified": "2026-12-04"
  }
}
```
- `category`: `lens-flares`, `light-leaks`, `glow`, `bokeh`, `light-rays`, `reflections`, `sparkles`, `smoke`,
  `fire-energy`, `textures`, `stickers`.
- `colors`: `red`, `orange`, `yellow`, `green`, `cyan`, `blue`, `purple`, `pink`, `white`, `warm`, `cold`, `multi`.
- `background`: `transparent` (con trasparenza), `black` (effetto su nero, versioni precedenti) o `opaque` (texture).
- `blend` facoltativo: fusione all'inserimento (`normal`, `screen`, `multiply`, `overlay`, `soft-light`,
  `lighten`, `color-dodge`). Gli effetti di luce trasparenti usano `screen` («Scolora»: la luce
  schiarisce senza coprire), fumo e sticker `normal`, le texture `multiply` o `overlay`.
  Nel programma la fusione si cambia in ogni momento dalla sezione *Livello*.
- `fit` facoltativo: `cover` (copre la copertina) o `contain` (al centro).
- Terze parti: `"origin": "external"`, `"license": "CC0-1.0"`, pagina originale in `url` (obbligatoria).
