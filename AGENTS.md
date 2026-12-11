# AGENTS.md

Guidance for AI coding agents working in this repository.

## Project

**Router Emulator**: a QEMU machine emulating MediaTek router boards at the
hardware level, running unmodified firmware through the real boot chain
(BootROM → BL2 → BL31/TF-A → U-Boot → OpenWrt). QEMU patches plus
launchers/tools — no firmware fork.

- Machines: `mt7981/mt7986/mt7987/mt7988-router` (`qemu-system-aarch64`)
  and `mt7621-router` (MIPS, `qemu-system-mipsel`).
- Base: QEMU **v10.1.0** + `qemu-patches/*.patch`. Boards are data:
  `presets/*.ini`.
- Docs: [README.md](README.md) / [README.ru.md](README.ru.md),
  `README.build.*.md`, `windows/README.txt`. Read README.md (and
  [README.build.linux.md](README.build.linux.md) for QEMU work) before
  changing behavior.

## First steps

```bash
git status --short
cat VERSION                             # release trigger; bump only on request
ls src/qemu/build/qemu-system-*         # built? if not: ./build.sh
git -C src/qemu rev-list --count v10.1.0..mt7981   # must equal the patch count
ls qemu-patches/*.patch | wc -l
./emulator.sh -P list
```

QEMU edits live in the **gitignored** `src/qemu` (branch `mt7981`); the
deliverable is `qemu-patches/` — an unexported local commit does not exist
for CI, packages or users. Smoke test (no root, nothing leaves the PC;
needs the preset's flash folder from `tools/prepare-nand.sh`):

```bash
python3 tests/quick.py -P cudy-wr3000p-v1 --limit 600 \
  --qemu="-netdev user,id=wan,restrict=on" \
  'BL2: @60' 'U-Boot 20@120' 'Please press Enter@480'
```

## Ground rules

1. **Never patch or modify firmware.** It runs exactly as shipped; if it
   fails, adapt the QEMU device model. Vendor differences belong in
   presets, not firmware-specific machine hacks.
2. **Never commit, publish, print or upload real user data**: MACs,
   serials, PINs, passwords, Wi-Fi keys, eFuse/UID values, raw dumps.
   `dumps/`, `factory/`, `usb/`, `firmware/`, vendor bootloader folders
   and `nand-*`/`nor-*`/`emmc-*` folders are gitignored for this reason.
   Shipped flash folders replace every real MAC with `80:af:ca:11:22:33`
   (see `tools/prepare-nand.sh`); Wi-Fi calibration only with explicit
   user permission. Vendor kernels print real MAC/UID on the console —
   redact logs before sharing.
3. **No push, tag, release or cloud upload unless explicitly asked.**
   Local commits are fine.
4. **Never kill or wait on processes by pattern.** `pkill -f` /
   `pgrep -f` loops match the calling shell and never end. Keep the PID
   (`cmd & P=$!`, `wait $P`), wait on a done-file, or `killall` an exact
   name. Check for leftover loops before ending a long task.
5. **Keep EN and RU docs in sync** (`README*.md` ↔ `*.ru.md`,
   `languages/en.ini` ↔ `ru.ini`). Chat, code comments and commit
   messages are English.
6. **No compatibility shims for renamed keys.** Since 4.1, `dump-dir` +
   `flash-type`/`flash-id`/`flash-mb`/`flash-uid` + `flash2-*` replaced
   `nand-dir`/`flash=`/`nand=`/`nor=`/`nand-id`/`nor-id`/`nor-nand`; old
   names are rejected on purpose. Document migrations in the README.
7. **One table over special cases.** Chip type/size data lives in
   `hw/arm/filogic/flash_chips.h` (and the Windows editor list); flash
   type is never inferred from the chip ID (IDs collide or are
   user-modified). Add hardware there, not as one-off branches.
8. **Do not require files users do not have.** A dump is normally
   per-partition OpenWrt backups (`*.mtdN.*.bin`); synthesize what they
   lack (e.g. the MT7621 factory BBT). Raw-with-OOB inputs stay a
   documented extra, never a requirement.
9. **Keep tests fast** — abort/avoid anything over ~6 minutes; prefer
   targeted `tests/quick.py` console checks over full boot-and-wait runs.
10. **Do not delete user data.** Build output, temp copies and scratch
    are routine (no confirmation needed); never delete `dumps/`,
    `factory/`, vendor dumps or an uncommitted flash folder without a
    concrete reason. User dumps in `~/NAME` or gitignored root folders:
    copy them, never move.
11. **Every new board preset gets its LEDs**, generated from the OpenWrt
    DTS with `tools/dts-leds.py`. Not optional.
12. **Naming**: product "Router Emulator", launchers `emulator.sh` /
    `emulator.exe`. SoC names belong to machine names and `hw/` paths;
    router models only in `presets/`. No vendor names in the product
    name or generic docs.

## Layout

```
build.sh / build-windows.sh   Linux QEMU build / Windows package (Docker+mono)
emulator.sh                   Linux launcher (presets → QEMU args)
qemu-patches/                 numbered patch series — the source of truth
presets/                      one INI per router
tools/                        prepare-nand.sh, mknand.py, mkemmc.py, dts-leds.py,
                              kernel-dts.sh, ib-flash-size.py, host-bridge.sh,
                              pgo-train.py, pgo-windows.sh, gen_dramc_table.py,
                              package-*.sh, gen-lang-en.py,
                              uboot-rutc50/, uboot-mi-router-4a-gigabit-v2/
tests/                        quick.py, powercut.py, cpubench.sh
windows/                      C# launcher, preset editor, terminal, LEDs, USB;
                              README.txt (package user doc)
languages/                    en.ini, ru.ini
.github/workflows/build.yml   CI: build, flash images, boot tests, releases
VERSION                       emulator version (release trigger)
src/                          gitignored: qemu + reference trees (openwrt, linux,
                              u-boot, mtk-atf, mt76, coreboot)
work/, logs/, dist/           gitignored scratch, console logs, packages
```

CI/users never see `src/`; they clone QEMU and apply the patch series.
Other `src/` trees are modelling references and feed `tools/dts-leds.py`.
`tools/uboot-*` hold U-Boot sources + **committed built binaries** for
boards without OpenWrt U-Boot (Teltonika RUTC50; Xiaomi 4A Gigabit v2
16/32/64 MB NOR); their `build.sh` is local-only, CI never builds them.
Modified OpenWrt images (e.g. 32/64 MB 4A via `tools/ib-flash-size.py`)
are built in `stavultras/openwrt-patched-builds`, not here.

## Build

Prerequisites: [README.build.linux.md](README.build.linux.md).

```bash
./build.sh                  # clone/update QEMU, apply patches, build both binaries
JOBS=8 ./build.sh           # limit parallelism
CONFIGURE_ARGS="--disable-gtk --disable-sdl --disable-opengl --disable-vnc \
  --disable-spice --disable-curl --audio-drv-list=" ./build.sh   # small CI-like build
ninja -C src/qemu/build qemu-system-aarch64 qemu-system-mipsel  # incremental
```

Outputs: `src/qemu/build/qemu-system-aarch64` (Filogic) and
`qemu-system-mipsel` (MT7621). Sanity: `-M help | grep mt798…/mt7621`.

- **PGO**: `PGO_NAND=DIR ./build.sh` trains on the WR3000P flash folder
  `DIR` (`tools/pgo-train.py`, needs GCC). **Sticky**: later plain builds
  reuse `src/qemu/pgo-prof`; `rm -rf src/qemu/build` returns to plain.
  Not the same as `PGO=1` (that is `build-windows.sh`'s own step).
- **Windows**: `./build-windows.sh` → `dist/Router-Emulator-<ver>-win64.zip`
  + `-dumps.zip`; unpacked at `work/winpkg/Router-Emulator/` (what
  `quick.py --win` runs). Docker MinGW + clang + mono-mcs; PGO under Wine
  by default (`tools/pgo-windows.sh`; `PGO=0` skips,
  `FLASH_PRESETS="cudy-wr3000p-v1"` builds fewer flash folders). clang is
  deliberate: MinGW GCC's emulated TLS made the guest ~30 % slower.

## Run

`./emulator.sh -P <preset-file|path.ini|name=>`; `QEMU_BIN` selects another
binary. Key options (full list: `emulator.sh -h`, README):

- `-n DIR` flash folder (default: preset `dump-dir`); `-o k=v,…` overrides
  (`ram`, `lan-ip`, `lan-forwards`, `usb-host=VID:PID[;…]`, …).
- `-w bridge|user|offline|none` WAN. Agents prefer **`-w offline -l user`**
  (no root, nothing leaves the PC; `offline` = user-mode `restrict=on`,
  DHCP works). Default `bridge` creates taps via `tools/host-bridge.sh`,
  needs root once per host boot.
- `-l isolated|nic|user|none` LAN — default isolated; `nic` leaks DHCP/RA
  onto the real LAN. `-p PORTS` LAN ports (default 1; several ports on
  one host bridge create a loop).
- `-S SOCK -L DIR` headless console + logs; `-m SOCK` monitor (default
  `work/monitor.sock`); `-g` GPIO/LED log; `-d` unimplemented-register
  log; `-u DIR` FAT16 USB stick (`-u none` off); `-R` reset held 10 s
  (U-Boot TFTP recovery).
- `WAN_EXTRA`/`LAN_EXTRA` env append to the user-mode netdev, e.g. mock
  servers: `WAN_EXTRA=",guestfwd=tcp:10.0.2.100:80-cmd:nc 127.0.0.1 18555"`.

Headless (no root):

```bash
./emulator.sh -P cudy-wr3000p-v1 -w offline -l user -S work/console.sock &
socat -,raw,echo=0,escape=0x1d UNIX-CONNECT:work/console.sock   # Ctrl-] detaches
echo quit | socat - UNIX-CONNECT:work/monitor.sock               # stop QEMU
```

LuCI: `http://127.0.0.1:8080/` (preset `lan-ip`/`lan-forwards`). Serial
console exit: Ctrl-A X.

## Windows launcher

Sources `windows/*.cs` (Launcher, Presets, Terminal, Leds, UsbDevices,
Lang); UI texts in `languages/*.ini`; built by `build-windows.sh` with
mono-mcs (.NET Framework 4.8 refs), version from `VERSION`.

- **`Presets.cs` filters machine options per SoC** — an option missing
  from those lists is silently dropped on Windows even though Linux
  honours it; MT7621 options must be in `Mt7621Keys`.
- Editor quirks: show/hide tabs only after the control handle exists
  (Windows ignores `TabPages.Insert` before that, mono does not); hide
  fields the SoC/devices lack rather than disabling them; screenshots
  via mono + xvfb + `import -window root` (`DrawToBitmap` renders the
  wrong tab).
- Update `windows/README.txt` when launcher behavior changes.

## Flash folders

Per-partition dumps **without OOB**: every file whose name contains
`mtdN` becomes partition N, concatenated in N order. **Mutable** — the
guest writes back (settings, sysupgrade, U-Boot env); copy before
destructive tests, never test on a folder you cannot recreate. Names:
`nand-NAME` / `nor-NAME` / `emmc-NAME`; the preset's repo-relative
`dump-dir` must match.

```bash
tools/prepare-nand.sh cudy_wr3000p-v1 25.12.5             # official images (or: snapshot)
tools/prepare-nand.sh --stock DIR --flash-mb 256 cudy_wr3000u-v1 25.12.5  # keep vendor BL2/FIP
tools/prepare-nand.sh --local DIR cudy_m3000-v1 25.12.5   # own *-ubootmod-* build
# layout variants: --no-bdinfo, --nor, --soc mt7621, --emmc
```

`PROFILE` = OpenWrt device profile; output `NAME` = profile minus vendor
prefix and `-v1` suffix. Chip flags `--flash-type/--flash-id/--flash-mb/
--flash2-id/--flash2-mb` read sizes from `flash_chips.h` (or the patch
when `src/qemu` is absent). `factory/` supplies `*Factory*.bin` (Wi-Fi
calibration) and `*bdinfo*.bin` (MAC); without them defaults/random data
are used. Direct image tools: `tools/mknand.py`, `tools/mkemmc.py`;
`tools/ib-flash-size.py` builds OpenWrt for a larger SPI-NOR.

**Vendor chip identity** (stock MediaTek SDK firmware checks it, so the
preset must match the real board):

- Cudy stock compares `/proc/sys/dev/flash_uuid` ("C801-" + NAND UID)
  with bdinfo `fuuid`; the user's `flash-uid` is private, never committed.
  MT7621 NOR stock uses the NOR unique ID (16 hex digits after "-"); the
  machine reverses the bytes (the stock kernel prints them last-first).
- Cudy bdinfo is DES-encrypted with a known key (public
  `blocktrron/cudy-bdinfo-decrypt`); re-encrypt after editing.
- Sanitizing a dump = overwrite **every** real-MAC copy: factory
  `0xe000`/`0xe006`, Wi-Fi EEPROM `0x4`/`0x8004`, and any occurrence in
  Bdata/Config (search the bytes, replace, do not print them).

## Tests

`tests/quick.py` boots QEMU, puts the console on a socket, matches
patterns in order; exit 0 = all matched. Default hard limit 300 s
(`--limit`); logs `work/quick.log` + `work/quick.log.err` — read both on
failure. Steps: `PATTERN` (regex, 120 s), `PATTERN@SEC` (own timeout),
`>TEXT` (send TEXT + CR), `!SEC` (sleep). Flags: `-n` flash folder,
`-o k=v,…`, `-M` full machine option string, `--win` (Windows build under
Wine; `QEXE` overrides the exe, default
`work/winpkg/Router-Emulator/qemu/<binary>.exe`), `--log`. `QEMU_BIN`
selects another Linux binary; default search: `src/qemu/build/…`, then
`qemu/…` (release layout). See First steps for a typical invocation.
Also: `tests/powercut.py`, `tests/cpubench.sh`.

CI (`.github/workflows/build.yml`) builds `linux`, `linux-aarch64`,
`win64`; the `flash` job builds folders for `TEST_PRESETS`; `test-linux`
and `windows-test` boot every test preset from the Linux package and on
real Windows (first boot stage, `U-Boot 20`, console, WAN link).
**`TEST_PRESETS` = one preset per distinct hardware combination** that
official OpenWrt images exist for — add to it and both matrices only for
a new combination (SoC, DDR, switch/PHY, flash type/layout, USB…).
Matrix entries: `wan:` (the board's kernel WAN link line), optional
`first:` (default `BL2: `; MT7621 uses `U-Boot SPL`) and `qemu:` (MT7621:
`qemu-system-mipsel`).

## Debugging

- **Logs first**: `logs/console_*.log` (every `emulator.sh` start),
  `work/quick.log(.err)`. `-d` logs unimp/guest_errors to `work/qemu.log`
  — fastest way to see what new firmware polls; `-g` prints GPIO/LED.
- **Monitor/buttons**: `socat - UNIX-CONNECT:work/monitor.sock`;
  `qom-set /machine/pinctrl reset-button true` / `false` (also
  `wps-button`); `quit` stops QEMU.
- **Mock servers**: `WAN_EXTRA`/`LAN_EXTRA` guestfwd answers cloud/update
  requests host-side without touching the real network.
- **gdb on MT7621** (`qemu-system-mipsel -s -S`): `set endian little`,
  `set osabi none`, `set tdesc filename work/dbg/mips32.xml`. Set
  breakpoints **before the secondary cores run** — inserting one later
  segfaults QEMU. Otherwise use `fprintf` traces in access/store hooks.
- **MT7621 facts that cost weeks — do not regress**: GIC timer at the CPU
  clock (880 MHz, `MT7621_CPU_HZ`), not QEMU's 100 MHz; Breed needs the
  write-back D-cache model (`dcache=on`); reset must leave secondary
  cores powered off (`start_powered_off`) or a warm reboot runs the
  bootloader on two cores and corrupts the SPL in locked L2; the stock
  NAND driver needs instant-op `INTR_STA`, a cumulative ECC sector
  counter and FDM auto-load (all in `mt7621_nand.c`).
- **Performance**: TCG translation-block lookup dominates, device models
  are negligible; MTTCG already runs one host thread per guest CPU (one
  guest thread cannot spread over cores). `-O3`/LTO gave nothing — do not
  retry without measurements. Packages are PGO-optimised.

## Changing QEMU device models

Models: `src/qemu/hw/arm/filogic/` (file map in the table below),
`hw/mips/mt7621*.c` (reuse Filogic spinor/eth/pinctrl/LED models),
`target/mips/`, `hw/intc/mips_gic.c`, `net/pcap.c`, `chardev/`.
`mtk_dramc_tbl.h` is generated by `tools/gen_dramc_table.py` from
coreboot's MT8195 headers (`src/coreboot`) — never hand-edit.

```bash
ninja -C src/qemu/build qemu-system-aarch64 qemu-system-mipsel  # edit, build, test
cd src/qemu && git add -A && git commit -m "hw/arm/filogic: ..."
git format-patch --no-numbered --start-number N -o ../../qemu-patches -1
# N = one more than the last patch number; or regenerate the whole series:
git format-patch --no-numbered -o ../../qemu-patches v10.1.0..mt7981
```

- Continue the numbering; never renumber one patch without regenerating
  the whole series.
- **Branch commit count must equal the patch count** (`build.sh` applies
  by count); unexported commits break clean clones, and a rewritten
  patch needs a fresh branch/reset to take effect. Verify before
  committing.
- New machine options → README option table **and** `windows/Presets.cs`
  lists (MT7621 also `Mt7621Keys`, or Windows silently drops them).

## Adding or changing a board preset

1. Copy the closest preset; set `name=`, `description=`, `soc=` (omit
   for MT7981), `ram=`, `dump-dir=` and machine options (Ethernet/switch/
   PHY, flash, DDR, USB, buttons, LEDs). Build-only keys (consumed by
   `prepare-nand.sh`/CI, not QEMU): `openwrt=`, `openwrt-version=`,
   `openwrt-no-bdinfo=`, `openwrt-parts=`, `openwrt-emmc=`,
   `openwrt-emmc-layout=`, `openwrt-uboot=`, `openwrt-ubi-fip=`,
   `openwrt-ubi-factory=`, `openwrt-nor-nand=`. Launcher-only: `lan-ip=`,
   `lan-forwards=`.
2. LEDs from the DTS (never hand-write when the DTS exists):
   `python3 tools/dts-leds.py --openwrt src/openwrt PRESET` (print) /
   `--write --all` (update). Kernel-tree DTS (e.g. BPi-R4): run
   `tools/kernel-dts.sh` first — it writes `work/kdts` for `dts-leds.py`.
3. Build the flash folder with `prepare-nand.sh` using the preset's
   `--flash-type/--flash-id`, then boot-test with `tests/quick.py`.
4. Update the board table in README.md **and** README.ru.md.
5. `TEST_PRESETS` + both matrices only for a new hardware combination.
   No CI jobs building custom U-Boot or modified OpenWrt — those live in
   `stavultras/openwrt-patched-builds`.
6. A `presets/`-only change is a presets-only release (see Releases).

Notes: the Windows editor drops `;` comments on save — keep them anyway
for git. Renaming/adding keys → update the README migration table,
`windows/Presets.cs` and generators (`dts-leds.py`, `prepare-nand.sh`).

## Documentation

English is the source of truth; Russian mirrors it. After launcher UI
string changes: `tools/gen-lang-en.py` regenerates `en.ini`;
`gen-lang-en.py --check` lists keys missing from other languages. Keep
the machine-option, preset and flash-migration tables in sync with the
code. Markdown-only pushes skip CI (`paths-ignore: ['**.md']`).

## Releases

`VERSION` encodes the kind: **`X.Y`** = binary release (anything outside
`presets/` changed); **`X.Y.Z`** = presets-only (CI builds no packages,
runs no boot tests, publishes only `Router-Emulator-<ver>-presets.zip`
to unpack over the `X.Y` packages). To release: bump `VERSION`, commit,
push `main` — **only on explicit request**; CI creates tag `v<VERSION>`
and the GitHub Release (binary releases build with PGO + boot tests
first). Binary assets: `linux-x86_64.tar.gz`, `linux-aarch64.tar.gz`,
`win64.zip`, `presets.zip` — no flash folders or presets inside the
packages. Locally `build-windows.sh` also makes `-dumps.zip` (flash
folders only).

- **Notes**: every release gets `work/notes-<version>.md` ("## What's new
  in <v>", English), inserted into the release body before
  `**Full Changelog**` right after CI creates it; say whether the
  flash-folder archives changed.
- **Test build first**: for risky changes offer a local Windows test
  build (`build-windows.sh`) for the maintainer to check personally;
  do not publish unasked.
- **Dumps archive**: rebuild `-dumps.zip` only when flash folders were
  added/changed; otherwise keep its old version number.

**Cloud mirrors** (maintainer's machine, only on explicit request):
`gh release download v<VER> -D work/rel<VER>`, then
`~/bin/gdrive-release.sh FILE…` / `~/bin/yadisk-release.sh FILE…`
(Google Drive / Yandex Disk, folder "Router Emulator"). Uploads are
slow — background jobs. Both scripts **delete files** not uploaded and
not in `GDRIVE_KEEP`/`YADISK_KEEP` (never folders); `GDRIVE_DIR`/
`YADISK_DIR` select the folder. Flash folders live in `dumps/` as one
archive per folder (`Router-Emulator-<folder>.zip`): re-upload only
new/changed ones, pass the rest in `*_KEEP`. Every release uploads the
packages + presets archive; only the newest `-presets.zip` may exist in
the clouds; a presets-only release keeps the current packages and all
flash zips in `*_KEEP`. Credentials live outside the repo (`~/.config/…`),
never commit them; broken rclone auth is the maintainer's to fix.

## Before you commit

- QEMU change: committed in `src/qemu` **and** exported to
  `qemu-patches/`; counts equal; rebuilt and boot-tested with
  `tests/quick.py` on the affected machine(s).
- Preset change: LEDs generated, flash folder builds, boot test passes,
  README board tables in both languages.
- Launcher/UI change: `en.ini` + `ru.ini` updated (`gen-lang-en.py
  --check` clean), Windows option lists updated.
- Diff: no real MAC/serial/UID/password, no flash folders, dumps or
  factory data. `VERSION` untouched unless a release was requested.
- Commit message: short area prefix, imperative, English
  (`hw/arm/filogic: …`, `hw/mips/mt7621: …`, `CI: …`, `Presets: …`).
- Docs-only change: no build/test needed; CI will not run.

## Pitfalls and style

- **Do not reboot OpenWrt too early in tests**: the overlay is marked
  ready only at the end of boot; an earlier reboot makes fstools wipe it
  (same on hardware).
- **No bare `git clean`/`rm -rf` over the root**: gitignored folders hold
  multi-GB flash folders and user dumps.
- Long builds/tests: background jobs, wait on PID or done-file (rule 4).
- Shell: `#!/bin/bash` + `set -e`, `cd` to repo root via `readlink -f`,
  quote paths, comments explain *why*. Python: stdlib only, `argparse`,
  module docstring with usage examples. C: QEMU style (checkpatch),
  minimal focused diffs.

## Where to look first

| Task | Start at |
|---|---|
| Board boots / DDR / boot chain | `src/qemu/hw/arm/filogic/filogic_router.c`, `mtk_sysctl.c`, `mtk_dramc_tbl.h` |
| Ethernet, switch, PHYs | `src/qemu/hw/arm/filogic/mtk_eth.c` |
| NAND / NOR / eMMC | `spinand.c`, `spinor.c`, `mtk_msdc.c`, `flash_chips.h`, `tools/mknand.py`, `tools/mkemmc.py` |
| Wi-Fi / WED / WO | `mtk_wmac.c`, `mt7992_wifi.c`, `mtk_wo.c` |
| LEDs / buttons / reset | `mtk_pinctrl.c`, `filogic_leds.c`, `ws2812b.c`, `hc595.c`, `mtk_toprgu.c`, `tools/dts-leds.py` |
| MT7621 (MIPS) | `src/qemu/hw/mips/mt7621*.c`, `hw/intc/mips_gic.c`, Debugging section |
| Board definition | `presets/*.ini`, README option table |
| Flash image creation | `tools/prepare-nand.sh`, `tools/mknand.py`, `tools/mkemmc.py` |
| Launcher (Linux) | `emulator.sh` |
| Launcher (Windows) | `windows/*.cs`, `windows/README.txt`, `build-windows.sh` |
| CI / releases | `.github/workflows/build.yml`, `VERSION`, `tools/package-*.sh` |
| Boot-chain regression tests | `tests/quick.py`, `tests/powercut.py` |
| Boot failure diagnosis | `logs/console_*.log`, `work/quick.log(.err)`, `-d` → `work/qemu.log` |
