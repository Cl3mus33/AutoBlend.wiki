# FAQ

### Does AutoBlend modify my existing mods or save games?

No. It only reads your installed mods/plugins and your game's own files, and writes everything it
generates into its own dedicated output mod/plugin. Nothing else is touched.

### Does this work with Skyrim LE?

The `GameType` setting supports Skyrim LE, but the project's own active testing and the majority of
verification work has been on Skyrim Special Edition. Treat LE support as less battle-tested.

### Do I need to run this every time I change my modlist?

Only if you add/remove/reorder mods that affect landscape textures or the meshes that use them.
Since AutoBlend resolves everything from your *current* load order at run time, re-running it after
a modlist change is the safe default whenever you're unsure.

### What's the difference between "statics", "blending", and "blend" folders?

- `statics` and `blending` are conventions **texture pack authors already use** (e.g. Vanaheimr)
  to ship a hand-made non-blended (or intentionally-blended) sibling of their own textures.
  AutoBlend detects and uses these if present.
- `blend` is **AutoBlend's own** reserved output folder for auto-generated siblings — never
  authored by a third-party mod — so its synthesized output never collides with or shadows either
  hand-authored convention.

See [Configuration Reference](Configuration-Reference) for the full detection logic.

### Why does a mesh get duplicated instead of patched in place?

Most meshes are patched in place — no duplicate needed. A mesh only gets a per-record duplicate
when different records sharing that exact mesh need genuinely different treatment (e.g. one
record's own Alternate Texture resolves to a statics/blending variant and another record sharing
the same mesh doesn't) — duplicating keeps the alpha-blend conversion scoped to only the records
that actually benefit, without affecting every other record sharing that file.

### Does AutoBlend affect performance?

Not by adding overhead — it produces static content (patched meshes + plugin), no scripts, no
runtime logic. Alpha-blending itself can be marginally more expensive to render than alpha-testing
depending on your GPU and settings, same as it would be for any hand-authored blended texture.

### Can I use this alongside PGPatcher / other landscape or PBR patchers?

Yes — AutoBlend only ever changes the alpha-blend mode and (optionally) fills in PBR texture slots
on TextureSets it derives itself; it doesn't touch unrelated shader properties or run any general
mesh optimization. Run order relative to other patchers generally doesn't matter for AutoBlend's
own output, but as always with any generated patch, put it after the mods whose content it's
supposed to be reading from in your load order.

### Where do I report bugs or request features?

[GitHub Issues](https://github.com/Cl3mus33/AutoBlend/issues).
