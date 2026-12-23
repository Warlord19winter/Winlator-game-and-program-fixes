## Updates for this repo

rough guide for now

added the bookworm adventures deluxe fix

## You supply your own game files

Nothing here includes copyrighted material. Bring your own game installers
from GOG, Steam or wherever you bought them. The fixes are configs and
settings — wrappers like cnc-ddraw come from their own projects. Each
game's folder says what it needs and where it goes.

# Winlator Game Fixes

# Getting Windows games running on Winlator

Per-game fixes for Windows games on Winlator on Android — black screen
fixes, DLL wrappers and container settings that work on Adreno and Turnip.

**Games**

| Game | Problem | Fix |
|---|---|---|
| `BookWorm Adventures Deluxe` | DirectDraw black screen | `cnc-ddraw + tuned ddraw.ini` |

## Tested Devices

| Device | Cpu | Gpu | Ram | Storage | FPS |
|---|---|---|---|---|---|
| S24 Ultra | Snapdragon 8 Gen 3 | Adreno 750 | 12GB | 256GB |  |

links to specs for phones

https://www.samsungmobilepress.com/media-assets/galaxy-s24-ultra?tab=specs

## start of setup

Install Winlator first by download the apk here

https://github.com/brunodev85/winlator/releases/tag/v11.3.0

- then navigate to the downloaded apk and tap to install
- if the message of "This app might be harmful" just ignore and tap to install
- open winlator, winlator might ask to use storage grant winlator access winlator will setup its internal files
- next click on the plus icon + in the top right and create a container
- click on the 3 dots on the container tab and select `Edit`
- set the container options in win components tab  to `builtin(wine)`
- next launch the container to install the Game/Program
- locate the installer .exe and double tap to install wait for the Game/Program to install
- Go back to winlator main screen tap on the hamburger icon in the top left and select `Shortcuts`
- select the 3 dot icon of Game/Program, select the `Settings`, in the `win components` set all in that tab to `builtin(wine)`
- launch the Game/Program with the `Play` icon


## Applying the fixes to Game/Programs

- locate the dll files that downloads and move them to the folder with the .exe that starts the Game/Program

the location of the Game/Program should be in D: drive in winlator file explorer
Drive D: is the downloads folder

the game book worm adventure is located here

Drive C:\Programs(x86)\PopCap Games\BookWorm Adventure Deluxe
