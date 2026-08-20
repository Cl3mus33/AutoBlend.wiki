# Installation

## Requirements

- Skyrim Special Edition (Anniversary Edition or not — DLC/Creation Club content is detected
  automatically when present).
- Windows.
- One of: Mod Organizer 2, Vortex (or another mod manager that merges into the Data folder like
  Vortex does), or a manual/no-mod-manager install.

## 1. Download

Grab the latest `AutoBlend-<version>-win-x64.zip` from the
[Releases page](https://github.com/Cl3mus33/AutoBlend/releases/latest).

## 2. Install it like a mod

AutoBlend needs to run *through* your mod manager's virtual file system so it can see your merged
load order exactly like the game does — don't just run it from a random folder if you use MO2.

### Mod Organizer 2

1. Extract the zip into its own folder under your MO2 instance's `mods/` folder (e.g.
   `mods/AutoBlend/`) — either manually, or via MO2's "Install Mod" dialog pointed at the zip.
2. Enable the "AutoBlend" mod in MO2's mod list (a plain, unregistered folder under `mods/` that
   MO2 doesn't know about won't participate in the virtual filesystem merge that AutoBlend's own
   runtime dependencies need).
3. Add `AutoBlend.exe` to MO2's executables list (Tools icon in the toolbar, or right-click the exe
   → "Add as executable"), so it launches through MO2's virtual filesystem.
4. Launch it from MO2, not directly from Explorer.

### Vortex / manual install

1. Extract the zip anywhere convenient — it doesn't need to live inside your Data folder.
2. Run `AutoBlend.exe` directly.
3. In the launcher, set **Mod Manager** to **None / Vortex** and point **Game Location** at your
   Skyrim install folder. Since Vortex (in its default deployment mode) merges everything directly
   into the real Data folder, AutoBlend just reads that folder like the game does — no extra
   configuration needed.

## 3. First run

See [Getting Started](Getting-Started) for a full walkthrough of the launcher's settings.

## Uninstalling

AutoBlend itself never modifies your existing mods or plugins — everything it generates goes into
its own output mod/plugin (whatever you set as **Output Location**, defaulting to a mod named
"AutoBlend Output" in the launcher's own default). Disabling or deleting that output mod, and
removing the AutoBlend tool mod itself, fully removes it with nothing left behind in your load
order.
