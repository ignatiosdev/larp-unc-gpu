# larp-unc-gpu: larp on NVIDIA GTX 10 (Pascal) cards

*[Français](README.fr.md)*

A pack that makes the game playable with [larp](https://github.com/larpcity/larp) on NVIDIA GTX 10 cards, which have neither mesh shaders nor hardware ray tracing. Based on [cicicitroen/pascal-gtx10](https://github.com/cicicitroen/pascal-gtx10) and [vp-fraps/pascal-gtx1080ti](https://github.com/vp-fraps/pascal-gtx1080ti). It is built for any Pascal card with 6 GB or more. Development and measurements are done on a GTX 1080 Ti.

> [!CAUTION]
> Download the pack only from the [Releases](https://github.com/vp-fraps/pascal-gtx1080ti/releases), and larp only from [its releases](https://github.com/larpcity/larp/releases). Check the SHA-256 listed in the release. Do not run scripts, `.exe`, `.dll` or zips offered in a pull request, an issue, a comment, Discord or anywhere else.

## Cards

| Card | Status |
|---|---|
| GTX 1080 Ti | 20–22 fps in town (1920x1080 output, `balanced` scale); 22–30 fps reported by players |
| GTX 1080 8 GB | 15–22 fps at render scale 0.4 (original pack) |
| GTX 1070 Ti | 15–23 fps, but one player had a driver crash (`DEVICE_HUNG`) after 9–20 min |
| GTX 1070, Quadro P3000/P4000, other Pascal 6 GB+ | not tested, should work |
| GTX 1060 6 GB | not tested, unlikely (too little video memory) |
| GTX 1060 3 GB, 1050 Ti, 1050 | will not work: the game needs about 5 GB of video memory |

Tried another card? Report it in an issue (works or not, fps).

## Requirements

- Windows 10 or 11, 64-bit, with a recent NVIDIA driver.
- A CPU with **AVX2**.
- About **8 GB free** on the drive holding `C:\Larp` (compiled pipelines grow as you play).
- The game, **unmodified**: larp refuses a `game_scarlett_master.exe` changed by AMRIATO's launcher. Keep a separate copy for larp.

No game files are shipped or modified, and compiled shaders are not shared: larp builds them for your card on first launch.

## Install

1. Download the pack zip from the [Releases](https://github.com/vp-fraps/pascal-gtx1080ti/releases). Its release names the larp version it needs: download that `larp-v…-windows-FULL.zip` from [larp's releases](https://github.com/larpcity/larp/releases) and extract it to `C:\` (it creates `C:\Larp`; another drive works too).
2. Extract the pack zip **into `C:\Larp`**, replacing files.
3. Run **`Jouer-GTX10.cmd`**. It asks for the language, the game folder (drag it into the window, then Enter), the keyboard layout (AZERTY/QWERTY), and keyboard/mouse or gamepad. Answers are saved in `config-gtx10.cmd`; delete it to be asked again.
4. The first launch compiles about 60,000 pipelines (**30 min to 2.5 h**, once, and again after each driver update). If it crashes, add `set "GTX10_THREADS_MENU=2"` to `config-gtx10.cmd` and run again: finished work is kept.

Full walkthrough, including updating from an older version: [GUIDE.en.md](GUIDE.en.md).

## What it does

- **Mesh shader emulation** (`bin\d3d12.dll`, [meshemu](meshemu)), with lighter "corner" shaders.
- **larp with the GTX10 patch** ([sources](larp)), plus:
  - "optimized" far shadows, redrawn one frame in three (F10 > Far shadows: full, optimized, light);
  - sound decoding ahead of time and on separate threads, against crackling;
  - CPU and stability tweaks taken from VODKA, opex and open larp PRs;
  - crowd and traffic density in F10.
- **FSR 3.1** in place of the game's FSR 4, which gives a black screen on these cards. Sharpening is set with `GTX10_NETTETE` (`off` to `1`, default 0.5).
- **Launcher**: French/English, AZERTY/QWERTY, keyboard or gamepad button prompts, tuned graphics settings.
- **Measuring tools**: [`outils/campagne.ps1`](outils/campagne.ps1) benchmarks a fixed save and view; `LARP_CARD_TIMES=300` logs GPU time per program.

## Performance and settings

Measured on a GTX 1080 Ti. The defaults are about **+10 %** over the original pack: light far shadows +6–8 %, Reflex off +5 %, one queue +4–5 %. Render scale below `balanced` gains little, because the card is limited by the number of objects drawn more than by pixels. A 1280x720 output gives +12 % with a blurrier picture. Details (French): [docs/NOTES.md](docs/NOTES.md).

Known issues:
- In town, "optimized" shadows give no gain over full shadows. For more fps there, use F10 > Far shadows > light.
- Sound can still crackle when many sounds start at once.

### Turning a setting off

Every setting below is on by default. To turn one off, add its line to `config-gtx10.cmd`; remove the line to go back to the default.

| Setting | To turn it off |
|---|---|
| "optimized" far shadows | `set "GTX10_OMBRES=off"` (full) or `=far` (light), or F10 > Far shadows |
| Reflex off, one queue | `set "LARP_REFLEX=on"`, `set "LARP_ONE_QUEUE=0"` |
| lighter meshemu shaders | `set "MESHEMU_CORNER_SET=off"` |
| sound kept in RAM | `set "LARP_AUDIO_LOCK=0"` |
| command lists on worker threads (**first suspect if the game crashes**) | `set "LARP_DEFER_LISTS=0"` |
| other CPU tweaks | `LARP_KEEP_EMPTY_HEAPS`, `LARP_TILES_BARRIER`, `LARP_DESCRIPTOR_STRIPES`, `LARP_TEXTURE_AT_CACHE`, `LARP_OPT_FEED_UNLOCKED`, `LARP_COPY_MEMO`, `LARP_ONE_LOCK_BIND`, `LARP_SCRATCH_REUSE`, `LARP_MIPS_TRIM_ONCE`, `LARP_WAIT_SPIN_US`: set to `0` |

## Tips

- **Every start is slow**: the NVIDIA shader cache is full. In NVIDIA Control Panel > Manage 3D settings > Global Settings, set **Shader Cache Size** to 100 GB or Unlimited.
- **In game**: `F10` larp menu (`F6` gives the mouse back), `F9` performance panel. Lighting can be tuned live in `ambient-live.txt` ([docs/REGLAGES.md](docs/REGLAGES.md), French).
- **Gamepad**: Xbox pads work as is. For PlayStation pads, put `SDL3.dll` ([SDL 3](https://github.com/libsdl-org/SDL/releases)) in `bin\`.
- **FSR 4** (optional): [HelixSR](https://github.com/lonewolf0622/HelixSR) works with this pack but is not bundled. In `bin\fsr\`, rename `amd_fidelityfx_upscaler_dx12.dll` to `amd_fidelityfx_upscaler_dx12.amd.dll`, then copy in the `HLX-FSR4\amd_fidelityfx_upscaler_dx12.dll` from its official zip. `bin\fsr\HLX_FSR.log` should say "tier 1".

### Keys (keyboard + mouse profile)

| Action | QWERTY | AZERTY |
|---|---|---|
| Move | W A S D | Z Q S D |
| Aim / shoot | right click (or Z) / left click | right click (or W) / left click |
| Jump / sprint / melee | Shift / Ctrl / Space | Shift / Ctrl / Space |
| Crouch / cover | R / Q | R / A |
| Enter / open | F | F |
| Horn / lights | G / H | G / H |

Change them in `controls-qwerty.ini` / `controls-azerty.ini` or in game (F10 > Controls).

## Build

Rust, the VS C++ Build Tools and Windows SDK 10.0.22621 or later, then `outils\compiler-larp.ps1` and `outils\compiler-meshemu.ps1`. See [docs/COMPILER.md](docs/COMPILER.md) (French). [CLAUDE.md](CLAUDE.md) describes how the pack is tuned with Claude Code.

## Licenses and credits

larp, meshemu and the pack are GPL-3.0; FSR 3.1 is under AMD's license. Ideas and code come from larp, meshemu (JamieTheAnything), VIctory-Hydra, AMRIATO, darner-nomesh-patch, VODKA, opex, ReVIctory and open larp PRs. Sources are listed in [docs/NOTES.md](docs/NOTES.md).
