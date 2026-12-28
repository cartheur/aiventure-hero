# SRAM retention in HERO-1

The ET-18-6 memory expansion board can power each RAM socket from a regulated
standby supply, **Vsb**, while HERO sleeps. This allows selected SRAM to retain
its contents when the main Vcc supply is turned off during sleep. Each socket
has its own supply jumper: position **A** selects Vsb, and position **B**
selects main Vcc. The standby supply is nominally 5 V.

The planned population includes two SRAM types with specified low-voltage
retention. Neither guarantee establishes that data will survive complete power
or battery disconnection.

| Device | Planned socket | Normal operating supply | Minimum retention voltage | Retention conditions |
| --- | --- | --- | --- | --- |
| Hitachi HM6116LP-2 | U102 | 4.5–5.5 V | 2.0 V | /CS deselected and inputs at the levels specified by Hitachi |
| Alliance AS6C6264-55PCN | U104–U107 | 2.7–5.5 V | 1.5 V | CE# at least Vcc − 0.2 V, or CE2 at most 0.2 V |

The Hitachi **L** designation identifies the low-power variant. Its datasheet
guarantees low-voltage retention for the L variant, not the standard
HM6116P-2. The minimum retention voltages are not minimum voltages for normal
reads and writes. Check the full datasheets for input levels, current limits,
and the required timing during entry into and recovery from retention.

## Supply jumpers

| Socket | Supply jumper | Standby position |
| --- | --- | --- |
| U102 | J101 | A |
| U103 | J105 | A, if populated with RAM |
| U104 | J109 | A |
| U105 | J113 | A |
| U106 | J117 | A |
| U107 | J121 | A |

The ET-18-4 Utility ROM is planned for U103; the manual says ROMs use main
Vcc, so its supply jumper should be set to **B**, not A. Set all jumpers with
power off and use the manual to configure the remaining jumpers for each
installed device.

## Status and verification

The owner is purchasing ten HM6116LP-2 chips. Their markings, condition and
operation remain to be checked on arrival. The parts inventory records six
AS6C6264-55PCN chips. No sleep-retention test has yet been performed on this
board.

After the board and individual RAM sockets have passed normal read/write
tests, configure the intended RAM sockets for Vsb with power off. Write known
patterns, measure standby voltage and control levels through sleep and wake,
then check the patterns after repeated cycles. Verify U107 separately because
of the discrepancy in the Heathkit manual.

## Sources

- [Hitachi HM6116 datasheet](HM6116P-2.PDF), especially the low-Vcc retention
  characteristics on its final page.
- [Alliance AS6C6264 datasheet](Alliance_Memory_64K_AS6C6264v2.0July2017.pdf),
  especially its data-retention characteristics and waveforms.
- [ET-18-6 memory expansion manual](../heathkit-ET(W)-18-complete/ET-18%20Robot%20Memory%20Expansion%20Accessory%20ET-18-6.pdf),
  printed pages 10–11 and 14.
- [Memory-expansion report](../../memory-expansion/README.md) for the socket
  map, chip placement, jumper settings and board qualification.
