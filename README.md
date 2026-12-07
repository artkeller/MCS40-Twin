<!-- MCS40-Twin | Version: P1V0R0 | Magic: MCS40TWIN-P1V0R0-20261207 | ID: P=MCS40TWIN O=SECON-TC -->
# MCS40-Twin

[![Status: in progress](https://img.shields.io/badge/status-in%20progress-orange)](#status)
[![Based on MCS4-Twin](https://img.shields.io/badge/based%20on-MCS4--Twin-blue)](https://github.com/artkeller/MCS4-Twin)
[![Licence: MIT](https://img.shields.io/badge/licence-MIT-green)](LICENSE)

Digital twin of the Intel 4040 and the MCS-40 chip set (1974), built on [MCS4-Twin](https://github.com/artkeller/MCS4-Twin): interrupt, halt, two register banks, 8 KB ROM space. Python and C++ for ESP32.

## Status

**In progress – nothing to run here yet.** This repository is being set up. Until the first release, everything lives in the parent project:

➡️ **[MCS4-Twin](https://github.com/artkeller/MCS4-Twin)** – the Intel 4004 and the MCS-4 chip set: a cycle-counted emulator in Python and C++ for ESP32, three calculator firmwares in commented original assembly, a mini lab with data-bus slow motion, a design study and the history, in English, German and Japanese. Project page: https://artkeller.github.io/MCS4-Twin/

## Why a project of its own

The 4040 is the 4004's successor, not a variant. MCS4-Twin already contains the machine level: its CPU core knows the 14 additional 4040 instructions, the second register bank, interrupt, halt and the seven-level stack, tested against the MCS-40 User's Manual. What the 4040 needs beyond that – its own chip set, its own firmware and its own story – gets a home of its own here, built on the same core.

## Planned

- The 4040 core from MCS4-Twin, extended where the MCS-40 system needs it: interrupt handling with a real interrupt source, halt and wake-up, ROM bank switching for the 8 KB program space.
- The MCS-40 chips in the twin, to be checked one by one against the MCS-40 User's Manual (November 1974).
- A firmware that needs what the 4004 could not offer, in fully commented 4040 assembly.
- The same mini lab: block diagram, data bus phase by phase, execution log, slow motion down to 0.01 %.
- A design study: what the 4040 changed, what it cost, and why ROM decided it.
- The same standards as MCS4-Twin: English by default with German and Japanese as alternatives, SBOM (CycloneDX 1.6, BSI TR-03183-2) with every build, Linux and Windows.
- Later: the 4004 and 4040 emulators running together on one ESP32.

## Sources

- [MCS-40 User's Manual, November 1974](https://bitsavers.mirrorservice.org/components/intel/MCS40/MCS-40_Users_Manual_Nov74.pdf)
- [MCS-4 and MCS-40 documents at Bitsavers](https://bitsavers.org/components/intel/)

## Licence and trademarks

MIT licence. Contact: contact@secon-tc.eu.

This is an independent project with no affiliation to the manufacturers named. Intel, MCS-4 and MCS-40 are trademarks of Intel Corporation; Espressif and ESP32 are trademarks of Espressif Systems (Shanghai) Co., Ltd. No third-party logos are used; the status badges are rendered by shields.io.

(C) 2026 Thomas Walloschke, secon trust consult
