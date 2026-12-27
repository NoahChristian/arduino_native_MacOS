# Native Apple Silicon Arduino toolchain without using/needing Rosetta

`arduino-native` makes installed Arduino cores compile and upload on an Apple
Silicon Mac **without Rosetta**. Many cores still ship Intel-only compilers and
upload tools (avr-gcc, avrdude, arm-none-eabi-gcc, openocd, esptool and
others; see [arduino-ide#2337](https://github.com/arduino/arduino-ide/issues/2337)
for Arduino's own progress). The script finds every tool a core uses that isn't
native arm64 and points the core at a native one instead.

**Who it's for:** anyone who can't or won't install Rosetta, or who wants to be
ready for Apple removing it. If Rosetta is installed and you're happy with it,
you don't need this. Make sure you have the *Apple Silicon* build of Arduino
IDE 2.x (there are separate Intel and Apple Silicon downloads), since the IDE
itself has been native for a while.

**Tested:** a sketch compiles for every board in [Verified builds](#verified-builds).
Only the Portenta C33 has been uploaded to real hardware. The other upload
tools have been run but not used against a board. Reports for other boards are
welcome.

### Prerequisites

- An Apple Silicon Mac, macOS 15 or later for `-ide` (earlier works for the rest)
- [Homebrew](https://brew.sh) in `/opt/homebrew`
- Xcode Command Line Tools (`xcode-select --install`), for `git`, `make`,
  `clang` and `/usr/bin/python3`
- The cores you want installed already, through the IDE's Boards Manager or
  `arduino-cli core install`

The script installs whatever Homebrew packages it needs (`avr-gcc@9`, `avrdude`,
`open-ocd`, `go`, `cmake`, `picotool`, and `avr-gcc@12` only for the megaavr
core) on first use.

### Quick start

```sh
git clone https://github.com/NoahChristian/arduino_native_MacOS.git ~/arduino-native
~/arduino-native/arduino-native -all     # every installed core
~/arduino-native/arduino-native -ide     # the IDE's one Intel helper
```

Rerun both after installing or updating a core or the IDE.

### Known limits

- **Nano Every and Uno WiFi Rev2 (megaavr core, ATmega4809) use a newer
  compiler, and have only been compile-tested.** Homebrew's `avr-gcc@9` carries
  avr-libc 2.1.0, which has no ATmega4809 support, so for that core the script
  installs `avr-gcc@12` (avr-libc 2.2.1, about 530 MB) and uses it there only.
  Blink compiles for both boards, and Homebrew's avrdude 8.3 accepts their
  `jtag2updi` programmer. Nothing has been uploaded to either board. Any board
  whose MCU neither compiler supports is named in a note, and a core where no
  board is covered keeps its compiler.
- **SEGGER J-Link is only downloaded with `--accept-jlink-license`.** Downloading
  it accepts SEGGER's terms of use for you, so it's off by default. Without the
  flag, platforms that list J-Link (the Zephyr core) get everything else, and
  the J-Link programmer option stays as installed.
- Boards that nothing here has tested may need a tool the script doesn't know.
  It then says `no native replacement known (left as is)`.

### Undo

- **Overrides:** delete the block between the `# >>> arduino-native` and
  `# <<< arduino-native <<<` lines in the platform's `platform.local.txt` (or
  the whole file if the script created it).
- **Tools rebuilt or reinstalled in place** (esptool, mklittlefs, mkspiffs,
  and arm64 builds Arduino publishes): remove and reinstall the core from the
  Boards Manager, or with `arduino-cli core uninstall` then `core install`.
- **Native substitutes:** delete `~/Library/Arduino15/native-tools/`.
- **IDE helper:** reinstall or update Arduino IDE, which restores `macos-trash`.

## The script: `arduino-native`

On this Mac the checkout lives at `~/source/repos/arduino-native` and is on
`PATH` through a line in `~/.zshrc`:

```sh
export PATH="$HOME/source/repos/arduino-native:$PATH"
```

**That line covers zsh only.** PowerShell does not read `~/.zshrc`, and unlike
zsh it does not search the current directory, so in a PowerShell session the
command is not found at all - from inside the checkout it reports that
`arduino-native` "was not found, but does exist in the current location". Add
the equivalent to the PowerShell profile (`$PROFILE`):

```powershell
$env:PATH = "$HOME/source/repos/arduino-native:" + $env:PATH
```

Until that is in place, run it as `./arduino-native` from the checkout. Note
also that after editing either startup file, an already-open shell still has
the old `PATH`: `source ~/.zshrc` or `. $PROFILE` first, or open a new one.

These notes are this repo's `README.md` (they used to live at
`~/ArduinoSketches/arduino-native-toolchain.md`). The repo is
`NoahChristian/arduino_native_MacOS` on GitHub, public. The local checkout
directory keeps its own name, which is what the `PATH` line above points at.
This setup was first done on 2026-11-25 on a Mac without Rosetta installed, so
any Intel-only tool failed with `bad CPU type in executable`: if a build
succeeds there, everything it ran was native arm64.

One platform at a time:

```sh
arduino-native -path ~/Library/Arduino15/packages/arduino/hardware/renesas_uno/1.6.0
set
arduino-native -path ~/Library/Arduino15/packages/arduino/hardware/renesas_uno/1.6.0
already set
```

- Prints `set` if it changed anything, `already set` otherwise. Notes go to
  stderr, so stdout is only the status.
- You can also pass `hardware/<arch>` if only one version is installed.
- **Rerun after a core install or update.** Updates go into a new version
  folder, which has no `platform.local.txt` yet. A core reinstall can also
  restore Intel copies of the in-place tools below.

For the IDE itself (rerun after every Arduino IDE update, which restores the
Intel `macos-trash` helper):

```sh
arduino-native -ide
```

To set up every installed platform:

```sh
arduino-native -all
```

It prints one status line per platform (`set`, `already set` or `failed`) on
stdout, and the notes for each platform under a `--- <platform>` line on
stderr. A failure in one platform doesn't stop the others, and makes the exit
status 1. Add `2>/dev/null` (`2>$null` in PowerShell) for the status lines
only. `-all` takes an optional Arduino15 folder if yours isn't
`~/Library/Arduino15`. Put `--accept-jlink-license` before `-all` or `-path` to
allow the J-Link download.

### How it decides

For every tool a platform refers to (`runtime.tools.<tool>.path` in
`platform.txt` and `boards.txt`), it checks whether the installed program is
native, Intel-only or missing. Anything not native is replaced by the first
option available:

1. **The same version from Arduino**, if they publish an arm64 build. It's
   installed where Arduino expects it, so no override is needed.
2. **A known native substitute:**
   - `arm-none-eabi-gcc` → Arm GNU Toolchain 15.3.rel2
   - `avr-gcc` → Homebrew `avr-gcc@9` + `avr-binutils`, merged into one `bin/`;
     `avr-gcc@12` instead for a core `@9` can't fully cover (megaavr)
   - `avrdude` → Homebrew `avrdude`
   - `openocd` → Homebrew `open-ocd`
   - `imgtool` → `imgtool` from pip, in a venv
   - `arduinoOTA` → built from source (`arduino/arduinoOTA`) with Homebrew Go
   - `rp2040tools` → `rp2040load` built from source (`arduino/rp2040tools`),
     Homebrew `picotool`, `pioasm` built from pico-sdk, and `elf2uf2` as a
     wrapper around `picotool uf2 convert`
   - `jlink` → SEGGER J-Link (universal pkg), unpacked without sudo, only
     with `--accept-jlink-license`

   Before using Homebrew's avr-gcc, the script checks each board's
   `build.mcu` (each CPU-menu variant, where a board has a menu) against the
   MCUs avr-libc's `avr/io.h` names. It uses `@9` if that covers every board,
   and otherwise tries `@12` (installing it only then), keeping whichever
   covers more. If no board in the platform is covered, the compiler is left
   alone; if some aren't, they're listed in a note.
3. **Any arm64 version Arduino publishes.** This covers `dfu-util`
   0.11.0-arduino6 and `bossac` (currently 1.9.1-arduino7; the script follows
   the newest arm64 build in the package index), which take the stock upload
   commands, including `-Q`.

### What it verifies before running anything

Every tool here ends up in a compile or upload command, so each input is checked
rather than trusted for having arrived over TLS:

- **Downloads are checksummed.** The package index publishes a `checksum` beside
  every `url`, and that value is now checked after the download. The Arm GNU
  Toolchain is checked against `ARM_GNU_SHA256`, pinned in the script from Arm's
  published `.sha256asc`; reading that file at run time instead would only prove
  the archive matches whatever the same host serves today. J-Link was already
  checked against Homebrew's cask value. An index entry with no readable SHA-256
  stops the run instead of downloading unverified.
- **Archives can't escape their unpack directory.** `tarfile`'s default was
  `fully_trusted` before Python 3.14, which lets a member path or symlink target
  land anywhere writable, so extraction goes through the `data` filter where it
  exists and an explicit member check where it doesn't. (`zipfile` sanitizes
  member paths itself.)
- **Build inputs are pinned.** `PINS` names the exact commit or tag for
  `arduino/arduinoOTA`, `arduino/rp2040tools` and `raspberrypi/pico-sdk`, fetched
  one commit deep. They were the default-branch tips on 2026-11-28, and pico-sdk's
  is also tag `2.3.1`. Previously these were unpinned `--depth 1` clones, so each
  run built whatever the default branch had moved to. The `mklittlefs` and
  `mkspiffs` builds were already pinned, but not by a constant here: their ref
  is read out of the Intel binary being replaced, so those two follow whatever
  Arduino installed rather than anything this repo chooses.

Bump a pin deliberately, and rerun the verified builds after you do.

**Fresh-install test, 2026-12-23.** avr 1.8.8, renesas_uno 1.6.0 and
mbed_giga 4.6.0 were installed with arduino-cli into an empty data folder, so
all nine of their tools were the stock Intel builds. Then the script ran from
a fresh clone of this repo, with `-all` pointed at that folder. It replaced every
tool in about a minute: the Arm toolchain download and Arduino's arm64 bossac
and dfu-util passed their checksums, and arduinoOTA, rp2040tools and pioasm
built from their pins. Blink then compiled for uno, mega, minima, unor4wifi
and giga with no Rosetta, and the expanded upload properties pointed at native
tools. The test found the board-property bug above, which is fixed.

**Exercised 2026-11-28**, because a check nobody has watched run is not a check.
`native-tools/rp2040tools` and `native-tools/arduinoOTA` were deleted and the
all-platforms sweep was run with stderr left alone, which forced all three
pinned source builds. To repeat it:

```sh
rm -rf ~/Library/Arduino15/native-tools/rp2040tools ~/Library/Arduino15/native-tools/arduinoOTA
```

```powershell
Remove-Item -Recurse -Force "$HOME/Library/Arduino15/native-tools/rp2040tools", "$HOME/Library/Arduino15/native-tools/arduinoOTA"
```

Then `arduino-native -all` (at the time, a shell loop over every platform,
which `-all` replaces), which prints:

```
arduino-native: building arduino/arduinoOTA c0c25dc4496f3267c809a8345867428e158b91a5
arduino-native: building arduino/rp2040tools 6be2a0846e456b8837c636a01dbbd2451953df5f
arduino-native: building pioasm from pico-sdk 2.3.1
```

Ten platforms swept, every one reporting `already set` once the rebuilt folders
were back. Fetching one commit deep by bare SHA-1 and by tag both work against
GitHub, so `pinned_clone` replaces the old `git clone --depth 1` with no loss.

**Use the sweep for this, not one platform.** A tool is only touched by a
platform that references it, and the first attempt deleted `rp2040tools` and
then ran `-path .../renesas_uno/1.6.0`, which names neither it nor `arduinoOTA`.
It printed `already set` and looked like a pass while reaching none of the code
under test. `arduinoOTA` comes in through the avr core's network upload and
`rp2040tools` through the RP2040 and Zephyr upload flows.

The checksum path was exercised separately, against the real Arm GNU Toolchain
archive: the pinned digest matched, a deliberately wrong digest was refused with
nothing unpacked, and both extraction branches - the `data` filter and the
member check for older Python - were tested in each direction, extracting a
clean archive and refusing a member that escapes the unpack directory. **No
download has run on this Mac since the checks went in**, because every
index-sourced tool was already native, so that path is proved by test rather
than by use here.

### Rebuilt in place

Three tools are rebuilt natively *inside the folder Arduino installed* instead
of being overridden, because upload plugins read their paths straight from the
board properties (see Gotchas). The script reads the version and build config
from the Intel binary it's replacing and builds the same thing:

| Tool | Source | Build used here |
|---|---|---|
| `esptool_py` | pip, in a venv | 4.5.1 for Arduino ESP32 2.0.18 |
| `mklittlefs` | `earlephilhower/mklittlefs` | `c41e51a` (the "3.0.0-gnu12-dc7f933" package) and tag `4.0.2` |
| `mkspiffs` | `igrr/mkspiffs` | tag `0.2.3`, config `-arduino-esp32`, `-DSPIFFS_OBJ_META_LEN=4` |

These are also picked up for platforms that only *declare* them (in
`installed.json`) without naming them in `platform.txt`, so other cores that
use them (ESP8266, RP2040 and so on) get native builds too.

The build-from-source substitutes need Homebrew `go`, `cmake` and `picotool`.
The script installs them if they're missing.

The overrides go in a marked block in the platform's `platform.local.txt`:

```
# >>> arduino-native (managed, do not edit) >>>
...
# <<< arduino-native <<<
```

Anything else you put in that file is left alone.

Substitutes live in `~/Library/Arduino15/native-tools/`, kept out of Arduino's
own `packages/*/tools/` folders so arduino-cli doesn't mistake them for
installed tool versions.

## Gotchas found along the way

- **Plugins see the raw tool paths.** In `arduino-cli board details`, recipes
  pick up `platform.local.txt` overrides, but the raw
  `runtime.tools.<tool>.path` keys still point at the installed folder. The
  LittleFS and SPIFFS plugins read exactly those keys, which is why their
  tools are rebuilt in place.
- **Old Makefiles vs. new clang.** `mklittlefs` and `mkspiffs` need
  `-Wno-error`, and `mkspiffs` 0.2.3 hard-codes an `i386`/`x86_64` macOS
  build, which the script overrides to arm64.
- **Venvs can't move.** pip writes absolute paths into script shebangs, so the
  in-place esptool wrapper runs `venv/bin/python3 -m esptool`.
- **The tool-path override alone isn't enough.** Whenever the Intel tool is
  still installed, arduino-cli (1.6.0, at least) applies the installed tool's
  path *after* `platform.local.txt`, for compiles as well as uploads and
  debugging. So the script also writes every `platform.txt` line that names a
  replaced tool (such as `tools.dfu-util.path`) with the native path filled in.
  This was first noticed with uploads only, because the Intel compiler folders
  on the original Mac had already been deleted. A fresh-install test on
  2026-12-23 showed R4 and GIGA compiles still running the Intel
  `arm-none-eabi-g++`.
- **Some cores reach the compiler through a board property.** renesas and mbed
  use `compiler.path={build.compiler_path}`, with each board's
  `build.compiler_path` in `boards.txt`. `platform.local.txt` can't override
  board properties, so when every board sets such a property to the same
  replaced tool, the script pins the `platform.txt` line that refers to it
  (here `compiler.path`) to the native path.
- **GCC 15 and old cores.** GCC 14 and later treat some old C patterns as
  errors, for example tinyusb's `return` with a value in a `void` function
  (`dcd_rusb2.c:289`). Wherever the compiler is replaced, the script adds
  `compiler.c.extra_flags=-fpermissive`.
- **Linker warnings** like `_write is not implemented and will always fail`
  come from the C library's placeholder system functions. They're harmless;
  `Serial` doesn't use them.
- **Homebrew's `arm-none-eabi-gcc`** has no C library (newlib), so it can't
  link Arduino sketches. That's why the Arm GNU Toolchain is used instead.
- **Upstream Homebrew `dfu-util`** lacks Arduino's `-Q` flag and lost the board
  when it switched to its bootloader. Arduino's arm64 `dfu-util`
  0.11.0-arduino6 works with the stock command. (The Homebrew one has been
  removed.)
- **Parallel test builds of one sketch** must use separate `--build-path`
  folders. Otherwise they share a build folder in `~/Library/Caches/arduino`
  and overwrite each other's files.
- **Nicla boards:** `LED_BUILTIN` needs `#include "Nicla_System.h"`.
- **`elf2uf2` replacement verified.** The `picotool` wrapper's output is
  byte-for-byte identical to the classic `elf2uf2` from pico-sdk 1.5.1, which
  is what Arduino's `rp2040tools` uses. Arduino's shipped Zephyr `.uf2` files
  differ only in filler bytes between sections (`ff` instead of `00`) because
  they're generated another way.
- **Zephyr sketch ELFs aren't full firmware.** They're loadable modules, so the
  Zephyr upload flow runs `rp2040load -n` and skips the ELF→UF2 conversion.
- **J-Link licensing.** Downloading J-Link accepts SEGGER's terms of use, so
  the script only does it with `--accept-jlink-license` (on this Mac, accepted
  2026-11-27; an existing native download is reused without the flag). It reads the version, URL and SHA-256 from
  Homebrew's `segger-jlink` cask, checks the checksum, and unpacks the pkg
  into `native-tools/jlink` instead of running SEGGER's sudo installer.

## Arduino IDE changes

- **Upload plugins** in `~/.arduinoIDE/plugins/`:
  - `arduino-littlefs-upload-1.6.4.vsix` (earlephilhower) adds *Upload LittleFS
    to Pico/ESP8266/ESP32* and *Build LittleFS image in sketch directory*.
  - `arduino-spiffs-upload-1.1.5.vsix` (espx-cz) adds *Upload SPIFFS to
    Pico/ESP8266/ESP32*.

  Both are plain JavaScript. Run them from the command palette
  (Cmd+Shift+P); they pack the sketch's `data/` folder.
- **`macos-trash` replaced.** The IDE's helper for deleting files
  (`Contents/Resources/app/lib/backend/macos-trash`) was Intel-only. It's now a
  two-line wrapper around macOS's native `/usr/bin/trash`. This breaks the app
  bundle's code seal for that one file. The IDE still launches fine (tested), and
  re-signing is deliberately avoided because it would strip Electron's
  entitlements. IDE updates restore the original; rerun `arduino-native -ide`.
  `/usr/bin/trash` ships with macOS 15 and later, and `-ide` stops with that
  message on anything older rather than writing a wrapper around a missing
  program.

## Verified builds

A test sketch compiled for all of these, with no Rosetta:

| Platform | Boards |
|---|---|
| avr 1.8.8 | uno, leonardo, mega |
| renesas_uno 1.6.0 | minima, unor4wifi, nanor4 |
| renesas_portenta 1.6.0 | portenta_c33 (also uploaded and run on hardware) |
| mbed_portenta / mbed_giga / mbed_opta 4.6.0 | envie_m7, giga, opta |
| mbed_nicla 4.6.0 | nicla_sense, nicla_vision, nicla_voice |
| zephyr_main 1.1.0 | giga, portentac33, nano33ble, nicla_sense, nano_connect |
| esp32 (Arduino 2.0.18, Espressif 3.3.12) | nano_nora, esp32, esp32s3 |
| megaavr 1.8.8 (with `avr-gcc@12`) | nona4809, uno2018 (fresh-install test only, not on this Mac's main install) |

Only the Portenta C33 has been uploaded to real hardware. It ran `nicla_env`
and read the Nicla Sense Env over the ESLOV connector.

## Native tools in `~/Library/Arduino15/native-tools/`

| Folder | What it is | Used by |
|---|---|---|
| `arm-gnu-15.3.rel2` | Arm GNU Toolchain (gcc, gdb) | renesas, mbed, zephyr |
| `avr-gcc` | symlinks to Homebrew `avr-gcc@9` + `avr-binutils` | avr |
| `avr-gcc@12` | the same, from `avr-gcc@12`, created only when needed | megaavr |
| `imgtool` | venv + wrapper (answers `imgtool exit`) | mbed giga/opta/portenta, zephyr |
| `arduinoOTA` | built from source | avr network upload |
| `rp2040tools` | `rp2040load`, `picotool`, `elf2uf2`, `pioasm` | RP2040 boards |
| `jlink` | SEGGER J-Link 9.98 (universal) | zephyr J-Link programmer |

As of 2026-11-28 there are no Intel-only binaries left anywhere in
`~/Library/Arduino15`, Arduino IDE.app or `~/.arduinoIDE`, and the script
reports nothing unresolved. The superseded Intel tool folders (old avr-gcc,
avrdude, dfu-util, bossac, openocd, imgtool, rp2040tools, arduinoOTA, ctags
5.8-arduino11, SiliconLabs openocd) were deleted.

The filesystem tools passed a pack/unpack round trip (a text file plus a
20 KB random file), and esptool 4.5.1 runs from its in-place venv.

Tested by running them, not on hardware: the ESP32 build used esptool 4.5.1;
`arduinoOTA -h` and `rp2040load -h` ran; `elf2uf2` converted a real RP2040
firmware ELF; J-Link Commander V9.98 started and ran a script. Nothing has
been uploaded through these tools yet (no AVR network board, RP2040 board or
J-Link probe attached).

## Useful commands

The IDE's bundled arduino-cli is native arm64:

```sh
CLI="/Applications/Arduino IDE.app/Contents/Resources/app/lib/backend/resources/arduino-cli"
"$CLI" board list
"$CLI" compile -b arduino:renesas_portenta:portenta_c33 -u -p /dev/cu.usbmodem101 ~/Documents/Arduino/nicla_env
```

In PowerShell. The path holds a space, so it needs the call operator `&` -
without it PowerShell reads the string as a value to echo and runs nothing:

```powershell
$CLI = "/Applications/Arduino IDE.app/Contents/Resources/app/lib/backend/resources/arduino-cli"
& $CLI board list
& $CLI compile -b arduino:renesas_portenta:portenta_c33 -u -p /dev/cu.usbmodem101 "$HOME/Documents/Arduino/nicla_env"
```

- **Upload fails** with "Lost device" or "No DFU capable USB device": close
  the Serial Monitor, double-tap reset on the board, then upload again.
- **Check a tool is native:** `file <binary>` should say `arm64`.

## Licensing

`arduino-native` and these notes are MIT, per `LICENSE`. That covers this
repository, which is one script and one document and contains no third-party
code at all.

**The tools it installs are a different matter, and their licenses are not
MIT.** The script downloads and builds them on the machine it runs on, so what
you end up with carries the terms of each project, not the terms of this one.
Checked against each project's own license file on 2026-11-28:

| Built or installed | License |
|---|---|
| `arduino/arduinoOTA` | GPL-3.0 |
| `arduino/rp2040tools` (`rp2040load`) | MPL-2.0 |
| `raspberrypi/pico-sdk` (`pioasm`) | BSD-3-Clause |
| `earlephilhower/mklittlefs` | MIT |
| `igrr/mkspiffs` | MIT |
| `espressif/esptool` | GPL-2.0 |
| `imgtool` (MCUboot) | Apache-2.0 |
| Arm GNU Toolchain, Homebrew `avr-gcc`, `avr-binutils`, `avrdude`, `open-ocd` | GPL family, per component; the GCC runtime library carries its own exception |
| SEGGER J-Link | **proprietary** - SEGGER's terms of use, which the download accepts on your behalf, only with `--accept-jlink-license` |

Two consequences worth stating plainly rather than leaving to be discovered:

- **A GPL tool in your build path does not make your sketch GPL.** Compiling
  with GCC has never done that, which is what the GCC runtime library
  exception exists for. Redistributing the toolchain binaries is the act that
  carries obligations, and this script does not redistribute anything - it
  fetches from each project's own servers.
- **J-Link is the one that is not open at all.** The script downloads it, and
  thereby accepts SEGGER's terms, only when run with `--accept-jlink-license`.
  Without the flag it leaves J-Link as installed and says so.
