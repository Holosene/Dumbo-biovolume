# Dumbo: rare deep-sea presences

A digital scenography proposal for the Oceanographic Museum of Monaco: an exhibition room set on the deep-sea floor, whose walls become portholes onto creatures no one can see with their own eyes.

[![The exhibition room, lit only by its screens](https://raw.githubusercontent.com/holosene/Portfolio/main/public/media/dumbo/vignette.webp)](https://holosene.fr/portfolio/dumbo-biovolume/)

**Live:** [holosene.fr/portfolio/dumbo-biovolume](https://holosene.fr/portfolio/dumbo-biovolume/) · **Stack:** Three.js, Spark (Gaussian splatting), SAM 2, Blender, Web Audio · **Year:** 2026

## About

The creatures come from 4K dives filmed by the Schmidt Ocean Institute's ROV SuBastian. None of these species lives in an aquarium; some were filmed only once. A segmentation model (SAM 2) cuts out each creature across whole dives, for long passages at true scale.

The room and its visitors are Gaussian splats; the visitors cross it like a long-exposure photograph. Visitors walk freely through the room by keyboard, mouse or touch. The only light comes from the screens: creatures rise out of the dark, come close, then sink back, over a continuous soundscape.

## Structure

| Path | Content |
| --- | --- |
| `index.html`, `salle/` | the room: scene, creatures, visitors, sound (`salle/src/`) |
| `salle/blender/` | Blender scripts used to model and bake the room |
| `salle/tools/` | media preparation scripts |
| `original.html` | the first prototype, *Dispersed Volume* |

## Getting started

A static site with no build step. Serve the folder locally:

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```

## Credits

Creature footage: Schmidt Ocean Institute (ROV SuBastian). Site capture, scenography and code: Johann Arata.

---

<details>
<summary><strong>Version française</strong></summary>

Proposition de scénographie numérique pour le Musée océanographique de Monaco : une salle posée au fond des abysses, dont les murs deviennent des hublots ouverts sur des créatures que personne ne peut voir de ses propres yeux.

Les créatures viennent de plongées filmées en 4K par le ROV SuBastian du Schmidt Ocean Institute. Une IA de segmentation (SAM 2) détoure chaque créature sur des plongées entières. La salle et ses visiteurs sont des splats gaussiens. Le visiteur s'y promène librement, au clavier, à la souris ou au doigt ; la seule lumière vient des écrans.

Site statique, sans compilation : `python3 -m http.server 8000`, puis http://localhost:8000.

</details>


## License

Source code: [MIT](LICENSE). Media (images, video, audio, 3D captures, fonts, texts) are not covered and remain the property of Johann Arata or of their respective authors; all rights reserved.
