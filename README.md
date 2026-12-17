# Thrust Profiler

Space Engineers 2 prototype plugin. Select a grid in the terminal Control Panel to see its max thrust in each of the six directions and its empty mass (shown under Mass / PCU / Owner on the right), and name thrusters by direction with one key.

## Before you run it

This is a prototype plugin, not part of the game. A plugin is code that runs inside Space
Engineers 2 with the same access to your PC as any program you start, and it is not signed or
checked by anyone. Only run it if you trust where you got it from, and back up any
save you care about first.

**Playtests:** plugins should ideally not be used in Keen's playtests, because they can interfere
with the data Keen collects there. If you use them in a playtest anyway, that is at your own discretion.

## Download and install (no building needed)

**Needs greensutil:** this plugin requires `GreensUtil.dll` (greensutil, GreenDAS's shared helper plugin). GreensUtil is a **separate plugin and is not in this zip**: download it from **[GreensUtil releases](https://github.com/GreenDAS/GreensUtil/releases/latest)** and put `GreensUtil.dll` **first** in `-plugins:`, ahead of this plugin.

You only need the plugin zip below. The source code is separate: get it from the green **Code**
button if you want it (see [Build it yourself](#build-it-yourself)).

1. Download **[ThrustProfiler.zip](https://github.com/GreenDAS/ThrustProfiler/releases/latest/download/ThrustProfiler.zip)**. It holds only the plugin, no source code.
   (It's also on this repo's [Releases](https://github.com/GreenDAS/ThrustProfiler/releases) page, on the right.)
2. Unzip it anywhere. Keep `ThrustProfiler.dll` and `0Harmony.dll` together in the same folder;
   the plugin needs Harmony next to it.
   Download greensutil separately from [GreensUtil releases](https://github.com/GreenDAS/GreensUtil/releases/latest) (once, for all GreenDAS
   plugins) and unzip it next to these files, or into a `GreensUtil` folder beside this plugin's folder.
3. Double-click `launch.cmd`. It finds Space Engineers 2 through Steam and starts it with greensutil and the plugin.
   If it can't find Steam, run `.\find-game.ps1 -SteamDir "<folder containing steam.exe>"` once in PowerShell.
4. Load a world, sit in a cockpit, open the terminal (Control Panel) and select the grid row at the top of the block list.

Prefer starting from Steam? In your Steam library, right-click Space Engineers 2, choose
**Properties**, and in **Launch Options** add the full paths to the DLLs, with **GreensUtil.dll first**:
`-plugins:"C:\full\path\to\GreensUtil.dll;C:\full\path\to\ThrustProfiler.dll"`

To run several plugins at once, list every DLL inside one `-plugins:"..."`, separated by semicolons.
The game loads plugins left to right, so greensutil has to come before every plugin that uses it.
If you already run another GreenDAS plugin, list GreensUtil.dll only once, at the start.

## What it does

- Grid row selected: max thrust Forward, Backward, Up, Down, Left and Right, relative to the seat you sit in.
  Nobody seated: the first cockpit on the grid. No cockpit: the grid's own axes. A direction shows
  "(now ...)" when thrusters are off, unpowered, out of fuel or weak in this atmosphere.
- Empty mass: the grid's mass without cargo and crew (the game's own Mass figure includes them).
- Name thrusters: press the key while seated and every thruster on that grid gets the direction it pushes
  added to its current name, e.g. "Atmospheric Thruster 1m Up". Nothing is renamed until you press it;
  pressing again replaces the direction word instead of adding another.

## Keys

- NumpadMultiply - name every thruster on your grid by direction (while seated) - `nameThrusters`

To rebind, create `keys.json` next to `ThrustProfiler.dll`, e.g. `{"nameThrusters": "Keyboard::F6"}`.

## Known limits

- Single player only (it reads the in-process server).
- Main grid only: thrusters on rotor/piston subgrids are not counted or renamed.
- Direction words are English.
- Built against Space Engineers 2 4.1.1.97 (Steam). A game update can break it.

## Logs

- Plugin: `%APPDATA%\SpaceEngineers2\ThrustProfiler\`
- Game: `%APPDATA%\SpaceEngineers2\Temp\Logs\` (search for "Plugin NOT loaded" if nothing happens)

## Third-party

Uses [Harmony](https://github.com/pardeike/Harmony) (`0Harmony.dll`), MIT licence - see
`0Harmony-LICENSE.txt`.

## Build it yourself

You only need this if you want to change the code: the plugin zip above already has a built copy.

1. Install Space Engineers 2 from Steam. The build uses the game's DLLs from your own install;
   none are included in this repo.
2. Install the [.NET SDK](https://dotnet.microsoft.com/download), version 9 or newer
   (the game runs on .NET 9).
3. Get `GreensUtil.dll` from the [GreensUtil releases](https://github.com/GreenDAS/GreensUtil/releases/latest). The build looks for it at
   `..\Multiplayer\GreensUtil\bin\Deploy\GreensUtil.dll`; anywhere else, add
   `-p:GreensUtilDll=C:\full\path\to\GreensUtil.dll` to the build command. It is only referenced, never
   copied into the output.
4. Download this repo (green **Code** button, then **Download ZIP**, or `git clone`), open
   PowerShell in its folder and run:

   ```powershell
   dotnet build -c Release
   ```

   The first build finds the game through Steam by itself. `ThrustProfiler.dll` and `0Harmony.dll`
   appear in `bin\Release\`. Use them like the files in the plugin zip.

Handy scripts in the repo:

- `run-game.ps1` builds, deploys a copy to `bin\Deploy` and launches the game.
- `publish-release.ps1 -Version <x.y.z>` builds the plugin zip and publishes it as a GitHub release.
- `package.ps1` makes a shareable zip in `dist\`.

## Unofficial plugin and credits

This is an unofficial, fan-made plugin for Space Engineers 2. It is not made, endorsed or
supported by Keen Software House. Space Engineers 2 and its game code, assets and trademarks
belong to [Keen Software House](https://www.keenswh.com/).

The project was started from Keen's SE2 prototype plugin scaffold (the PrototypeEngineers
skill in [Se2PrototypeHubandSkill](https://github.com/KeenSoftwareHouse/Se2PrototypeHubandSkill)),
including the vendored `SE2Core\` folder (MIT licence, (c) Keen Software House s.r.o.; see
THIRD-PARTY-NOTICES.txt), and has been modified. This repository contains no
game files, game assets or decompiled game code: the game's DLLs are referenced from your own
Steam install at build time.

## Licence

The plugin's own code is MIT-licensed: see `LICENSE`. Keen's `SE2Core\` and template scripts keep their own MIT licence (`THIRD-PARTY-NOTICES.txt`).
