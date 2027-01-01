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

## Credits

- [neriiel/uhdguide](https://github.com/neriiel/uhdguide): the Kaby Lake fix, originally tested on UHD 620
- NullMoth: Liberator and the Golden Gate kit
- The OpenCore and Acidanthera developers
