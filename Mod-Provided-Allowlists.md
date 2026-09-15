# Mod-Provided Allowlists & Mesh Overrides (for texture mod authors)

If you author a landscape/statics texture mod, you can ship your own `AutoGenerateAllowlist`
entries alongside your mod — without asking every user to hand-edit their AutoBlend settings.

## How it works

Place a JSON file at the **root of your mod's Data folder** (next to `textures\`, `meshes\`, etc.),
named `<AnythingUnique>_autoblend.json` — mirroring the same convention
[Base Object Swapper](https://www.nexusmods.com/skyrimspecialedition/mods/49224) uses for its own
`*_SWAP.ini` files. The filename just needs to end in `_autoblend.json` and be unique to your mod;
AutoBlend doesn't care what comes before the suffix.

The file's content is a flat JSON array of the same wildcard path strings AutoBlend's own
`AutoGenerateAllowlist` setting uses:

```json
[
  "textures\\mymod\\landscape\\myrock01.dds",
  "textures\\mymod\\landscape\\mydirt01.dds"
]
```

## What this actually does

These entries opt your own textures **into** AutoBlend's auto-generation feature: if no
hand-authored `statics`/`blending`/`blend` sibling already exists for one of these textures
anywhere in the user's load order, AutoBlend will synthesize an opaque `blend` variant on the fly
(same transform your own hand-authored statics textures would use — see
[Configuration Reference](Configuration-Reference)). If you *do* ship your own hand-authored
`statics` sibling already, listing the texture here is harmless (a found sibling is always
preferred over generating one) but unnecessary.

## Multiple mods, one accumulated list

Since every mod's file has its own name, several mods' manifests all contribute at once — a
landscape pack's own `Vanilla_autoblend.json` for its base textures and a separate seasonal
add-on's own `VanaheimrSeasons_autoblend.json` for its own don't collide or override each other,
unlike a single shared filename would.

## Mod Organizer 2 vs. manual/Vortex

- **Under MO2**, every *enabled* mod's own folder (plus the `overwrite` folder) is scanned
  individually for `*_autoblend.json` files — not just whatever's visible through the single
  merged/winning view — so every contributing mod's file is picked up regardless of load order.
- **Manual install / Vortex** (no MO2), AutoBlend scans the single merged Data folder root instead,
  which already reflects whatever the highest-priority installed mod with a same-named file left
  behind — no different from how any other Data-root file behaves without MO2's per-mod folder
  separation.

## When to use this vs. asking users to edit their own allowlist

Use `*_autoblend.json` for content you personally ship and control the identity of. It's not meant
for AutoBlend's own base game/DLC/Beyond Skyrim defaults — those stay as the app's own hardcoded,
user-editable `AutoGenerateAllowlist` (see [Configuration Reference](Configuration-Reference)), so
a user can review/adjust them from the "Edit Allowlist..." dialog without needing to find and edit
a file buried in some mod's install folder.

## Mesh Overrides (`*_autoblend_exceptions.json`)

Separate from the allowlist above, you can also ship precise per-mesh overrides that bypass the
normal `statics`/`blending`/`blend` folder-detection heuristic entirely for specific meshes.

Place a JSON file at the **root of your mod's Data folder**, named `<AnythingUnique>_autoblend_exceptions.json`
— same one-file-per-mod convention as `*_autoblend.json` above. Its content is a flat array of
`{mesh_Filepath, setting}` entries:

```json
[
  { "mesh_Filepath": "landscape\\rocks\\rockcliff01.nif", "setting": "Blend" },
  { "mesh_Filepath": "landscape\\rocks\\rockcliff02.nif", "setting": "Test" }
]
```

`mesh_Filepath` is relative to `Data\meshes\` (with or without a leading `meshes\`, backslashes or
forward slashes — all normalized the same way). `setting` is one of:

- **`Blend`** — force this mesh into alpha-blend mode even if nothing would normally be detected
  for it. No texture is swapped: only the technical alpha-blend flag flips. Use this when you've
  already hand-authored the mesh's own diffuse to look correct blended and just need AutoBlend to
  flip the flag, rather than have it try (and fail) to detect a `statics`/`blending` sibling that
  doesn't exist.
- **`Test`** — never touch this mesh, even if it would otherwise match the normal heuristic. The
  precise, single-mesh equivalent of a `MeshBlacklist` wildcard entry, for excluding one specific
  file without shipping a wildcard rule.
- **`Default`** (or simply omitting the mesh entirely) — no override, the normal heuristic decides.

There's no file-wide default setting — every entry names its own specific mesh. This is
deliberate: once more than one mod's own `*_autoblend_exceptions.json` is present, there would be no
consistent way to decide whose "default" wins for a mesh neither file explicitly lists, so each
entry is precise and additive instead, exactly like the allowlist above.
