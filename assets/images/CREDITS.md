# Image Credits

All photography in this repository is sourced from **Wikimedia Commons**, stored locally in
`assets/images/`, and embedded into the themed SVG compositions in `assets/` as base64 data
(no external image hotlinks are used in the README).

Every composition is colour-graded at build time (desaturation + plum shadow + gold highlight)
so that photographs from different sources read as one cohesive dark-academia set.

| Local file | Used in | Photographer | License | Source |
|---|---|---|---|---|
| `hero-nevermore.jpg` | `hero-nevermore.svg` | PierreSelim | CC BY 3.0 | [Ambulatory ceiling — Cathedral Saint-Etienne, Toulouse](https://commons.wikimedia.org/wiki/File:Ambulatory_ceiling_-_Cathedral_Saint-Etienne_in_Toulouse.jpg) |
| `raven.jpg` | `plate-identity.svg` | Mary Lewandowski | Public domain | [A raven perched atop a spruce tree](https://commons.wikimedia.org/wiki/File:A_raven_perched_atop_a_spruce_tree_(26651894-7473-4e49-963c-50866fe43a16).jpg) |
| `stone-arch.jpg` | `plate-01-api-sync.svg` | AlejandroLinaresGarcia | CC BY-SA 4.0 | [Cloister, Cathedral of Córdoba](https://commons.wikimedia.org/wiki/File:CloisterCathCV.JPG) |
| `gargoyle.jpg` | `plate-02-builders.svg` | Ad Meskens | CC BY-SA 3.0 | [Gargoyle](https://commons.wikimedia.org/wiki/File:Gargoyle.jpg) |
| `dark-library.jpg` | `plate-03-bookstore.svg` | Michael D Beckwith | CC BY 3.0 | [Chetham's Library Reading Room](https://commons.wikimedia.org/wiki/File:Chethams_Library_Reading_Room.jpg) |
| `moon-forest.jpg` | `plate-04-mt.svg` | Hannes Flo | CC BY 2.0 | [Foggy Austrian forest](https://commons.wikimedia.org/wiki/File:Foggy_Austrian_forest_(24612532848).jpg) |
| `old-town-night.jpg` | `plate-05-desktop.svg` | Tony Hisgett | CC BY 2.0 | [Church of St Nicholas, Old Town Square, evening](https://commons.wikimedia.org/wiki/File:Church_of_St_Nicholas_Old_Town_Square_Evening_(2541118876).jpg) |
| `bookshelf-dark.jpg` | `band-creed.svg` | Shixart1985 | CC BY 2.0 | [Reading in a cozy wooden interior](https://commons.wikimedia.org/wiki/File:Older_woman_reading_a_book_indoors_in_a_cozy_wooden_space.jpg) |
| `chandelier-dark.jpg` | `band-craft.svg` | Oleslawlama | CC BY-SA 4.0 | [Geometric pendant lamp](https://commons.wikimedia.org/wiki/File:Geometric_white_pendant_lamp_chandelier.jpg) |
| `cemetery-fog.jpg` | `band-connect.svg` | Ammodramus | CC0 1.0 | [Camp Creek Cemetery tombstones](https://commons.wikimedia.org/wiki/File:Camp_Creek_Cemetery_tombstones_1.JPG) |

## Licences

- **CC0 / Public domain** — no attribution required (courtesy given anyway).
- **CC BY 2.0 / 3.0** — attribution required: author + licence + source link, as listed above.
- **CC BY-SA 3.0 / 4.0** — attribution required **and** derivatives must be shared under the
  same licence. The SVG compositions in `assets/` are modified versions of these files and are
  therefore distributed under the same terms.

## Rebuilding the compositions

The compositions are deterministic builds. To regenerate after replacing a photograph, re-encode
the source to JPEG (max width 1400px, quality ~78) and re-run the composite generator, which
base64-embeds the image, applies the duotone grade, and writes the SVG.
