# PBR Support ("Generate PBR slots")

Skyrim PBR texture packs (built for
[Community Shaders](https://www.nexusmods.com/skyrimspecialedition/mods/86492)) ship their own
Diffuse/Normal/Height/RMAOS texture set at a separate, **parallel** location —
`textures\pbr\...` — rather than overriding the vanilla path in place. By default AutoBlend has no
reason to know these files exist; the **Generate PBR slots** checkbox teaches it to look.

## What it does when enabled

For every texture AutoBlend resolves, it first checks whether a PBR sibling exists at the same
relative path with `pbr\` inserted right after `textures\` — e.g.
`textures\landscape\dirt02.dds` → `textures\pbr\landscape\dirt02.dds`. If one exists, that PBR
diffuse becomes the effective source for every downstream check (does a `statics`/`blending`/`blend`
sibling exist, does it need auto-generating), and its own Normal/Height/RMAOS siblings are resolved
using Skyrim's PBR naming convention — the same basename with a fixed suffix before the extension:

```
dirt02.dds          (diffuse)
dirt02_n.dds         (normal)
dirt02_p.dds         (height/parallax)
dirt02_rmaos.dds     (roughness/metalness/AO/subsurface, packed)
```

Each slot is only filled in if that specific file actually exists — not every PBR texture ships
all three maps, and a texture with no PBR sibling at all just falls back to AutoBlend's normal
(non-PBR) 2-slot Diffuse/Normal behavior.

## Why it's off by default

Turning it on changes what "the winning texture" means for every eligible shape in your load
order — if you don't have a PBR pack installed, or you use Community Shaders' own separate
Complex Material system some other way, leave it off. It's meant specifically for setups running a
full Skyrim PBR texture conversion where you want AutoBlend's own generated/derived TextureSets to
carry the PBR maps too, instead of leaving them for a separate downstream pass to fill in.

## A subtlety worth knowing: "statics" PBR variants only carry a diffuse

Just like the non-PBR convention, a PBR pack's own hand-authored `statics`/`blending` sibling
(e.g. `textures\pbr\landscape\statics\dirt02.dds`) only ever carries its **own diffuse** — it
shares its *parent* (non-statics) folder's Normal/Height/RMAOS, the same three files listed above.
AutoBlend resolves siblings against that parent, not the statics-nested path, so you don't need
(and typically won't find) a `dirt02_n.dds` sitting inside the `statics` folder itself.

## Troubleshooting

If Normal/Height/RMAOS look wrong or empty on a generated TextureSet with PBR slots on:

1. Make sure the PBR pack actually ships that particular texture's `_n`/`_p`/`_rmaos` files — not
   every texture in every pack has all three.
2. Check the folder casing matches Skyrim's own convention closely enough for your mod manager's
   virtual filesystem to resolve it (Windows filesystems are case-insensitive by default, so this
   is rarely the issue, but archive-packed content can occasionally differ).
3. Make sure you're on **1.0.1 or later** — versions before that had a bug where Normal/Height/RMAOS
   were silently left unset whenever the texture being resolved came from an *existing*
   Alternate Texture that already pointed at a PBR-authored TextureSet (rather than a mesh's own
   plain embedded default) — see the [Changelog](https://github.com/Cl3mus33/AutoBlend/blob/master/CHANGELOG.md).
