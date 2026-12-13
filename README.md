# yamt-vita
Yet another (re)mount tool kernel plugin for PS Vita/PS TV

Requires enso, compatible ONLY with firmware 3.60 and 3.65.

# About this fork
This is a modified version of [SKGleba/yamt-vita](https://github.com/SKGleba/yamt-vita) v4.0. It fixes the SD2Vita wakeup bug and lets the project build with the current VitaSDK. The wakeup fix has been tested on a PS Vita 1000 with an SD2Vita and a 256 GB microSD card.

## SD2Vita wakeup fix (full version only)
With an SD2Vita, every time the console wakes up from sleep the system shows "To use this memory card, restart the PS Vita system" (upstream [issue #27](https://github.com/SKGleba/yamt-vita/issues/27)). Choosing "No" keeps everything working, but the prompt comes back on the next wakeup.

Cause: on wakeup SceSdstor re-reads the MediaID of the card in the gamecard slot. Plain microSD cards don't have one, so the system decides a different memory card was inserted.

Fix: `yamt_helper.skprx` now spoofs a constant MediaID for the gamecard slot, the same way gamecard-microsd and StorageMgr do:
 - SceSdstor hooks at `0x142C` (get partition), `0x2C58` (write) and `0x3D54` (MediaID), and the MediaID buffer at data segment `0x1720`.
 - At boot the card is removed and re-inserted once (`0x3BC9` / `0x3BD5`), so the spoofed MediaID is used from the start, and then the YAMT partitions are remounted.
 - It only runs when a partition is assigned to the gamecard slot (`gcd` or `ext`).

Side effects:
 - Boot takes about 0.5 s longer (two 200 ms delays plus the remount). Read/write speed, game launches and wakeup time are not affected.
 - The lite version has no helper module, so it does not get this fix. Use the full version.

If something goes wrong, uninstall YAMT with the installer. If ux0 is unavailable and the installer can't run, remove the `ur0:tai/yamt_helper.skprx` line from `ur0:tai/config.txt`. To check whether the fix ran, enable file logging in the driver settings and look for the `gcd hooks:` and `gcd wakeup fix:` lines in `ur0:temp/yamt_helper.log`.

## Build fixes
The upstream sources no longer build with current tools (CMake 4, GCC 15 from VitaSDK). Changes:
 - `cmake_minimum_required` raised from 2.8 to `3.5...3.31` in all CMakeLists.
 - Added missing prototypes (`tai_init`, `module_get_offset`, `module_get_export_func`, `ksceSdifGetSdContextGlobal`, `ksceSdifReadSectorSd`, `ksceSdifWriteSectorSd`, `yamtUserCmdHandler`, `vshPowerRequestColdReset`).
 - `ksceKernelGetSysbase` is mapped to `ksceSysrootGetSysroot`: VitaSDK renamed it, and the NID (`0x3E455842`) is the same.
 - Fixed pointer type casts in the helper and the user plugins, and a `return -1` in a `void` function in the installer.

These changes don't affect runtime behaviour.

# Features
 - Ability to remount all partitions
 - Clean sd2vita patch system
 - No boot delays as found in i.e gamecard-microsd
 - Basic & noob-friendly gui manager included.

# Installation
 1) Remove the previous driver, if you had yamt - remove it with the NEW installer.
 2) Install the vpk
 3) Open the app, choose the option that suits you.
	- Lite version is intended for normal users, it provides basic mounting and format options.
	- Full version is recommended for advanced users, it packs all the important storage managing tools.
 4) Reboot, you should be able to access a new menu under the "Devices" tab in the System Settings app.
 
# Usage [basic]
 I think that the basic usage is pretty straightforward, just use the menu in Settings->Devices->Storage Devices.
 
# Usage [advanced]
 - You can remount every partition with yamt.
 - Developer options in driver settings provide some useful storage functions like formatting.
 - In the 'Custom partitions" tab you have all the partitions listed excluding pseudo partitions like lma0.
 - You can edit the assignements of the listed partitions, take a look at https://wiki.henkaku.xyz/vita/SceIofilemgr#Mount_Points.
   - i.e if you set sa0 to [ext; act; entire] it will bind sa0 to the sd2vita's main partition at boot.
 
# Uninstallation
 - You can uninstall YAMT via the provided installler.

# Manual Installation
 1) Add yamt.skprx to enso's boot_config.txt
 2) Add yamt.suprx to tai config.txt under \*NPXS10015
 3) Add yamt_helper.skprx to tai config.txt under \*KERNEL
 
# Notes
 - To compile, install [VitaSDK](https://vitasdk.org) and the taihen package (`vdpm taihen`), then run ". create_vpk.sh".
 - You can format the SD/USB to TexFAT from the developer options menu in the driver settings tab.
 - If the USB/PSVSD mount fails, setting legacy mode in driver settings may help.
 - Before updating from a beta release, use enso's "fix boot configuration".
 - The project is still WIP, report all bugs.
  
# Credits
  - TheOfficialFlow, xyz for their work on vitashell/gamesd
  - Team Molecule for enso and henkaku
  - xyz (gamecard-microsd) and CelesteBlue (StorageMgr) for the gamecard-slot MediaID spoof used in the wakeup fix

