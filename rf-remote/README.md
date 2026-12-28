# HERO-1 RF remote preparation

![HERO-1 RF handheld remote](hero-rf-remote.png)

Install and test the ET-18-3 remote accessory after the memory expansion has
been installed and verified. The user has an RF card and handheld remote;
their exact contents and condition still need to be checked.

## Remote battery

- [ ] Select a non-lead replacement using [the battery candidate analysis](BATTERY-CANDIDATES.md).
  The original specification is 6 V, 1.2 Ah, Heath part 418-44. None of the
  candidates has yet been confirmed to fit or operate with this particular remote.
  Weight and balance are critical because the unit is handheld; weigh the
  original battery and complete replacement assembly.
- [ ] Inspect the old battery for leakage, swelling and terminal corrosion;
  replace it if its condition is doubtful. Verify polarity before connecting.
- [ ] Isolate the original charger path and use a charger approved for the
  selected replacement chemistry and pack. The manual's 12-hour charge time
  applies to the original system only.

## Inventory before installation

- [ ] Identify the receiver, logic and interface boards, handheld transmitter,
  and their mounting hardware and shield. Photograph both sides and all labels.
- [ ] Find the receiving wire antenna, handheld telescoping antenna, receiver
  crystal at Y201 matched to the transmitter module, and alignment tool.
- [ ] Check the interface and head wiring, including the 25-wire flat cable,
  long and short 10-wire cables, 2-wire cable, jumper and cable ties, against
  the operation manual parts list and illustrations. Record anything missing.
- [ ] Check the boards, plugs and cables for damage, corrosion and previous
  modifications. Verify the transmitter and receiver markings and applicable
  local radio rules before transmitting.
- [ ] Have appropriate screwdrivers, nut drivers, multimeter, cable ties and
  a nonmetallic alignment tool available. Keep the teaching pendant available
  for comparison and testing.

## Installation and checkout

- [ ] Record the working robot and memory-expansion baseline. Back up any
  valuable RAM contents before disconnecting power.
- [ ] Unplug the robot charger, switch power off and follow the operation
  manual's installation sequence and illustrations. Verify power is isolated
  before handling boards or connectors; document original connections.
- [ ] Fit the interface board and the receiver/logic assembly, shield, cables,
  matched crystal and antenna as shown in the manual. Check connector
  orientation and clearance from battery terminals and metalwork.
- [ ] Check head movement through its full range by hand, with power isolated,
  and ensure cables cannot snag or pull loose.
- [ ] With both batteries ready, follow the manual's receiver alignment and
  checkout procedure if needed. Record original coil settings before any
  adjustment; do not force the tuning slugs or open the transmitter module.
- [ ] Test remote keyboard and pendant functions with the robot in a clear,
  controlled area, then verify the physical teaching pendant and memory
  expansion still work. Record results and any faults.

## References

- [Remote operation manual](../docs/heathkit-ET(W)-18-complete/ET-18%20Robot%20Remote%20Operation%20Manual%20ET-18-3.pdf): parts and installation pages 7–13, alignment pages 14–15, specifications page 29, replacement parts page 42.
- [Remote illustration booklet](../docs/heathkit-ET(W)-18-complete/ET-18%20Robot%20Remote%20Operation%20Manual%20Illuatration%20Booklet%20ET-18-3.pdf).
- [Remote assembly manual](../docs/heathkit-ET(W)-18-complete/ET-18%20Robot%20Remote%20Control%20Accessory%20Assembly%20Model%20ET-18-3.pdf): original battery and charger parts and handheld assembly.
- [Memory expansion qualification](../memory-expansion/BOARD-QUALIFICATION.md).
