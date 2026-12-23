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

Install Winlator first by download the apk here

https://github.com/brunodev85/winlator/releases/tag/v11.3.0

- then navigate to the freshly downloaded apk and tap to install
- if the message of "This app might be harmful" just ignore and tap to install
- open winlator, winlator might ask to use storage grant winlator access winlator will setup its internal files
- next click on the plus icon + in the top right and create a container
- click on the 3 dots on the container tab and select `Edit`
- set the container options in win components tab  to `builtin(wine)`
- Go back to winlator main screen tap on the hamburger icon in the top left and select `Shortcuts`


- select the 3 dot icon of Game/Program, select the `Settings`, in the `win components` set all in that tab to `builtin(wine)`
- launch the Game/Program with the `Play` icon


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
- **Container settings.** Graphics driver, screen size and audio, set per
  game.
