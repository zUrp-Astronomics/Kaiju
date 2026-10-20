<!-- zurp-readme-header:begin — paste this block once, never again: the poster and the badges update themselves at each build of the site — do not edit it -->
<div align="center">

<a href="https://zurp-astronomics.github.io/kaiju/"><img src="9_Assets/kaiju.webp" alt="zUrp Astronomics product poster" width="420"></a>

![status](https://img.shields.io/endpoint?url=https%3A%2F%2Fzurp-astronomics.github.io%2Fbrand%2Fstatus%2Fkaiju.json)
![software licence](https://zurp-astronomics.github.io/brand/badges/kaiju/software.svg)
![hardware licence](https://zurp-astronomics.github.io/brand/badges/kaiju/hardware.svg)

</div>

<!-- zurp-readme-header:end -->

<h1 align="center">Kaiju</h1>

<p align="center"><strong><em>Over-engineered by principle</em></strong></p>

<p align="center">
  <a href="https://zurp-astronomics.github.io/kaiju/">Website</a> ·
  <a href="7_Docs/">Documentation</a> ·
  <a href="../../releases">Releases</a> ·
  <a href="https://github.com/zUrp-Astronomics">zUrp Astronomics</a>
</p>

<div align="center">

## 🚧 Work in progress — do not build yet 🚧

**Nothing here is validated on real hardware.**<br>
Files change without notice, and what you build today may need rework tomorrow.<br>
👀 Watch the repository to know when the first release lands.

</div>

<p align="center"><strong>Français</strong> · <a href="#why-kaiju"><strong>English below</strong></a></p>

---

## Pourquoi Kaiju ?

Les télescopes intelligents sont mignons : du plastique scellé, un petit capteur derrière un petit
objectif, et une appli qui vous dit ce que vous avez le droit de faire. **Kaiju reprend la même idée
du tout-en-un et en retire toutes les limites.** Une tête alt-az à réducteurs harmoniques avec un
**Intel N100** à bord — un vrai ordinateur, pas une puce jouet — qui porte un **Samyang AF 135 mm
F1.8 FE** et une **caméra APS-C**. Il est fait pour écraser les boîtes en plastique, pas pour rivaliser
avec elles.

Kaiju, c'est là que finit tout le bestiaire zUrp. Environ 5 000 heures de bricolage astro, condensées
en une seule machine — glorieuse et rutilante, mais faite à la manière low-tech : elle sent le café
froid, le flux de soudure et l'imprimante 3D qui n'a pas refroidi depuis des semaines. La seule
caverne où nous refusons d'entrer, c'est le polissage du verre. Pour tout le reste, acheter, c'est
tricher.

## En bref

| | |
|---|---|
| Tête | alt-az à réducteurs harmoniques |
| Cerveau | Intel N100 |
| Optique | Samyang AF 135 mm F1.8 FE |
| Caméra | APS-C |

## Le bestiaire à bord

| Rôle | Produit |
|---|---|
| Derrière le verre | [Maelstrom](https://github.com/zUrp-Astronomics/Maelstrom) — caméra APS-C refroidie |
| Aux commandes de l'objectif | [Basilisk](https://github.com/zUrp-Astronomics/Basilisk) — adaptateur Sony E |
| À l'alimentation | [Kraken](https://github.com/zUrp-Astronomics/Kraken) — boîtier d'alimentation |
| Aux moteurs des axes | [Unicorn](https://github.com/zUrp-Astronomics/Unicorn) — contrôleur de monture |

Kaiju lui-même est un projet purement mécanique : ce dépôt ne contient ni carte, ni firmware, ni
logiciel.

## État et feuille de route

La mécanique est en cours de conception : les dossiers de ce dépôt sont en place, et ils ne
contiennent encore aucun fichier de pièce.

## Contenu du dépôt

| Dossier | Contenu |
|---|---|
| [`0_Datasheets/`](0_Datasheets/) | datasheets des composants mécaniques et des modules achetés (celles de l'électronique vivent dans Unicorn) |
| [`2_Hardware/`](2_Hardware/) | la mécanique : pièces, sources de conception, nomenclature mécanique |
| [`3_3D-Models/`](3_3D-Models/) | fichiers prêts à imprimer |
| [`7_Docs/`](7_Docs/) | notes de conception de la mécanique |
| [`8_References/`](8_References/) | documents de référence externes : ce que le projet consulte, pas ce qu'il produit |
| [`9_Assets/`](9_Assets/) | la vitrine : fiche produit, affiche, images du README, manuel de la page produit |

## Licence

- **Conception matérielle** — mécanique et modèles 3D : [Open Community License v1.1](LICENSE-HARDWARE).
- **Tout le reste** — documentation et images : [GNU GPL v3.0](LICENSE).

Les contenus tiers gardent leur propre licence :

- les datasheets de `0_Datasheets/` et les documents de `8_References/` appartiennent à leurs auteurs.

---

## Why Kaiju?

Smart telescopes are cute: sealed plastic, a tiny sensor behind a tiny lens, and an app that tells
you what you are allowed to do. **Kaiju takes the same all-in-one idea and removes every limit.**
A harmonic alt-az head with an **Intel N100** inside — a real computer, not a toy chip — carrying a
**Samyang AF 135 mm F1.8 FE** and an **APS-C camera**. It is built to crush the plastic boxes, not to
compete with them.

Kaiju is where the whole zUrp bestiary ends up. About 5,000 hours of astro tinkering, condensed into
one machine — glorious and shiny, but made the low-tech way: it smells of cold coffee, solder flux and
a 3D printer that hasn't cooled down in weeks. The one cave we refuse to enter is grinding glass. For
everything else, buying is cheating.

## At a glance

| | |
|---|---|
| Head | harmonic alt-az |
| Brain | Intel N100 |
| Optics | Samyang AF 135 mm F1.8 FE |
| Camera | APS-C |

## The bestiary inside

| Role | Product |
|---|---|
| Behind the glass | [Maelstrom](https://github.com/zUrp-Astronomics/Maelstrom) — cooled APS-C camera |
| Driving the lens | [Basilisk](https://github.com/zUrp-Astronomics/Basilisk) — Sony E adapter |
| Feeding the power | [Kraken](https://github.com/zUrp-Astronomics/Kraken) — powerbox |
| Moving the axes | [Unicorn](https://github.com/zUrp-Astronomics/Unicorn) — mount controller |

Kaiju itself is a purely mechanical project: this repository holds no board, firmware or software.

## Status & roadmap

The mechanics are being designed: the folders of this repository are in place, and they hold no
part files yet.

## Repository layout

| Folder | Contents |
|---|---|
| [`0_Datasheets/`](0_Datasheets/) | datasheets of the mechanical components and purchased modules (the electronics' live in Unicorn) |
| [`2_Hardware/`](2_Hardware/) | the mechanics: parts, design sources, mechanical BoM |
| [`3_3D-Models/`](3_3D-Models/) | ready-to-print files |
| [`7_Docs/`](7_Docs/) | mechanical design notes |
| [`8_References/`](8_References/) | external reference documents: what the project reads, not what it produces |
| [`9_Assets/`](9_Assets/) | the showcase: product sheet, poster, README images, product-page manual |

## License

- **Hardware design** — mechanics and 3D models: [Open Community License v1.1](LICENSE-HARDWARE).
- **Everything else** — documentation and images: [GNU GPL v3.0](LICENSE).

Third-party material keeps its own licence:

- the datasheets in `0_Datasheets/` and the documents in `8_References/` belong to their authors.

---

<!-- zurp-readme-footer:begin — paste this block once, at the end of the README, never again: the plate and the signature update themselves at each build of the site — do not edit it -->
<p align="center"><a href="https://zurp-astronomics.github.io/"><img src="https://zurp-astronomics.github.io/brand/zurp-plate.webp" alt="zUrp Astronomics enamel plate" width="400"></a></p>

<p align="center"><img src="https://zurp-astronomics.github.io/brand/signature.png" alt="zUrp Astronomics signature" width="400"></p>

<p align="center"><a href="https://zurp-astronomics.github.io/">Website</a> · <a href="https://github.com/zUrp-Astronomics">GitHub organisation</a></p>
<!-- zurp-readme-footer:end -->
