# AutoBlend Wiki

AutoBlend is a standalone tool for **Skyrim Special Edition** that scans your load order for
landscape texture variants and patches the meshes that use them to alpha-**blend** instead of
alpha-**test** — the same fix mods like Vanaheimr ship by hand for their own textures, generalized
to your whole load order.

## What it does, in one paragraph

Many landscape/statics texture mods ship a `statics` or `blending` sibling variant of their
textures specifically so that meshes using them can use smooth alpha-blending instead of Skyrim's
default hard-edged alpha-testing. Authors have to hand-patch every mesh that benefits from this.
AutoBlend automates that: it scans your whole load order for these sibling variants, finds every
mesh that could use one, bakes the right texture path into the mesh and flips its alpha mode, and
writes a small patch plugin for anything that needs an ESP-level Alternate Texture change instead.
It never touches your save or the running game — it only reads your mod files and writes a new mod
folder.

## Wiki contents

- **[Installation](Installation)** — download, MO2/Vortex/manual setup
- **[Getting Started](Getting-Started)** — first run walkthrough
- **[Configuration Reference](Configuration-Reference)** — every setting explained
- **[Mod-Provided Allowlists](Mod-Provided-Allowlists)** — for texture mod authors: ship your own
  `*_autoblend.json`
- **[PBR Support](PBR-Support)** — how "Generate PBR slots" works
- **[Troubleshooting](Troubleshooting)** — common problems and fixes
- **[FAQ](FAQ)**
- **[Building from Source](Building-from-Source)**
- [Changelog](https://github.com/Cl3mus33/AutoBlend/blob/master/CHANGELOG.md)

## Quick links

- [Latest release](https://github.com/Cl3mus33/AutoBlend/releases/latest)
- [Report an issue](https://github.com/Cl3mus33/AutoBlend/issues)
- [Source code](https://github.com/Cl3mus33/AutoBlend)

## Credits

AutoBlend's native shell architecture (wxWidgets + a DNNE-bridged .NET patch backend) is adapted
from [AutoSeasons](https://github.com/Kesta-Dev/AutoSeasons), itself built on
[PGPatcher](https://github.com/hakasapl/PGPatcher) by hakasapl. It uses
[nifly](https://github.com/ousnius/nifly)/[niflysharp](https://github.com/Aetherinox/niflysharp)
for NIF file handling and [Mutagen](https://github.com/Mutagen-Modding/Mutagen) for reading and
writing Bethesda plugin files.
