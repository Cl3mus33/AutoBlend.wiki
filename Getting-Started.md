# Getting Started

This walks through the launcher window field by field. Settings are saved automatically to
`%APPDATA%\AutoBlend\settings.json` as soon as you close the launcher or start a run, so you only
need to set most of this up once.

## The General tab

| Field | What it's for |
|---|---|
| **Config Profile** — Load Config.../Save Config As... | Load or save the current settings as a standalone JSON file. Useful if you run several separate modlists from one shared AutoBlend install and want a dedicated settings file per modlist instead of one shared `settings.json`. |
| **Game Location** | Your Skyrim Special Edition install folder (the one containing `Data\`, not the `Data` folder itself). |
| **Output Location** | Where AutoBlend writes its generated mod (meshes, textures, and the patch plugin). Point this at a dedicated mod folder — e.g. `mods\AutoBlend Output\` in MO2. |
| **Mod Manager** | **None / Vortex** if your load order is already merged into the real Data folder, or **Mod Organizer 2** to read an MO2 instance's virtual filesystem directly without needing to run through MO2's own overwrite mechanics. |
| **MO2 Instance Path** *(MO2 only)* | The folder containing `ModOrganizer.ini` for your instance — this is auto-filled with the currently-selected profile when detected. |
| **Mesh Blacklist** | Wildcard path patterns (e.g. `*\glass\*`) for meshes that should never be touched, even if they'd otherwise match. Defaults cover glass, ice, trees, and actors — surfaces where crisp alpha-testing is usually intentional. |
| **EditorID Blacklist Keywords** | Case-insensitive substrings (default: `ice`, `frozen`, `glass`, `unique`) — any record whose EditorID contains one of these is skipped. |
| **Auto-Generate Allowlist** *(Edit Allowlist... button)* | The list of vanilla/DLC/Beyond Skyrim landscape textures AutoBlend is allowed to synthesize a missing `statics`/`blend` sibling for, when auto-generation is on. See [Configuration Reference](Configuration-Reference). |
| **Generate PBR slots** | When checked, also resolves and fills in a PBR texture pack's Normal/Height/RMAOS slots wherever a PBR variant exists. See [PBR Support](PBR-Support). |

## The Options tab

| Field | What it's for |
|---|---|
| **Language** | GUI language: English, French, Spanish, German, Italian, or Brazilian Portuguese. |
| **Theme** | System / Light / Dark. |

## Running a patch

1. Fill in **Game Location**, **Output Location**, and (if applicable) **Mod Manager**/**MO2
   Instance Path**.
2. Click **Start Patching**.
3. Watch the progress bar — a full modlist typically takes well under two minutes.
4. When it finishes, enable the generated plugin (e.g. `AutoBlend.esp`) in your mod manager's
   plugin list, alongside the output mod itself.

## After the run

The output mod folder contains:
- Patched meshes (either in-place at their original relative path, or as a duplicate when a shape
  needed record-specific treatment — see the README for why).
- Any auto-generated `statics`/`blend` textures.
- `AutoBlend.esp`, carrying derived TextureSets and Alternate Texture overrides for records that
  needed an ESP-level change.
- `AutoBlend-log.txt`, a plain-text summary of the run (counts + any warnings).

**Re-running**: AutoBlend refuses to start if its own previous output plugin is still active in
your merged load order — disable the output mod first, run AutoBlend, then re-enable it. This
stops a run from scanning its own prior output as if it were a genuine third-party mod.
