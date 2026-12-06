# craft-tools

Versioni Linux x86_64 già compilate delle diciotto **Crafting Apps** open source dell'ArtCraft team, per usarle da Claude in cloud senza ricompilarle (installazione in pochi secondi invece di circa un'ora).

| File | Programma | Alternativa a | Sorgente |
|---|---|---|---|
| bin/pdfcraft-cli.gz | PdfCraft | Acrobat Pro | https://github.com/storytold/pdfcraft @ dc3ad35 |
| bin/photocraft-cli.gz | PhotoCraft | Photoshop | https://github.com/storytold/photocraft @ 06a56f6 |
| bin/designcraft-cli.gz | DesignCraft | InDesign | https://github.com/storytold/designcraft @ 48f8430 |
| bin/vectorcraft-cli.gz | VectorCraft | Illustrator | https://github.com/storytold/vectorcraft @ efd0037 |
| bin/effectcraft-cli.gz | EffectCraft | After Effects | https://github.com/storytold/effectcraft @ 0702e31 |
| bin/filmcraft-cli.gz | FilmCraft | Premiere Pro | https://github.com/storytold/filmcraft @ d69e50c |
| bin/lightcraft-cli.gz | LightCraft | Lightroom | https://github.com/storytold/lightcraft @ 79cb398 |
| bin/wordcraft-cli.gz | WordCraft | Word | https://github.com/storytold/wordcraft @ 47ad5dd |
| bin/gridcraft-cli.gz | GridCraft | Excel | https://github.com/storytold/gridcraft @ 44e40fd |
| bin/deckcraft-cli.gz | DeckCraft | PowerPoint | https://github.com/storytold/deckcraft @ 053061d |
| bin/figcraft-cli.gz | FigCraft | Figma | https://github.com/storytold/figcraft @ 4fd6726 |
| bin/soundcraft-cli.gz | SoundCraft | Pro Tools | https://github.com/storytold/soundcraft @ bebeea7 |
| bin/cadcraft-cli.gz | CADCraft | AutoCAD | https://github.com/storytold/cadcraft @ 0fcbe92 |
| bin/anicraft-cli.gz | AniCraft | Animate | https://github.com/storytold/anicraft @ 2be3714 |
| bin/materialcraft-cli.gz | MaterialCraft | Substance Designer | https://github.com/storytold/materialcraft @ 5713239 |
| bin/texturecraft-cli.gz | TextureCraft | Substance Painter | https://github.com/storytold/texturecraft @ a5ebd72 |
| bin/loopcraft-cli.gz | LoopCraft | FL Studio | https://github.com/storytold/loopcraft @ fee5a3c |
| bin/stencilcraft-cli.gz | StencilCraft | Cricut Design Space / Silhouette Studio | https://github.com/storytold/stencilcraft @ 5daa1c3 |

## Installazione

```sh
git clone -q --depth 1 https://github.com/millennio/craft-tools ~/craft-tools
mkdir -p ~/bin && for f in ~/craft-tools/bin/*-cli.gz; do n=$(basename $f .gz); gunzip -c $f > ~/bin/$n; chmod +x ~/bin/$n; done
```

Strumenti per uso personale con Claude.

## Licenze

I programmi sono distribuiti con licenza MIT OR Apache-2.0 (vedi i file `LICENSE-*`). Il nome, il marchio e i loghi ArtCraft sono marchi dell'ArtCraft Team e non sono coperti da queste licenze.
