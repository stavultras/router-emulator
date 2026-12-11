# AGENTS.md

Guidance for AI coding agents working in this repository. Task-specific
operational detail lives in [REFERENCE.md](REFERENCE.md) — read the
relevant section before starting (see Task triggers below).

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

## Task triggers

Read the named [REFERENCE.md](REFERENCE.md) section **before** the task:

| Task | REFERENCE.md section |
|---|---|
| QEMU/device-model changes, patch export | Changing QEMU device models |
| MT7621 work, gdb, boot failures, performance | Debugging — hard-won MT7621 facts, do not regress |
| New/changed board preset | Adding or changing a board preset |
| Flash folders, dumps, sanitizing user data | Flash folders — MAC offsets, vendor chip identity |
| Building Linux/Windows, PGO | Build |
| Running the emulator, launcher options | Run |
| Windows launcher/editor changes | Windows launcher |
| Tests, CI matrices | Tests |
| Releases, cloud mirrors | Releases |
| Docs/translations | Documentation |
| Which file implements what | Where to look first |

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

- **Flash folders are mutable**: the guest writes back (settings,
  sysupgrade, U-Boot env). Copy before destructive tests; never test on
  a folder you cannot recreate.
- **Default LAN stays isolated.** Agents run `-w offline -l user` (no
  root, nothing leaves the PC). `nic` or a bridged LAN leaks DHCP/RA
  onto the real network (this leaked once); several LAN ports on one
  host bridge create a loop.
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
