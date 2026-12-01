# blender-hkx

An addon for Blender 5.0 to import/export Skyrim animations (HKX files)

64-bit HKX files are also automatically converted and loaded using `serde-hkx`.

```txt
converter/          <- Converter dir
  ├─ blender-hkx.exe
  └─ hkxc.exe
```

## Note

This addon requires the use of Havok software, which I do not have permission to redistribute. To use it, you need to gain access to the Havok SDK and build the C++ source code yourself.

## About

This is a complete solution for importing and exporting Skyrim animations to and from Blender. It can handle:

- Regular animations
- Paired animations
- Additive animations
- Annotations
- Float tracks

The addon depends on an external program to pack and unpack the compressed Havok animations. Place this program anywhere on your computer and enter its location in the Addon preferences in Blender.

Both importing and exporting requires a Havok skeleton file, since Havok animation files only contain an anonymous list of bones. The skeleton is required to make sure the bones are read or written in the right order.

The converter can only read 32 bit HKX files (original Skyrim), but it can write either 32 or 64 bit files (Skyrim SE). This applies to both skeletons and animations.

Havok expects animations to be sampled at 30 fps. If you have created an animation with a different frame rate, it may not turn out exactly the same as it looks in Blender.

## Import

Located in File>Import.

If an Armature object is selected, the animation will be added to it. Otherwise, an Armature object will be imported along with the animation.

To import a paired animation, you need the individual skeleton files (not some combined paired skeleton!). Like single animations, paired animations will be added to existing Armature objects if they are selected. Otherwise, they will be imported along with the animation.

Any annotations in the animation will be imported as Pose Markers (can be enabled in the Action Editor).

Any float tracks in the animation will be imported as custom properties on the Armature object.

## Export

Located in File>Export.

Select one or two armatures, enter Pose mode and select all the bones that should be exported. The exporter uses the final visible pose (i. e. after constraints and drivers).

Paired animations should be made with two separate Armature objects, not a combined one. They will be merged properly by the converter.

If the 'Additive' option is toggled on, bone transforms will be saved as offsets from the rest pose instead of as a final pose. This is typically only used for specific addon animations.

Any Pose Markers in the current Action of the selected Armature object will be exported as annotations.

Any custom properties on the Armature object will be exported as float tracks, if they are keyframed in the current Action.

## Build instructions

The converter (`blender-hkx.exe`) is built with [xmake](https://xmake.io) and MSVC. The
Blender addon itself (`io_hkx_animation/`) is plain Python and needs no build.

### What you need

- **Visual Studio** (or the Build Tools) with the **Desktop development with C++**
  workload. Verified with VS 2026 (MSVC 14.5x); the 2010 Havok libraries link fine with
  the current toolset, no older toolset required.
- **xmake** 3.x (`winget install xmake` or the installer from xmake.io).
- **Havok SDK 2010 2.0-r1**, the PC XS package
  (`Havok_Physics_Animation_2010-2-0_PC_XS_win32_VS2008_keycode_perpetual_20101115.zip`).
  It cannot be redistributed: obtain it yourself. Only its 32-bit VS2008 libraries
  exist, which is why the converter is a 32-bit (x86) program.
- **pugixml**, a git submodule in `extern/pugixml`.

### Layout

`xmake.lua` expects the SDK in a folder named `Havok SDK/2010_2_0`, next to the repo:

```txt
<parent>/
  ├─ blender-hkx/            <- this repo
  └─ Havok SDK/
      └─ 2010_2_0/
          ├─ Source/
          └─ Lib/win32_net_9-0/release_multithreaded/*.lib
```

The SDK zip unpacks as `hk2010_2_0_r1`. Rename it to `2010_2_0`, or keep it and add a
link, from a Command Prompt in `Havok SDK`:

```bat
mklink /D 2010_2_0 hk2010_2_0_r1
```

### Build

```bat
git clone --recursive https://github.com/TheSommelierTLC/blender-hkx
cd blender-hkx
xmake f -p windows -a x86 -m release -y
xmake build -y
```

Output: `build/windows/x86/release/blender-hkx.exe`. Run it with no arguments: it prints
its version banner.

Notes:

- **`-p windows` matters.** Run from Git Bash or MSYS, xmake otherwise picks MinGW and
  fails with `cannot get program for cxx`. No Developer Command Prompt is needed: xmake
  finds MSVC by itself.
- Already cloned without `--recursive`? `git submodule update --init`.
- The warning `includedir '..\Havok SDK0_2_0\compat' not found` is harmless.
- Debug build: `xmake f -p windows -a x86 -m debug -y`, then `xmake build -y`.

### Install

1. Zip the `io_hkx_animation` folder and install it in Blender: **Edit > Preferences >
   Get Extensions > Install from Disk**. Restart Blender after updating it: add-on
   code is only loaded at startup.
2. In the addon's preferences, point the converter path at `blender-hkx.exe` (with
   `hkxc.exe` beside it for 64-bit files, see the top of this page).
