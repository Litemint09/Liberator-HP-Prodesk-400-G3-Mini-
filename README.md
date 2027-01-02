# macOS 27.2 Golden Gate with Intel HD 630 graphics acceleration (HP ProDesk 400 G3 Mini)

macOS 27.2 running on a Kaby Lake mini PC, with **Metal 3 reported** for the Intel HD 630.

![HP ProDesk 400 G3 Mini running macOS 27.2](LiberatorHPProdesk.png)

## Tested setup

| Item | Value |
|---|---|
| Machine | HP ProDesk 400 G3 Mini |
| GPU | Intel HD Graphics 630 (`8086:5912`) |
| RAM | 16 GB |
| Storage | 256GB nvme |
| Host OS | macOS 26 Tahoe (OpenCore) |
| Target OS | macOS 27.2 Golden Gate (`26B123`) |
| Installer | NullMoth Liberator, Beta 12 |
| GPU fix | [neriiel/uhdguide](https://github.com/neriiel/uhdguide) |
| Display | 1920x1080 over DisplayPort |

Youtube Guide and raw footage: https://youtu.be/nG_T-gWWeTc

System Information on macOS 27.2 shows: Metal 3, 1536 MB VRAM, device ID `0x5912`. The GPU name appears as "Apple M2 Ultra". That is only the label; the hardware is the HD 630.

## Before you start

- A working Tahoe install with OpenCore. Keep it: it is your way back.
- A bootable USB stick and a backup of your EFI folder.
- Xcode Command Line Tools on Tahoe: `xcode-select --install`
- Leave the iGPU as **native Kaby Lake**. Do not spoof it as Coffee Lake. My `PciRoot(0x0)/Pci(0x2,0x0)` entry:

| Property | Value (Data) |
|---|---|
| `AAPL,ig-platform-id` | `00001259` |
| `framebuffer-patch-enable` | `01000000` |
| `framebuffer-stolenmem` | `00003001` |
| `framebuffer-fbmem` | `00009000` |

## Step 1: Install macOS 27 with Liberator

From Tahoe, use the Liberator app (Beta 12) to install macOS 27 to its own volume. Let every step finish, including the graphics driver, before going on. For this chip the graphics path should be `apple`.

## Step 2: Apply the Kaby Lake fix

Stay in Tahoe, with the macOS 27 volumes mounted.

You can use git or download the zip from the neriiel/uhdguide repo

```bash
git clone https://github.com/neriiel/uhdguide.git
cd uhdguide
```
![Path](Path.png)

Open the Terminal and go into the extracted directory

Build the dylib from source instead of using the prebuilt one:

```bash
clang -arch x86_64 -march=x86-64 -dynamiclib -O2 \
  -install_name /Library/NullMoth/lib/kbl_onequeue.dylib \
  -framework Metal -framework Foundation -framework IOSurface -framework CoreFoundation -lobjc \
  -o src/kbl-onequeue/kbl_onequeue.dylib src/kbl-onequeue/kbl_onequeue.m
codesign -f -s - src/kbl-onequeue/kbl_onequeue.dylib
```

Patch the drivers, then install the one-queue fix:

```bash
bash scripts/01-patch-kbl-driver.sh --check
sudo bash scripts/01-patch-kbl-driver.sh --apply

GG=/Library/NullMoth/v3-kit/driver_apple/ggmacho
sudo bash scripts/02-install-onequeue.sh --check --ggmacho "$GG"
sudo bash scripts/02-install-onequeue.sh --apply --ggmacho "$GG"
```
![Terminal Command](Command.png)

The last command should end with `DONE`.

Notes:

- If your volume is not named `macOS 27`, add `--sys "/Volumes/YourName"`.
- "already x86_64" from the first script is fine. There is nothing to patch.
- Without `sudo`, the `02` check can report `ggmacho` as not executable.

## Step 3: Check the backup

```bash
otool -L backups/kbl-onequeue/AppleIntelKBLGraphicsMTLDriver.pre-onequeue | grep onequeue
```

![Otool](otool.png)

No output means the backup is the original driver. If it prints a line, the backup is already patched, and you need to rerun Liberator's driver step to get the original back.

Keep the `uhdguide` folder. The backups live inside it.

## Step 4: Reboot into macOS 27

Check the result there:

```bash
system_profiler SPDisplaysDataType
kmutil showloaded 2>/dev/null | grep -i AppleIntelKBL
```

## Reverting

From Tahoe, inside the `uhdguide` folder:

```bash
sudo bash scripts/02-install-onequeue.sh --revert
sudo bash scripts/01-patch-kbl-driver.sh --revert
```

## Things to know

- If you rerun Liberator's driver step, apply `02-install-onequeue.sh` again.
- The uhdguide author reports slower performance than Tahoe and a Dock that can freeze on right-click.
- Tested on one machine. Sleep, video encoding and long-term stability have not been checked.
- This is experimental. Use it at your own risk.

---

## 1. Fixes and Improvements as of January 2, 2027

### Finder Stability

**Previous issue:** Finder would crash when navigating through certain directories, accessing storage devices, or browsing deeper into system folders.

**Current status:** Finder can now navigate through the folder structure without the previous recurring crashes. An additional AX2 host map patch from the Neriiel UHD guide was applied as part of the troubleshooting process.

### Intel Wi-Fi Connectivity

**Previous issue:** There was no working wireless connection on the Golden Gate installation.

**Current status:** Internet connectivity is now working using the Intel AX201 wireless card.

The setup uses:
- Intel itlwm version 2.3 Stable
- HeliPort application
- OpenCore Kernel configuration

The itlwm kext is configured for macOS kernel version `27`, while my separate Tahoe configuration uses AirportItlwm. This allows the two macOS installations to use their respective wireless configurations.

### Dock Context Menu

**Previous issue:** Right-clicking Dock icons would leave the icons dimmed, and the context menu would not appear.

**Current status:** The Dock context menu is now working. Application icons can be right-clicked normally, and their corresponding context menus appear.

### Menu Bar Responsiveness

**Previous issue:** There was a noticeable delay when clicking menu bar items. The response could take approximately one second.

**Current status:** The menu bar now responds almost immediately, making it feel much closer to the experience on macOS Tahoe.

### Finder Thumbnails and Quick Look

**Previous issue:** Some files appeared as generic icons instead of displaying their thumbnails. Pressing the Space bar also failed to open the expected Quick Look preview.

**Current status:** File thumbnails and Quick Look previews are now working after applying the additional Quick Look configuration patch.

### ZIP File Extraction

**Previous issue:** Double-clicking ZIP archives could result in extraction errors.

**Current status:** ZIP archives can now be opened and extracted normally through Finder.

### Window Dragging and Desktop Responsiveness

Window dragging has also improved after applying the additional Liberator patches. The desktop feels more responsive, and the previous delays when interacting with windows and desktop elements have been reduced.

---

## 2. Intel AX201 Wi-Fi Configuration

For wireless connectivity, I used the official OpenIntelWireless itlwm project.

**Required files:**
- itlwm version 2.3 Stable
- HeliPort application

### Installation overview

1. Download the itlwm kext from the OpenIntelWireless repository.
2. Download HeliPort and move the application into the Applications folder.
3. Add the itlwm kext to the OpenCore EFI configuration.
4. Configure the minimum kernel version to `27` for Golden Gate.
5. Keep the Tahoe wireless configuration separate if you're using AirportItlwm for that installation.
6. Save the updated `config.plist`.
7. Reboot and check whether HeliPort detects the Intel wireless card.

**Important:** Make sure the kext configuration matches your intended macOS installation. Avoid loading incompatible wireless configurations across separate macOS versions.

Project: [OpenIntelWireless – itlwm](https://github.com/OpenIntelWireless/itlwm)

---

## 3. Finder Crash Fix – AX2 Host Map Patch

For the Finder crash issue, I followed the optional AX2 host map instructions from the Neriiel UHD guide.

This process uses files from the Liberator Marmot V3 Kit.

### Required files

- Neriiel UHD guide
- Liberator Nullmoth V3 Kit

### General procedure

1. Download the Liberator Marmot V3 Kit.
2. Extract the archive.
3. Locate the `V3 Kit` folder.
4. Navigate to the `System` directory.
5. Locate the AX2 host map file under the corresponding AX2 directory.
6. Open the Neriiel guide and locate the optional AX2 host map patch script.
7. Edit the script to point to the extracted V3 Kit location.
8. Run the modified script through Terminal, following the guide's instructions.

The path to the extracted V3 Kit is important. Make sure it points to the correct location on your system.

Additional optional patches were also applied during this process:
- Disable Spotlight for this system.
- GPU rendering-related patch.

Refer to the original guide for the exact commands and instructions.

---

## 4. Additional Liberator Fixes

I also applied additional fixes from Geek Audio's Liberator repository.

These patches address several desktop and system behavior issues, including:
- Calendar-related behavior
- Dock context menu
- Window dragging
- Double-click behavior

### Installation overview

1. Open the Geek Audio Liberator repository.
2. Navigate to the Releases section.
3. Download the System Installer package.
4. Extract the downloaded archive.
5. Locate the `Package Root` directory.
6. Follow the installation command supplied with the package.

If macOS blocks the installer, check **System Settings → Privacy & Security** and allow the installer if macOS presents the appropriate security prompt.

In my setup, the system volume also required additional handling because it was read-only. I used Terminal to navigate to the extracted Package Root directory and execute the installation command.

Follow the original package instructions carefully, especially when dealing with system-volume permissions and installation requirements.

---

## 5. Quick Look Configuration Patch

The final fix applied was the Quick Look configuration patch.

This patch generates an updated OpenCore configuration file that can be used to enable the expected Quick Look behavior.

### Procedure

1. Download the Quick Look patch utility.
2. Open the utility.
3. Select your existing `config.plist`.
4. Allow the utility to generate the patched configuration.
5. Locate the generated file under your user directory, inside the Liberator Quick Look folder.
6. Copy the newly generated `config.plist`.
7. Mount your OpenCore EFI partition.
8. Back up your existing configuration.
9. Replace the existing OpenCore `config.plist` with the generated version.
10. Reboot the system.

After restarting, test Quick Look by selecting a supported file in Finder and pressing the Space bar.

**Important:** Always keep a backup of your original `config.plist` before replacing it.

---

## 6. Recommended Precautions

Before applying these patches, I recommend the following:

- Keep a working backup of your OpenCore EFI.
- Have a bootable USB installer or recovery drive available.
- Make sure you have a working macOS installation for recovery and configuration changes.
- Verify all file paths before running Terminal commands.
- Read the original patch instructions before applying optional modifications.
- Do not blindly execute scripts from repositories without understanding what they modify.
- Keep separate configurations for different macOS installations when necessary.

Some patches may depend on the specific Liberator build, macOS version, or hardware configuration.

These results are based on my HP ProDesk 400 G3 Mini setup and should not be considered guaranteed for every Intel system.

---

## 7. Project References

The following projects and guides were used during this update:

| Project | Purpose |
|---|---|
| [Nullmoth Liberator](https://github.com/nullmoth/liberator) | macOS Golden Gate installation and patching |
| [OpenIntelWireless itlwm](https://github.com/OpenIntelWireless/itlwm) | Intel Wi-Fi support |
| [HeliPort](https://github.com/OpenIntelWireless/HeliPort) | Wireless network management |
| [Neriiel UHD Guide](https://github.com/neriiel/uhdguide) | AX2 host map and additional graphics-related fixes |
| [Geek Audio Liberator Repository](https://github.com/GeekAudio/liberator/releases/tag/v0.12.0-system.5.2) | Additional system and desktop fixes |

*Refer to the original project repositories for their latest releases, installation instructions, and compatibility information.*

---

## Final Notes

With these changes, the HP ProDesk 400 G3 Mini installation of macOS Golden Gate is now considerably more usable.

The most noticeable improvements are Finder stability, Intel Wi-Fi connectivity, Dock context menus, menu bar responsiveness, file extraction, window dragging, and Quick Look previews.

This is still an ongoing experiment with Nullmoth's Liberator, and I'll continue testing other components and system features as development progresses.

**Hardware tested:** HP ProDesk 400 G3 Mini – Intel HD Graphics 630 – 16 GB RAM – 256 GB NVMe.

Thanks for following the project!
