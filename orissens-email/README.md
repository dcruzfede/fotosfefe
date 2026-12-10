# orissens-email

Email-weight copies of the heaviest Orissens catalogue photos, for the newsletter.

```
https://cdn.jsdelivr.net/gh/dcruzfede/fotosfefe@main/orissens-email/<file>
```

**The originals in `photos/` are untouched** — the deck library
(`fedefarma-skills/assets/orissens/photos.json`) keeps pointing there, so its
recorded `w`/`h` and the `origin` notes stay accurate. Use this folder only for
email; use `photos/` for everything else.

## What's in here

The 64 photos from the Orissens catalogue that were over 200 KB. Filenames and
formats match `photos/` exactly, so an entry can be switched to email weight by
changing only the folder in its URL.

Total: 29,716 KB -> 5,461 KB (-82%). Nothing is over 200 KB.

## How they were made

Encoded from the originals in `photos/`, never from an already-compressed copy.

- **Max width 800 px.** The newsletter shows these at 600-800 px, so 800 is 1:1
  at the widest and still downsamples cleanly at 600. Height scales freely (a
  481x2160 side-band keeps its proportions).
- **JPG** — quality stepped down from 82 to 65, progressive, stopping as soon as
  the file is under 200 KB.
- **PNG** — optimized, plus a 256-colour palette where that reduced the weight.
  Transparency is preserved. The palette step is required, not optional: without
  it the botanical and hero PNGs re-encode well over the target.

## Why 800 px and not smaller

**30 of the 64 have Spanish text baked into the image** — the `INFORMACIÓN
NUTRICIONAL` tables and the beneficios panels. Those set the floor. Rendered at
a 600 px display width they are fully legible down to the `(15 g)` column head
and the `*VRN` footnote; by a 400 px display the sub-rows (`Proteínas`, `Sílice`,
`Curcuminoides`) start to dissolve, and by 300 px the footnote is unreadable.

So those 30 cannot be used as thumbnails or in a two-column block at any source
resolution — the limit is the display width, not the file. The other 34 (modelos,
bodegones, botanical art, hero) carry no text and tolerate any size.

Same reason they are **Spanish only**: the manifest flags them
`no usar en decks en catalán`. A Catalan send cannot use them at all.

## One to check by eye

`479d595507fc.png` (Vita Zen Triptofano — Modelo) is a photographic PNG, so the
256-colour palette step carries a banding risk. The source report chose to leave
this one uncompressed at 396 KB instead.

Source criteria: `fotos_orissens_comprimidas.md` (12/11/2026).
