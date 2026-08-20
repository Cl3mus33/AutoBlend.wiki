# Configuration Reference

AutoBlend's full configuration lives in `%APPDATA%\AutoBlend\settings.json`, shared between the
native and WPF shells. Most fields have a matching control in the launcher (see
[Getting Started](Getting-Started)); a few are JSON-only. This page documents every field.

## Core paths

| JSON key | Type | Description |
|---|---|---|
| `GameLocation` | string | Skyrim SE install folder (containing `Data\`). |
| `GameType` | int | `0` = Skyrim SE, `1` = Skyrim LE. |
| `OutputLocation` | string | Folder AutoBlend writes its generated mod into. |
| `ModManager` | int | `0` = None/Vortex, `1` = Mod Organizer 2. |
| `Mo2InstancePath` | string | MO2 instance root (containing `ModOrganizer.ini`). |
| `Mo2ProfileName` | string | MO2 profile name, default `"Default"`. |

## Detection rules

| JSON key | Type | Description |
|---|---|---|
| `LandscapeFolderRules` | array of `{FolderName, TypeLabel}` | Sub-folder names checked next to a landscape texture (default: `statics`→"Statics", `blending`→"Blending", `blend`→"Blend"). Presence of any one of these next to a texture used by an alpha-tested shape triggers the patch. `blend` is AutoBlend's own reserved auto-generation output folder — never third-party-authored — while `statics`/`blending` are conventions several texture packs already use. |
| `MeshBlacklist` | array of wildcard strings | Meshes matching any pattern here are always skipped. Default: `*\glass\*`, `*\ice\*`, `*\trees\*`, `*\actors\*`. |
| `EditorIdBlacklistKeywords` | array of strings | Case-insensitive substrings; a record whose EditorID contains one is skipped. Default: `ice`, `frozen`, `glass`, `unique`. |
| `TextureSetNamingTemplate` | string | Template for generated TextureSet EditorIDs. Tokens: `{Type}` (from the matched rule's `TypeLabel`) and `{Name}` (the source texture's own EditorID). Default: `"{Type}{Name}"`. |

## Auto-generation

| JSON key | Type | Description |
|---|---|---|
| `AutoGenerateMissingStatics` | bool | When true (default), a landscape texture with no existing `statics`/`blending`/`blend` sibling anywhere in the load order — but matching `AutoGenerateAllowlist` — gets an opaque `blend` sibling synthesized on the fly (alpha channel stripped to fully opaque, RGB untouched) instead of being left unpatched. |
| `AutoGenerateAllowlist` | array of wildcard strings | Gates *which* textures `AutoGenerateMissingStatics` is allowed to synthesize a sibling for. Every alpha-tested landscape texture is structurally "eligible", but not every one needs a statics variant, so generation only runs for entries explicitly listed here. Ships with the base game/DLC/Beyond Skyrim landscape textures the project has hand-verified need one — editable via the launcher's "Edit Allowlist..." dialog. See also [Mod-Provided Allowlists](Mod-Provided-Allowlists) for how texture pack authors can extend this without you editing anything by hand. |
| `GeneratePbrSlots` | bool | See [PBR Support](PBR-Support). Off by default. |

## Localization / UI (native shell only)

| JSON key | Type | Description |
|---|---|---|
| `UiLanguage` | string | `en`, `fr`, `es`, `de`, `it`, or `pt-BR`. |
| `UiTheme` | string | `system`, `light`, or `dark`. |

## How detection actually works, briefly

For a texture like `textures\landscape\dirt02.dds`, AutoBlend checks (in `LandscapeFolderRules`
order) whether a `statics`, `blending`, or `blend` sibling exists next to it:
- For any `*\landscape\...` path, the sibling folder is inserted right after `landscape` itself
  (e.g. `textures\landscape\statics\dirt02.dds`) — matching how packs like Vanaheimr ship theirs.
- For any other category (architecture, dungeons, clutter, ...), the sibling sits as the immediate
  parent of the file (e.g. `textures\dungeons\mines\statics\rock01.dds`).

If none exist and the texture is in `AutoGenerateAllowlist`, AutoBlend synthesizes a `blend`
variant automatically (see `AutoGenerateMissingStatics` above). Otherwise, that texture — and any
shape whose default diffuse resolves to it — is left untouched.

## Editing settings.json by hand

You can edit `%APPDATA%\AutoBlend\settings.json` directly with any text editor while AutoBlend
isn't running; the launcher reloads it on next start. This is mainly useful for scripting/CI setups
or for copying a known-good configuration between machines. The launcher's "Save Config As..." /
"Load Config..." buttons do the same thing through a file picker, for keeping several named
profiles (e.g. one per modlist) around without needing a separate copy of the exe for each.
