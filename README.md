<img src="Git Banner Art.png" width="1024" height="384">

# Sonic.exe R36 Port

A native ARM64 port of **Sonic.EXE** for the R36S and other ARM64 Linux handhelds running ArkOS.

This project uses a custom GameMaker engine runner to play the original game directly, without requiring Windows, Wine, or x86 emulation.

## Features

- Native ARM64 execution.
- Custom GameMaker bytecode interpreter.
- SDL2 graphics, audio, and controller support.
- Keyboard and gamepad input.
- Configurable controls and settings.
- Optimised texture loading and memory management.
- Automatic game file extraction.

## Requirements

- An ARM64 Linux handheld (R36S recommended).
- ArkOS or a compatible Linux distribution.
- An original copy of Sonic.EXE.

**Note:** The game itself is not included with this project. You must provide your own copy.

## Compatibility

The port has been tested on the following hardware and operating systems:

**Tested Devices**
- R36S
- R36H Pro Max

**Tested Operating Systems**
- dArk4Clone
- dArkOSen

Other ARM64 Linux handhelds and ArkOS-based distributions may also be compatible but have not yet been tested.

## Installation

### 1. Obtain the game files

You will need the original `SONIC.EXE` installer.

The port includes an extraction utility that can unpack the original installer.

You can either:
- Place `SONIC.EXE` in the game folder on your device and let the launcher extract it on first launch.
- Extract the game files on a PC using the included extraction utility.

### 2. Install the port

Copy `Sonic.EXE.sh` into your ArkOS Ports directory:

`/roms/ports/`

Create a folder named `sonicexe` alongside the launcher:

`/roms/ports/sonicexe/`

The folder should contain:

- `sonicexe`
- `extract_sonic`
- `sonicexe.cfg`
- `SONIC.EXE` or the extracted game files (`data.win` and required audio files).

Refresh your EmulationStation game list.

Sonic.EXE should now appear under **Ports**.

## Controls

| Input | Action |
|---|---|
| D-pad / Left Stick | Movement |
| Button 0 | Jump |
| Button 1 | Interact |
| Start | Confirm / Enter |
| Select | Escape |
| L1 / R1 | A / S |
| Start + Select (Hold) | Quit |
| L2 + R2 (Hold) | Quit |

Controls can be remapped through `sonicexe.cfg`.

Keyboard input is also supported. Press **F10** to quit.

## Configuration

The `sonicexe.cfg` file allows you to customise controls and various game settings.

Available options include:

- Controller button mappings.
- Raw controller input mode.
- Player name displayed in-game.
- Texture memory budget.
- VSync and frame rate settings.
- Texture filtering.

For controllers that aren't recognised correctly, `JOYDEBUG=1` can be used to display raw controller button inputs.

## Troubleshooting

### Controller not responding

The title screen is an introductory sequence and does not accept input. Wait approximately 10 seconds for the game to advance.

On the Data Select screen, press **Start** to continue.

If the controller still doesn't respond:

1. Check `sonicexe/log.txt` for controller input messages.
2. Try enabling `rawpad=1` in `sonicexe.cfg`.
3. Adjust the controller mappings to match the inputs reported in the log.

### Performance issues

If you experience slowdowns or stuttering, try:

- Disabling VSync (`vsync=0`).
- Reducing the texture memory budget (`texbudget=96`).
- Enabling the FPS counter (`fps=1`).

Performance may vary depending on the device and available memory.

### Log files

The port generates a log file at:

`sonicexe/log.txt`

This can be useful when reporting bugs or troubleshooting issues.

## Building from Source

The project can be compiled directly on ARM64 Linux.

Required dependencies:

- GCC / build-essential
- SDL2 development libraries
- SDL2_mixer development libraries
- zlib development libraries

Build using:

    make

For cross-compilation on a PC using Docker:

    ./build-arm64-docker.sh

To build without audio support:

    make sonicexe-noaudio

## Project Status

The port has been tested successfully on all hardware and operating system combinations listed in the Compatibility section.

**No known bugs have been identified during testing on these configurations.**

Further testing on additional hardware and operating systems is welcome.

## Credits & Disclaimer

**Original Game:** Sonic.EXE by MY5TCrimson.

**Development:** AnubisWithCoffee.

**Development Assistance:** Claude (Anthropic).

This project is an independent porting effort and is not affiliated with or endorsed by the original creator.

No original game assets are distributed with this project. Users must provide their own legally obtained game files.

Please respect the original creator's work and do not redistribute the game files without permission.
