# Native Apple Silicon Arduino toolchain (no Rosetta)

Set up 2026-11-25. Rosetta is **not installed** on this Mac, so any Intel-only
tool fails with `bad CPU type in executable`. If a build succeeds, everything
it ran was native arm64.

## The script: `arduino-native`

Location: `~/arduino-native/arduino-native`, in this repo, which is on
`PATH` through a line in `~/.zshrc`:

```sh
export PATH="$HOME/arduino-native:$PATH"
```

These notes are this repo's `README.md` (they used to live at
`~/ArduinoSketches/arduino-native-toolchain.md`). The repo is
`NoahChristian/arduino_native_MacOS` on GitHub, private. The local checkout
directory keeps its own name, which is what the `PATH` line above points at.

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
cd ~/Library/Arduino15/packages
for p in */hardware/*/*/; do printf "%-45s %s\n" "$p" "$(arduino-native -path $p 2>/dev/null)"; done
```

### How it decides

For every tool a platform refers to (`runtime.tools.<tool>.path` in
`platform.txt` and `boards.txt`), it checks whether the installed program is
native, Intel-only or missing. Anything not native is replaced by the first
option available:

1. **The same version from Arduino**, if they publish an arm64 build. It's
   installed where Arduino expects it, so no override is needed.
2. **A known native substitute:**
   - `arm-none-eabi-gcc` → Arm GNU Toolchain 15.3.rel2
   - `avr-gcc` → Homebrew `avr-gcc@9` + `avr-binutils`, merged into one `bin/`
   - `avrdude` → Homebrew `avrdude`
   - `openocd` → Homebrew `open-ocd`
   - `imgtool` → `imgtool` from pip, in a venv
   - `arduinoOTA` → built from source (`arduino/arduinoOTA`) with Homebrew Go
   - `rp2040tools` → `rp2040load` built from source (`arduino/rp2040tools`),
     Homebrew `picotool`, `pioasm` built from pico-sdk, and `elf2uf2` as a
     wrapper around `picotool uf2 convert`
   - `jlink` → SEGGER J-Link (universal pkg), unpacked without sudo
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
  `mkspiffs` builds were already pinned by ref.

Bump a pin deliberately, and rerun the verified builds after you do.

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
- **Uploads need more than the tool-path override.** For compiles, arduino-cli
  honors `runtime.tools.<tool>.path` from `platform.local.txt`. For uploads
  and debugging it applies the installed tools' paths *after*
  `platform.local.txt`, so the Intel `dfu-util` still ran. The script therefore
  also writes every `platform.txt` line that names a replaced tool (such as
  `tools.dfu-util.path`), with the native path filled in.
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
- **J-Link licensing.** Downloading J-Link accepts SEGGER's terms of use
  (accepted 2026-11-27). The script reads the version, URL and SHA-256 from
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

Only the Portenta C33 has been uploaded to real hardware. It ran `nicla_env`
and read the Nicla Sense Env over the ESLOV connector.

## Native tools in `~/Library/Arduino15/native-tools/`

| Folder | What it is | Used by |
|---|---|---|
| `arm-gnu-15.3.rel2` | Arm GNU Toolchain (gcc, gdb) | renesas, mbed, zephyr |
| `avr-gcc` | symlinks to Homebrew `avr-gcc@9` + `avr-binutils` | avr |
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

- **Upload fails** with "Lost device" or "No DFU capable USB device": close
  the Serial Monitor, double-tap reset on the board, then upload again.
- **Check a tool is native:** `file <binary>` should say `arm64`.
