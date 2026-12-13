# craft-tools

Versioni Linux x86_64 già compilate delle diciotto **Crafting Apps** open source dell'ArtCraft team, per usarle da Claude in cloud senza ricompilarle (installazione in pochi secondi invece di circa un'ora).

| File | Programma | Alternativa a | Sorgente |
|---|---|---|---|
| bin/pdfcraft-cli.gz | PdfCraft | Acrobat Pro | https://github.com/storytold/pdfcraft @ 59475f8 |
| bin/photocraft-cli.gz | PhotoCraft | Photoshop | https://github.com/storytold/photocraft @ f58d30c |
| bin/designcraft-cli.gz | DesignCraft | InDesign | https://github.com/storytold/designcraft @ 7fa387a |
| bin/vectorcraft-cli.gz | VectorCraft | Illustrator | https://github.com/storytold/vectorcraft @ 8a701bd |
| bin/effectcraft-cli.gz | EffectCraft | After Effects | https://github.com/storytold/effectcraft @ f57b7a2 |
| bin/filmcraft-cli.gz | FilmCraft | Premiere Pro | https://github.com/storytold/filmcraft @ 5b89838 |
| bin/lightcraft-cli.gz | LightCraft | Lightroom | https://github.com/storytold/lightcraft @ f9f8892 |
| bin/wordcraft-cli.gz | WordCraft | Word | https://github.com/storytold/wordcraft @ 7374341 |
| bin/gridcraft-cli.gz | GridCraft | Excel | https://github.com/storytold/gridcraft @ 607466f |
| bin/deckcraft-cli.gz | DeckCraft | PowerPoint | https://github.com/storytold/deckcraft @ 720c81d |
| bin/figcraft-cli.gz | FigCraft | Figma | https://github.com/storytold/figcraft @ c71e761 |
| bin/soundcraft-cli.gz | SoundCraft | Pro Tools | https://github.com/storytold/soundcraft @ 6e38482 |
| bin/cadcraft-cli.gz | CADCraft | AutoCAD | https://github.com/storytold/cadcraft @ 8273ef2 |
| bin/anicraft-cli.gz | AniCraft | Animate | https://github.com/storytold/anicraft @ 3466648 |
| bin/materialcraft-cli.gz | MaterialCraft | Substance Designer | https://github.com/storytold/materialcraft @ 98c6be8 |
| bin/texturecraft-cli.gz | TextureCraft | Substance Painter | https://github.com/storytold/texturecraft @ 9db7c11 |
| bin/loopcraft-cli.gz | LoopCraft | FL Studio | https://github.com/storytold/loopcraft @ e2d7051 |
| bin/stencilcraft-cli.gz | StencilCraft | Cricut Design Space / Silhouette Studio | https://github.com/storytold/stencilcraft @ 8d34572 |

## Installazione

```sh
git clone -q --depth 1 https://github.com/millennio/craft-tools ~/craft-tools
mkdir -p ~/bin && for f in ~/craft-tools/bin/*-cli.gz; do n=$(basename $f .gz); gunzip -c $f > ~/bin/$n; chmod +x ~/bin/$n; done
```

Strumenti per uso personale con Claude.

## Licenze

I programmi sono distribuiti con licenza MIT OR Apache-2.0 (vedi i file `LICENSE-*`). Il nome, il marchio e i loghi ArtCraft sono marchi dell'ArtCraft Team e non sono coperti da queste licenze.
