# Non-lead battery candidates for the ET-18-3 remote

Research date: 28 December 2026. **Candidates for evaluation, not verified
drop-in replacements.** Because the remote is handheld, battery weight is a
critical selection criterion. The NX LiFePO₄ pack is the leading lightweight
candidate, subject to electrical and charging verification; NiMH remains a
non-lithium alternative. No battery has been purchased or tested in this remote.

## What the remote needs

The [original operation manual](../docs/heathkit-ET(W)-18-complete/ET-18%20Robot%20Remote%20Operation%20Manual%20ET-18-3.pdf),
pages 29 and 33, specifies a 6 V, 1.2 Ah sealed rechargeable battery, about
125 mA typical current, and a 5 V regulator U501. It describes D501 as part of
the original charger circuit; the parts list identifies D501 as a 1N4002.
The stated 12-hour charging time applies to the original battery and charger.
The manual does not establish the acceptable input-voltage range or physical
dimensions of the installed battery. The separate transmitter module and other
circuits must also be assessed; U501 alone does not establish a safe range.

Nominal 6 V does not mean a battery stays at exactly 6 V: a freshly charged
five-cell NiMH pack or two-cell LiFePO₄ pack can exceed that voltage, and both
fall as they discharge. Verify the complete range under load, the regulator's
dropout, and all components connected to the battery before choosing a pack.
At 125 mA, simple capacity/current arithmetic gives about 16 hours for 2 Ah or
12 hours for 1.5 Ah, but real runtime may be shorter due to voltage cutoff,
usage and battery condition; these are not measured results.

## Shortlist

| Candidate | Chemistry and size | Why consider it | Open questions |
| --- | --- | --- | --- |
| [WSB 10060](https://www.wsb-battery.de/shop/NiMH-Akkupack-6-V-2000-mAh-5-AA-Mignon-mit-Kabel-und-Stecker) | 5-cell NiMH, 6 V nominal, 2 Ah; approximately 72 × 15 × 52 mm | Non-lithium, nominal voltage matches, flat pack and leads; supplier calls for a five-cell NiMH charger. | Fit, connector/polarity, voltage range and approved charging arrangement. |
| [Tenergy 11106](https://power.tenergy.com/tenergy-nimh-6v-2000mah-side-by-side-receiver-battery-pack-w-hitec-connector-for-rc-aircrafts/) | 5-cell NiMH, 6 V nominal, 2 Ah; approximately 72 × 50 × 15 mm | Similar flat alternative; [EU listing](https://eu.robotshop.com/products/nimh-2000mah-battery-pack-hitec-connector/) supplies dimensions and electrical details. | Manufacturer describes it for RC aircraft receivers only: obtain its approval for this use; connector, fit and charging need verification. |
| [NX MGL9059](https://www.allbatteries.co.uk/lifepo4-battery/6v/1-5ah.html) | 2-cell LiFePO₄, 6.4 V nominal, 1.5 Ah; 70 × 37 × 20 mm | Compact protected pack with leads; [datasheet](https://www.allbatteries.co.uk/media/pdf/MGL9059_UK.pdf) specifies 7.2 V charging. | 6.4 V nominal is not proof of compatibility; confirm protection details, voltage range, fit and a charger approved for this exact pack. |
| [BatterySpace 12934](https://www.batteryspace.com/LiFePO4-18650-Battery-6.4V-1500mah-9.6Wh-4A-rate-2S-S.aspx) | 2-cell LiFePO₄, 6.4 V nominal, 1.5 Ah; 75 × 37 × 18.5 mm | Protected pack with documented 7.3 V maximum charge voltage and a listed matching charger. | Verify remote voltage range, protection cutoff, mounting, connector and charger availability/input plug. |

Dimensions exclude allowances for leads, connectors and mounting. LiFePO₄ is
a lithium-ion chemistry; no rechargeable chemistry is risk-free. A protection
circuit is a backstop, not a substitute for the right charger. Do not substitute
ordinary 7.4 V nominal two-cell lithium-ion packs without a separate voltage
and charging analysis.

### Handheld weight comparison

| Candidate | Published battery weight | Comparison |
| --- | --- | --- |
| NX MGL9059 | 90 ± 5 g in its [datasheet](https://www.allbatteries.co.uk/media/pdf/MGL9059_UK.pdf); [retailer lists 95 g](https://www.allbatteries.co.uk/lithium-iron-phosphate-battery-2s1p-ifr18650-pcm-9-6wh-6-4v-1-5ah-mgl9059.html) | Lightest candidate with a verified published weight. |
| WSB 10060 | Approximately 130 g, per [supplier](https://www.wsb-battery.de/shop/Akkupack-6V-2Ah-Ni-MH) | Approximately 35–45 g heavier than NX, with higher nominal capacity. |
| Tenergy 11106 | Approximately 140 g, per [EU listing](https://eu.robotshop.com/products/nimh-2000mah-battery-pack-hitec-connector/) | Approximately 45–55 g heavier than NX. |
| BatterySpace 12934 | Not verified | Ask supplier for pack weight before comparing. |

These are supplier figures, not measurements of the actual packs; they may
include different lead or connector configurations. Weigh the original battery
and the complete new installation, including mounting, connectors and any
onboard charging hardware, and assess balance in the hand. The charger can be
external, so its weight need not be carried. The original battery weight and
the acceptable total remote weight are not yet known.

## Charging and integration

Do not connect the original Heath charger to either chemistry. Its circuit is
not documented as a NiMH or LiFePO₄ charge controller. Use a charger approved
for the exact pack and chemistry, cell count, charge voltage and current;
the two LiFePO₄ candidates above have different published charge voltages.
Ensure the original charging path cannot reach the replacement, including
through the existing charging jack. A removable pack charged externally is a
possible approach, but still requires safe isolation and a protected connector.
Do not assume connecting a new charger to the original jack bypasses D501 or
provides the correct charge profile.

Before ordering or installation:

1. Photograph the existing battery, labels, wiring, charger and compartment;
   measure available space, terminals, polarity and mounting points.
2. Trace the battery, switch and charger paths against the schematic and the
   actual unit. Identify all loads connected directly to the battery and their
   voltage limits; verify U501's identity and dropout under load.
3. Compare the chosen pack's fully charged and minimum operating voltages with
   those limits, and check operation using a current-limited bench supply over
   the approved range. Stop if voltage limits cannot be established.
4. Confirm a compatible charger, connector, fuse/protection and secure insulated
   mounting. Check polarity independently; do not rely on wire color alone.
5. Test runtime and remote functions after installation. Record the chosen pack,
   charger, measured voltages, wiring changes and results here.

## Status

Original battery chemistry, compartment measurements, full remote input range,
and charger arrangement remain unverified. No candidate is yet approved for
installation or charging in this specific unit.
