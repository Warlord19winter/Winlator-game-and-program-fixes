## Updates for this repo

added the bookworm adventures deluxe fix

## You supply your own game files

Nothing here includes copyrighted material. Bring your own game installers
from GOG, Steam or wherever you bought them. The fixes are configs and
settings — wrappers like cnc-ddraw come from their own projects. Each
game's folder says what it needs and where it goes.

# Winlator Game Fixes

# Getting stubborn Windows games running on Winlator

Per-game fixes for Windows games on Winlator on Android — black screen
fixes, DLL wrappers and container settings that work on Adreno and Turnip.

## Tested Devices

| Device | Cpu | Gpu | Ram | Storage | FPS |
|---|---|---|---|---|---|
| S24 Ultra | Snapdragon 8 Gen 3 | Adreno 750 | 12GB | 256GB |  |
| Red Magic 9 Pro | Snapdragon 8 Gen 3 | Adreno 750 | 12GB | 256GB |  |

links to specs for phones

https://global.redmagic.gg/pages/redmagic-9-pro-specs

https://www.samsungmobilepress.com/media-assets/galaxy-s24-ultra?tab=specs

## Quick start

Install Winlator first — these are tested on Winlator.

Install your game inside Winlator from its own setup .exe, then:

- open the game's folder in this repo
- copy the listed files next to the game's .exe inside Winlator
- set the container options in tab `win conponents` to `builtin(wine)`
- Go back to winlator main screen tap on the hamburger icon in the top left and select `Shortcuts`
- select the 3 dot icon, select the `Settings`, in the `win components` set all in that tab to `builtin(wine)`
- launch the Game/Program with 

## How the fixes are laid out

Each game gets its own folder. Inside is a short README — the problem, the
exact fix and the Winlator settings — plus any config files you drop in,
like a tuned ddraw.ini.

## Applying a fix

Most fixes are the same shape:

- copy the fix files next to the game's .exe inside Winlator's drive
- in the container settings, set any DLL override the README lists to
  native, so Wine uses the dropped-in DLL instead of its own
- set the graphics and screen options it names
- launch from Winlator

## What's here

**Games**

| Game | Problem | Fix |
|---|---|---|
| `BookWorm Adventures Deluxe` | DirectDraw black screen | `cnc-ddraw + tuned ddraw.ini` |

## The common fixes

A few fixes cover most old Windows games, and each game's README says which
it uses:

- **cnc-ddraw.** Old 2D games render through DirectDraw, which Wine chokes
  on, so the screen goes black. cnc-ddraw is a drop-in ddraw.dll that
  re-implements DirectDraw on OpenGL — drop it next to the .exe and set the
  ddraw override to native. https://github.com/FunkyFr3sh/cnc-ddraw
- **DXVK over WineD3D.** For Direct3D games, DXVK (D3D to Vulkan to Turnip)
  is usually faster than WineD3D (D3D to OpenGL to Gladio). Switch the
  container's DX wrapper to DXVK.
- **DLL overrides.** Telling Wine to load a native DLL over its own builtin
  is how a dropped-in wrapper actually gets used.
- **Container settings.** Graphics driver, screen size and audio, set per
  game.

## Known rough edges

- Performance — the game runs as x86 under box64, so heavy titles lag. Cap
  the frame rate in the wrapper config and pin the big cores in the
  container.
- Controllers are unreliable — SDL's joystick subsystem wants udev, which
  Android does not expose. Same problem as native games.
- Audio — the container's audio driver matters; ALSA often finds no card,
  so try the other drivers if a game is silent.
- DirectDraw games need the ddraw override set to native, or Wine loads its
  own ddraw and the black screen stays.
- Some retail discs check for the CD. GOG versions avoid that.
