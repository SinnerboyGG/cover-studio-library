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
- `thumbs/` — miniature (lato lungo ~400 px).
- Originali: file allegati alle **Releases** (`file.path` = `<tag>/<nome>`); il programma ne verifica
  dimensione e SHA-256.

## Formato di un elemento
```json
{
  "id": "flare-001",
  "name": "Riflesso anamorfico blu",
  "category": "lens-flares",
  "keywords": ["anamorfico", "lente"],
  "colors": ["blue", "white"],
  "background": "black",
  "width": 4000, "height": 2000,
  "thumb": "thumbs/flare-001.webp",
  "file": { "path": "v1/flare-001.png", "size": 123456, "sha256": "…" },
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
- `background`: `transparent` (PNG con trasparenza) o `black` (effetto su nero, inserito con fusione "Scherma").
- `fit` facoltativo: `cover` (copre la copertina) o `contain` (al centro).
- Terze parti: `"origin": "external"`, `"license": "CC0-1.0"`, pagina originale in `url` (obbligatoria).
