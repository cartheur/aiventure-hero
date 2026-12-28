# ET-18-6 board qualification for the lab ETW-18

Status: **documentation reviewed; physical board and robot not yet inspected
or tested**. The ET-18-6 is intended for HERO-1, but the identity, condition,
completeness and operation of this particular unit remain to be established.
Use the [Heathkit manual](../docs/heathkit-ET(W)-18-complete/ET-18%20Robot%20Memory%20Expansion%20Accessory%20ET-18-6.pdf)
and its illustrated installation procedure alongside this checklist.

The owner reports no SRAM currently installed. The planned population is four
Alliance AS6C6264-55PCN chips in U104–U107, reserving U103 for the Utility ROM
and leaving U102 empty. See [RAM compatibility](README.md) for capacity,
jumper settings and the U107 documentation discrepancy. Installation and
qualification are pending.

The owner will search for a 6116 SRAM for U102. Record its full part marking
and check compatibility before installation.

## 1. Identify and inventory

- [ ] Photograph both sides of the expansion board, all markings and labels,
  cable ends, regulator and hardware before handling or changing anything.
- [ ] Record model, board revision, markings and condition. Confirm U108 is
  the memory decoder PAL and U109 the bus transceiver; note actual markings.
- [ ] Check the 4 MHz crystal, sockets U101–U107, P101/P102, jumpers, tracks,
  solder joints and capacitors for missing parts, corrosion or damage.
- [ ] Inventory the 40-conductor CPU interface cable, four-wire power/sleep
  harness, chassis-mounted 78M05 regulator and its connector, mounting
  spacers, fasteners and board insulator. The manual's parts and pictorials
  describe the original kit; an existing installation may differ.
- [ ] Record the robot's CPU, monitor ROM revision, existing accessory ROMs,
  power and serial arrangements, and whether expansion wiring already exists.
- [ ] Record main and logic battery condition and the robot's startup behavior
  before installation. Preserve the current setup with photos.

Findings and photo references: _pending_.

## 2. Establish installation readiness

The original installation moves the 6808 from CPU board U401 to expansion
board U101. A 40-conductor cable connects U401 to expansion connector P101;
the expansion board provides the CPU's 4 MHz oscillator. The accessory also
uses a separate power/sleep harness and chassis-mounted standby regulator.
It is not simply a memory card to plug into an unused socket.

- [ ] Confirm cable pin-1 orientation and all pins against the manual's
  illustrations; inspect for bent pins, broken conductors and damage.
- [ ] Trace the existing robot and accessory wiring against the manual before
  any harness changes. The original procedure modifies the S201 harness; do
  not assume wire colors, previous modifications or connector orientation
  match without checking the actual machine.
- [ ] Confirm the regulator, insulating sheet, mounting hardware, clearances
  and connectors are present and appropriate. Identify missing parts before
  removing the CPU or modifying wiring.
- [ ] Confirm the relevant monitor ROM and clock configuration against the
  installed machine and its documentation. Do not assume a ROM revision.
- [ ] Make an installation-specific plan and record the original wiring and
  jumper positions. Disconnect power before handling connectors or ICs and
  follow the manual's static-sensitive handling and illustrated orientation.

## 3. Initial board test

- [ ] Install and connect the complete assembly according to the manual,
  with U102–U107 empty for its initial test. Preserve the original hardware
  and configuration record.
- [ ] Check connections, mounting insulation and supply voltages. The manual
  specifies nominal +5 V main and +5 V standby supplies; measure the actual
  rails and investigate out-of-range readings before fitting memory.
- [ ] Follow the manual's initial test: check for `HErol.X` on the display
  and, if fitted, the voice accessory's ready signal. Record the observed
  monitor revision and behavior. Stop and diagnose if startup fails.
- [ ] Check that pre-existing robot functions still work under safe bench
  conditions. The steering fault remains a blocker for free-motion testing.

## 4. Qualify memory and retention

- [ ] Fit one verified RAM device in U104 and perform the pattern, boundary
  and alias checks described in [RAM compatibility](README.md).
- [ ] Test each additional populated socket individually, then test the
  populated sockets together for cross-address interference. Record device
  markings, jumper positions, tested ranges, results and equipment used.
- [ ] If standby retention is required, measure standby power and control
  behavior and perform repeated sleep/wake retention tests. Do not assume
  retention through complete power removal.
- [ ] Record installed accessory ROM placement; the ET-18-4 Utility ROM uses
  U103. Test U107 explicitly because the manual's installation paragraph
  conflicts with its specifications and memory map.

Qualification is complete only when the actual assembly, startup and intended
memory configuration pass these checks. Full worst-case electrical and timing
margin remains a separate analysis unless measured or calculated.
