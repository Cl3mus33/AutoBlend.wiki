# Troubleshooting

## "AutoBlend's own output is still enabled" error at start

AutoBlend refuses to run while its own previous output plugin (`AutoBlend.esp` by default) is
still active in your merged load order. Disable the output mod (e.g. "AutoBlend Output" in MO2),
run AutoBlend again, then re-enable it once the run finishes. This exists so a run never scans its
own prior output as if it were a genuine third-party mod, which would compound on itself run after
run.

## A texture/mesh I expected to be patched wasn't

Check, in order:
1. **Is the mesh or record blacklisted?** See `MeshBlacklist`/`EditorIdBlacklistKeywords` in
   [Configuration Reference](Configuration-Reference) — glass, ice, trees, and actors are excluded
   by default, along with any EditorID containing "ice", "frozen", "glass", or "unique".
2. **Does a `statics`/`blending`/`blend` sibling actually exist** for the texture that shape uses?
   AutoBlend can only patch what has (or can auto-generate) a variant to switch to.
3. **Is the source texture actually in your load order at all?** If a mod that's supposed to
   provide it isn't installed or isn't enabled, there's nothing to detect.
4. Check `AutoBlend-log.txt` in the output folder for warnings about that specific mesh/texture.

## Missing Normal/Height/RMAOS with "Generate PBR slots" on

Update to the latest release — see [PBR Support](PBR-Support)'s troubleshooting section.

## The output plugin's textures look wrong in-game / mismatched

Make sure you're running the **latest release** — the mod priority resolution logic had a critical
inversion bug fixed in an earlier version (see the
[1.0.0 changelog entry](https://github.com/Cl3mus33/AutoBlend/blob/master/CHANGELOG.md)): any run
from before that fix should be considered suspect and regenerated.

## MO2 setup: AutoBlend can't find my mods / instance

- **MO2 Instance Path** should be the folder MO2 itself calls "the instance" — the one containing
  `ModOrganizer.ini`. If that instance uses a custom base directory (mods stored on a different
  drive), AutoBlend reads it automatically from `ModOrganizer.ini` — you don't need to point it at
  the base directory yourself.
- Make sure you're launching `AutoBlend.exe` from a mod folder MO2 actually knows about (see
  [Installation](Installation)) — a plain unregistered folder under `mods\` won't participate in
  MO2's virtual filesystem merge.

## Texture auto-generation isn't producing anything

- Confirm **AutoGenerateMissingStatics** is on (default) and the specific texture is listed in
  **AutoGenerateAllowlist** (or provided via a mod's own `*_autoblend.json` — see
  [Mod-Provided Allowlists](Mod-Provided-Allowlists)).
- If a hand-authored `statics`/`blending`/`blend` sibling already exists anywhere in your load
  order, AutoBlend uses that instead of generating one — "0 generated" can be entirely correct if
  every eligible texture is already covered by an existing mod.
- Check `AutoBlend-log.txt` for `AutoBlendTexTools failed` or `source texture not found` entries —
  these explain exactly why a specific texture couldn't be generated (most commonly: the source
  mod providing that texture simply isn't installed in this particular modlist).

## Still stuck?

Open an issue with your `AutoBlend-log.txt` attached:
[github.com/Cl3mus33/AutoBlend/issues](https://github.com/Cl3mus33/AutoBlend/issues).
