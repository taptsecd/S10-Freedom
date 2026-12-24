# S10 (SM-G973U) Boot Chain Research Plan

## Objective
Determine whether the US Snapdragon Galaxy S10 boot chain contains a
practically exploitable weakness that allows loading unsigned code
before S-Boot signature verification, using only:
- Galaxy S10 SM-G973U (Snapdragon 855, US)
- Raspberry Pi Pico (RP2040, PIO timing)
- IceSugar Nano (iCE40LP1K, timing/trigger)
- TS101 (soldering / rework)
- Lab bench (scope, PSU, sacrificial board)

## Non-goals
- "Unlocking the bootloader" via official means (no OEM unlock switch exists)
- Bypassing Knox Warranty Bit without tripping it (impossible by design)
- Installing NixOS on the device as a deliverable
- Anything requiring Samsung's private signing key

## Success criteria (in order of realism)
1. **Documented negative result** — a written map of what we tested and why
   each path failed on fuse version 16. This is a valid outcome.
2. **Reproducible PoC** — a glitch/timing sequence that demonstrably skips
   or corrupts a specific verification check on a sacrificial unit.
3. **Pre-S-Boot code execution** — arbitrary code running before signature
   verification completes. Stretch goal.
4. **Load unsigned image** — the thing you actually want. Assume unreachable
   until 1–3 are done.

## Known hardware facts (do not re-litigate)
- Knox Rollback Fuse burned to version 16 on this unit. Cannot be reverted.
  Flashing older bootloader → `SW REV. CHECK FAIL (BOOTLOADER) DEVICE: 16, BINARY: 1`.
- `ro.boot.flash.locked = 1` is a read-only, hardware-enforced property.
- US Snapdragon S10 has no OEM unlock option (carrier policy, not a hidden switch).
- eFuse is inside the SoC, one-time programmable. "Removing" it = destroying SoC.
- Bootloader images are Samsung-signed; modified images fail verification.
- Zygote injection (CVE-2024-31317) can toggle `sys.oem_unlock_allowed` but it
  does not persist across reboot and does not change `ro.boot.flash.locked`.

## Research avenues

### A. S-Boot Odin-mode parser (highest prior art density)
- Target: S-Boot flash command parser (opcode 0x66 path, historically
  buffer-overflow-prone; BlackHat 2020 work, patched post-S10).
- Method: static diff of S-Boot across firmware versions, fuzz the Odin
  protocol framing, look for integer overflow / unchecked length fields.
- Tooling: Codex for binary diffing + harness generation; Pico for
  protocol-level fuzzing over USB.
- Risk: likely patched on current firmware. Confirm build fingerprint first.

### B. BROM / Sahara path (highest impact if applicable)
- Target: Qualcomm BootROM via EDL/Sahara.
- Prior art: CVE-2026-25262 (ELF parsing OOB write in PBL), CVE-2026-24089
  (fastboot command processing). Verify chipset/build applicability to
  SM-G973U — these were reported against S10 5G (SM-G977) and may not apply.
- Method: enumerate whether EDL is reachable (it usually isn't on locked
  Samsung units), then assess whether any BROM bug is reachable pre-S-Boot.
- Risk: BROM bugs are SoC-revision-specific and often require physical
  access to test points.

### C. RPMB authentication bypass via fault injection
- Target: eMMC/UFS RPMB HMAC auth sequence.
- Prior art: academic EMFI work bypassing RPMB auth in <10 attempts.
- Method: Pico/iCE40 as timing trigger, external glitch hardware (MOSFET
  rail drop or EMFI coil) at the RPMB auth window.
- What it buys you: ability to tamper with rollback counter / lock state
  in RPMB. Does NOT by itself bypass S-Boot signature verification.
- Risk: repeated glitching corrupts eMMC user data; can brick the unit.

### D. Fuse-check routine glitching
- Target: the code path that reads the Knox rollback fuse and compares
  against the bootloader version.
- Method: voltage glitch at the compare/branch instruction during early boot.
- What it buys you: potentially allows an older signed bootloader to run.
  Still doesn't allow an *unsigned* image.
- Risk: glitch window is narrow; needs scope + parameter sweep; a miss
  may trip the Warranty Bit.

### E. SoC test-point / JTAG enumeration
- Target: undocumented debug interfaces on the Snapdragon 855 package.
- Method: board-level probing (ISP pinout references for SM-G973U exist),
  check for enabled JTAG/SWD, check for UART consoles.
- What it buys you: visibility into boot stages, possibly a debug channel.
- Risk: usually disabled/fused off on production units.

### F. Side-channel / power analysis of signature verification
- Target: timing or power signature of the RSA/ECDSA verify step.
- Method: scope on SoC power rail during boot; correlate with known
  good/bad signatures.
- What it buys you: information leak, not a bypass. Low expected value.

## Prioritization
1. **A** — cheapest to start, Codex can do most of it offline.
2. **E** — quick reconnaissance, informs whether C/D are even physically feasible.
3. **C/D** — only after E confirms physical access to the right rails/lines.
4. **B** — check applicability before spending time; likely dead on this SKU.
5. **F** — park unless A–E stall.

## Bench prerequisites
- Sacrificial SM-G973U (assume the test unit will be bricked)
- Oscilloscope (≥100 MHz, for glitch characterization)
- Adjustable bench PSU with fast transient response (or MOSFET glitch rig)
- Pico + level shifters; iCE40 + level shifters
- ISP pinout / service manual for SM-G973U
- Known-good firmware images for diffing (SamMobile / Frija)

## Safety / ethics notes
- Only on hardware you own.
- Publish negative results; don't publish a working unlock chain without
  responsible disclosure to Samsung.
- Assume any glitch attempt may permanently trip the Warranty Bit.

## Open questions for Codex
- What is the exact build fingerprint / bootloader version on the target unit?
- Which S-Boot CVEs are confirmed patched vs. unpatched on that build?
- Is EDL/Sahara reachable at all on a locked SM-G973U?
- What is the physical location of the rollback-fuse check in S-Boot
  disassembly, and what instruction sequence implements it?
- Does the eMMC RPMB auth sequence have a glitchable window on this
  controller (Samsung KLUFG8R1EM-B0C1)?
