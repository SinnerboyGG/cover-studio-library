# Cover Studio Library by SinnerboyGG

Elementi grafici ed effetti per copertine e grafiche social: lens flare, light leak, glow, bokeh,
raggi di luce, scintille e polveri, fumo e nebbia, fuoco ed energia, texture, sticker.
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
- `originals/` — file originali (JPEG su nero o PNG trasparenti, fino a 3200 px); il programma ne
  verifica dimensione e SHA-256 prima di usarli.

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
  "background": "black",
  "width": 3200, "height": 1800,
  "thumb": "thumbs/flare-001.webp",
  "file": { "path": "originals/flare-001.jpg", "size": 123456, "sha256": "…" },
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
- `category`: `lens-flares`, `light-leaks`, `glow`, `bokeh`, `light-rays`, `sparkles`, `smoke`,
  `fire-energy`, `textures`, `stickers`.
- `colors`: `red`, `orange`, `yellow`, `green`, `cyan`, `blue`, `purple`, `pink`, `white`, `warm`, `cold`, `multi`.
- `background`: `transparent` (PNG con trasparenza) `black` (effetto su nero, inserito con fusione "Scherma") o `opaque` (texture).
- `blend` facoltativo: fusione all'inserimento (`normal`, `screen`, `multiply`, `overlay`, `soft-light`,
  `lighten`, `color-dodge`); le texture usano `multiply` o `overlay`.
- `fit` facoltativo: `cover` (copre la copertina) o `contain` (al centro).
- Terze parti: `"origin": "external"`, `"license": "CC0-1.0"`, pagina originale in `url` (obbligatoria).
