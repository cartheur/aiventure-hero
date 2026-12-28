# HERO-1 memory expansion: RAM compatibility

Assessment of the Alliance Memory **AS6C6264-55PCN** for the Heathkit
**ET-18-6** memory expansion board. This is a document-based assessment; the
robot, its board, and the individual chips have not been tested.

## Finding

The AS6C6264-55PCN is a strong candidate for the board's 6264 sockets. Its
8K x 8 organization, 28-pin 600-mil DIP package, nominal 5 V operation and
socket pinout match the expansion board's documented 6264 configuration.
The first installation and tests should use U104. U103 through U106 are
explicitly supported in the installation text. The schematic, memory map and
specifications also support U107, despite its omission from that text.

The local parts-is-parts working inventory lists **six** AS6C6264-55PCN
devices. This is a recorded quantity, not a physical stock check. No 6116
was found in its immediate or ancillary inventory.

## Planned RAM population

The owner reports that **no SRAM is currently installed** on this board. The
planned RAM is Alliance Memory **AS6C6264-55PCN**, 8 KB per chip, from the
six devices recorded in stock. Chip condition and physical stock remain to be
verified.

Plan one 6264 each in **U104, U105, U106 and U107**, for **32 KB of expansion
RAM**, while reserving U103 for the owner's ET-18-4 Utility ROM. U102 remains
empty until a compatible 6116 is available and its use is confirmed. The owner
will search for a 6116 for U102; a suitable chip would add 2 KB of physical
RAM. The Hitachi **HM6116LP-2** is a candidate; its availability and the
physical part have not been verified. This is the intended final population,
not an instruction to install all chips at
once: begin with U104 and qualify each socket as described below, particularly
U107. The planned 32 KB excludes the robot's existing RAM.

If the Utility ROM is not installed, U103 can instead hold a fifth 6264,
raising planned expansion RAM to 40 KB. Do not populate U103 with both devices.
The remaining stocked 6264s are spares; their count depends on the final U103
choice and physical verification.

## RAM datasheet comparison

| Specification | Hitachi HM6116LP-2 | Alliance AS6C6264-55PCN |
| --- | --- | --- |
| Capacity | 2 KB (2,048 x 8) | 8 KB (8,192 x 8) |
| Package | 24-pin, 600-mil DIP | 28-pin, 600-mil DIP |
| Operating supply | 4.5–5.5 V | 2.7–5.5 V |
| Maximum address access time | 120 ns | 55 ns |
| Minimum data-retention voltage | 2.0 V | 1.5 V |
| Planned socket | U102 | U104–U107 |

The retention voltages apply only under the datasheets' specified deselection
and input-level conditions; they do not prove sleep retention in the robot.
Check actual standby voltage and control signals and test sleep and wake.
The access times alone do not prove timing margins on the installed board.
Sources: [Hitachi HM6116 datasheet](../docs/datasheets/HM6116P-2.PDF) and
[Alliance AS6C6264 datasheet](../docs/datasheets/Alliance_Memory_64K_AS6C6264v2.0July2017.pdf).

## Socket map and jumper settings

The ranges below are from Figure 4 of the Heathkit manual; the chip capacity
is 8 KB. Jumper columns follow Figures 2 and 3. Column 2 selects the supply:
**B** is main Vcc; **A** is the standby supply Vsb. Set jumpers with power
off. Confirm board markings, orientation and existing devices before fitting.

All six **memory-device sockets U102–U107 are 28-pin DIP sockets**. A 24-pin
device such as the 6116 occupies socket holes **3 through 26**, as specified
on printed page 12 of the manual; use the illustration to confirm orientation.
This refers to the memory sockets, not the board's CPU or other IC sockets.

| Socket | Address range | 6264 assessment | Column 1 | Column 2 | Column 3 | Column 4 |
| --- | --- | --- | --- | --- | --- | --- |
| U102 | $1000–$1FFF | Not fully supported by the standard decoder; use 6116 instead | J102 B for 6116 | J101 A or B | J104 B | J103 B |
| U103 | $2000–$3FFF | Supported; required location for ET-18-4 Utility ROM if installed | J106 C | J105 A or B | J108 B | J107 B |
| U104 | $4000–$5FFF | Supported; suitable first test socket | J110 C | J109 A or B | J112 B | J111 B |
| U105 | $6000–$7FFF | Supported | J114 C | J113 A or B | J116 B | J115 B |
| U106 | $8000–$9FFF | Supported | J118 C | J117 A or B | J120 B | J119 B |
| U107 | $A000–$BFFF | Supported by schematic, map and specifications; see discrepancy below | J122 C | J121 A or B | J124 B | J123 B |

The U102 row is a **6116** configuration, not a 6264 configuration. Its
4 KB decoded window is larger than a 6116's 2 KB capacity; do not assume all
addresses in that window are independent RAM. The exact mapping should be
tested on the installed board.

The ET-18-4 Utility ROM must occupy U103 when installed, so a RAM chip cannot
occupy that socket at the same time. Other existing ROMs and the robot's
actual configuration must also be inventoried before allocating sockets.

### Owner's Utility ROM

The owner has a Utility ROM supplied by a hobbyist. The reported markings are
**`M2532E/08876`**, with **`SINGAPORE`** on the next line. The owner prefers
not to use the Batronix Prog-Express auto-identify feature when reading it.
The programmer is a **BX32P Barlino II**; Prog-Express offers read-only
MCM2532 and TMS2532 profiles. Batronix's June 2024 Barlino II device list
includes the 24-pin MCM2532 without an adapter. MCM2532 read-only is the
candidate for a first read, though the chip's exact identity and the
profile's applied voltages have not been independently confirmed.

The marking suggests a **2532-family EPROM**, consistent with the ET-18-6
manual's Utility ROM jumper settings, which match its 2532 settings. This is
provisional: the exact manufacturer and device profile have not been
confirmed. A Heathkit parts cross-reference lists original part 444-221-1 as a
2732, while the ET-18-6 manual specifies different settings for a 2732 and
the Utility ROM. The hobbyist-supplied chip may also be a replacement, so that
cross-reference does not identify this particular device.

Record any additional markings or manufacturer logo, and check the socket
orientation against the programmer's diagram. Do not select a 2732 profile
based on the cross-reference alone. Preserve any label covering an EPROM
window.

Two independently captured 4,096-byte reads were compared and matched
byte-for-byte. The owner subsequently removed the duplicate binary and its
log. The retained image is [utility-rom.bin](utility-rom.bin), with its
[Prog-Express log](utility-rom.txt). The logs recorded the BX32P Barlino II
using the Motorola MCM2532 read-only profile and a successful nominal-voltage
verification for each read. The retained image's SHA-256 is:

`7cc522e6784c940d053b4690e1dc5d64fc3d98d853dd412eeef3b0b721ad2795`

The initial bytes contain references to $201B, $2900 and $2A60, matching the
Utility ROM routine addresses documented in the Heathkit manual. This is
supporting evidence, not proof of authenticity or correct operation. Matching
reads establish consistency, not absolute correctness or chip manufacturer.

Source: [Heathkit parts cross-reference](https://tubularelectronics.com/Heath_Manual_Collection/Heath_Manuals_O-RX/Parts%20Cross%20Reference/heath%20parts%20crossreference.html).
See also the [Barlino II device list](https://www.batronix.com/pdf/BX32PBarlino-II-DeviceList.pdf#page=183).

### U107 discrepancy

The manual's installation paragraph on printed page 10 names U103–U106 for
6264s. Its specifications on printed page 13 say U103–U107, and Figure 4
maps U107 as an 8 KB-capable socket. The fold-in schematic shows U107 with the
same configurable signal arrangement as U103–U106 and a separate CE7 decoder
output. Together these support 6264 use in U107; they do not prove the actual
board, decoder revision, or every address works. Verify U107 on the bench.

## Pin and electrical comparison

The schematic's U103–U107 socket connections match the Alliance PDIP pinout
when jumpers are set for a 6264:

| AS6C6264 pins | Function | Board connection |
| --- | --- | --- |
| 2–10, 21, 23–25 | A12, A7–A0, A10, A11, A9, A8 | Corresponding address lines; A11 selected by column 1 C |
| 11–13, 15–19 | DQ0–DQ7 | D0–D7 |
| 14, 28 | Ground, Vcc | Ground and jumper-selected supply |
| 20 | CE# | Socket-specific decoder select through column 3 B |
| 22 | OE# | Decoder output-enable through column 4 B |
| 26 | CE2, active high | Selected supply |
| 27 | WE# | R/W signal |
| 1 | NC | Socket ties it to the selected supply; Alliance marks it no-connect |

The chip specifies 2.7–5.5 V operation, 55 ns maximum address and chip-enable
access, 30 ns maximum output-enable access, and 45 ns minimum write pulse.
The board specifies a 1 MHz system clock. These figures are encouraging, but
the clock period alone is not a timing proof: decoder delays, E phase widths,
CPU setup/hold requirements, loading, and actual signal levels must be included
in a complete worst-case analysis. The Alliance input-low maximum is 0.6 V;
verify actual levels if readings are marginal or operation is intermittent.

The device can retain data down to 1.5 V under its specified chip-disable
conditions. The manual says column 2 A connects RAM to Vsb during sleep, but
the complete system's voltage, control signals and transitions determine
whether retention works. Do not equate sleep retention with retention after
disconnecting the battery or switching off all power.

## Proposed bench verification

1. Record installed devices, ROMs, decoder and jumpers. Confirm U104 is free,
   the chip marking is AS6C6264-55PCN, and the board and supply are healthy.
2. With power off, set U104 J110=C, J109=B, J112=B, J111=B. Fit one chip in
   the correct orientation. Verify supply and ground, then power up and check
   normal startup and actual supply voltage.
3. Use a known-safe monitor or test program to write and read patterns over
   $4000–$5FFF, including $00, $FF, $55, $AA, walking bits and address-based
   patterns. Test the first and last byte and check for address aliasing. A
   RAM test is destructive to the tested range: preserve any needed contents
   and ensure the test code, stack and system data do not occupy that range.
4. Repeat for each free socket and its range, one device at a time. Check
   simultaneous population and cross-socket aliasing after individual tests.
   Keep U103 free if the Utility ROM is needed; test U107 explicitly because
   of the manual discrepancy.
5. If sleep retention is needed, configure the selected socket for Vsb with
   power off, verify standby voltage and safe control levels during sleep and
   wake, and check patterns before and after repeated sleep cycles. Record
   failures and measurements in the lab inventory.

## Sources

- [ET-18-6 Memory Expansion Accessory manual and schematic](../docs/heathkit-ET(W)-18-complete/ET-18%20Robot%20Memory%20Expansion%20Accessory%20ET-18-6.pdf), printed pages 10–11, 13–14 and fold-in schematic.
- [Alliance Memory AS6C6264 datasheet, July 2017](../docs/datasheets/Alliance_Memory_64K_AS6C6264v2.0July2017.pdf), pages 1–4, 8 and 12.
- Local parts-is-parts `inventory/immediate.csv` and `inventory/ancillary.csv`.
