<p align="center"><img src="https://git.linkatplug.be/linkatplug/DoubleTroubleRecomp/raw/branch/main/docs/images/logo-fr.png" alt="DoubleTroubleRecomp"></p>

# DoubleTroubleRecomp

**Bud Tucker in Double Trouble** (Merit Studios, 1996), recompilé en C natif : plus de DOSBox, une image
nette et fluide de 1080p à 4K, des filtres, un pack HD des décors et des mods.
*Static recompilation to native C: no DOSBox, a sharp and smooth picture from 1080p to 4K, filters,
an HD background pack and mods.*

> Il faut posséder le jeu original : le dépôt ne contient aucun fichier du jeu.
> *You must own the original game: the repository contains no game files.*

## 🇫🇷 Français

- **[Guide complet](Guide)** : outils à installer, launcher, compilation, jeu, filtres, pack HD,
  mods, sauvegardes, dépannage.
- [Réglages](Reglages) : `settings.ini`, menu F12, options de ligne de commande.
- **[Textures HD](Textures-HD)** : installer Upscayl, exporter les décors, les agrandir, les retoucher.
- [Mods et pack HD](Mods) : format des mods et des décors HD.
- [Documentation technique](Technique) : ce qu'on sait du jeu, comment marche la recomp ; [analyse détaillée](Analyse-du-jeu).
- [Feuille de route](Feuille-de-route)

## 🇺🇸 English

- **[Complete guide](Guide-EN)**: tools to install, launcher, build, playing, filters, HD pack,
  mods, saved games, troubleshooting.
- **[HD textures](HD-Textures)**: install Upscayl, export the backgrounds, upscale them, retouch them.
- [Settings](Settings): `settings.ini`, F12 menu, command-line options.
- [Mods and HD pack](Modding): mod format and HD backgrounds.
- [Technical documentation](Technical): what we know about the game, how the recomp works; [detailed analysis](Game-analysis).
- [Roadmap](Roadmap)

## 🇩🇪 Deutsch · 🇪🇸 Español · 🇵🇱 Polski

- **[Vollständige Anleitung](Anleitung)**: installieren, kompilieren, spielen. Technische Dokumente auf Englisch.
- **[Guía completa](Guia)**: instalar, compilar, jugar. Documentos técnicos en inglés.
- **[Pełny poradnik](Poradnik)**: instalacja, kompilacja, gra. Dokumenty techniczne po angielsku.

## En bref / In short

1. Installer / install **Visual Studio Build Tools 2022** (C++), **Python 3.12** (PATH), **Rust**.
2. `git clone https://git.linkatplug.be/linkatplug/DoubleTroubleRecomp.git`
3. `cd DoubleTroubleRecomp\launcher` → `cargo build --release` → `target\release\DoubleTroubleLauncher.exe`
4. Choisir le jeu, **Générer et compiler**, **JOUER** / pick the game, **Generate and build**, **PLAY**.

<p align="center"><img src="https://git.linkatplug.be/linkatplug/DoubleTroubleRecomp/raw/branch/main/docs/images/launcher-fr-3-accueil.jpg" alt="Launcher" width="800"></p>

Code : [https://git.linkatplug.be/linkatplug/DoubleTroubleRecomp](https://git.linkatplug.be/linkatplug/DoubleTroubleRecomp)
