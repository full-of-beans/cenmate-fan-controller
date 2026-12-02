# Future hardware improvements

This document records independent proposals for future hardware revisions. Inclusion does not authorize implementation or change the ordered CMFC001 prototype.

## Analog current sensing for cost and complexity reduction

**Status: Proposed — pending validation.**

### Motivation

CMFC001 uses an INA228 digital power monitor and a 1 mΩ Kelvin shunt on the positive 12 V HDD backplane feed. The fan branch is upstream of the shunt and is not measured. The primary control requirements are enclosure power-state detection and feedforward estimation of HDD thermal load, not precision energy metering.

A lower-cost analog high-side current-sense amplifier and the XIAO RP2350's integrated 12-bit ADC may satisfy these requirements with fewer components, simpler routing, wider pin spacing, easier sourcing and assembly, and less device-specific firmware.

### Candidate architecture

Evaluate the TI INA190A4 (200 V/V gain) or equivalent. Retain high-side Kelvin sensing and common system ground; a low-side shunt could introduce ground offsets or alternate return paths through USB. Use a 3.3 V amplifier supply, local bypass capacitor, suitable input/output filtering and an available ADC channel. Ground REF for unidirectional measurement; configure enable as required by the selected package. Consider a reference offset if near-zero output swing limits power-state detection.

The INA190 offers SC70-6 (0.65 mm pitch) and thin SOT-23-8 (0.65 mm pitch) options versus the INA228 VSSOP-10 (0.5 mm pitch). Verify exact package pinout and land pattern before implementation. Compare actual distributor availability and complete circuit cost, not just IC price. Eliminate I²C pull-ups and address circuitry only if no other devices require them.

### Nominal measurement performance

For a nominal 3.3 V ADC reference, 12-bit conversion and 200 V/V gain, the ideal current step is 3.3 / (4096 × gain × shunt resistance).

| Parameter | 1 mΩ | 1.5 mΩ |
| --- | ---: | ---: |
| Ideal full-scale current | 16.5 A | 11 A |
| Ideal current step | 4.03 mA | 2.69 mA |
| Equivalent power step at 12 V | 48.3 mW | 32.2 mW |
| Shunt drop at 9 A | 9 mV | 13.5 mV |
| Shunt dissipation at 9 A | 81 mW | 121.5 mW |
| Amplifier output at 9 A | 1.8 V | 2.7 V |

These are calculations, not measured accuracy or guaranteed usable range. Output swing, ADC noise and nonlinearity, reference stability, amplifier offset and gain error, shunt tolerance and temperature drift all matter. The 9 A comparison is based on the supply label, not an authorization to exceed the existing 7 A barrel connector rating. Preserve startup headroom and verify shunt pulse ratings.

A provisional target is 10–20 mA usable resolution and ±50 mA calibrated accuracy, subject to measured control requirements. Averaging may reduce random noise but cannot eliminate systematic errors.

### Trade-offs and validation

**Alternative digital monitor — INA226:** Before selecting the INA190, compare retaining the INA228 architecture with a lower-cost INA226. The INA226 provides a dedicated 16-bit ADC, bus-voltage and power measurements, and configurable averaging without consuming an RP2350 ADC channel. With a 1 mΩ shunt, its nominal current step is 2.5 mA and its maximum 10 µV input offset corresponds to 10 mA (approximately 0.12 W at 12 V), excluding other errors. It retains I²C and associated passives and the 0.5 mm-pitch VSSOP-10 package, and requires device-specific firmware; it lacks the INA228's energy/charge accumulation and higher precision. The INA190 may still offer simpler routing, fewer placements and easier assembly. Preliminary distributor comparisons suggest the INA226 may cost less than the INA190, but refresh like-for-like pricing and availability at prototype quantities before deciding. Compare complete BOM cost, usable accuracy, standby detection, power estimation, PCB area, assembly effort and firmware complexity across all three options. Verify pinout, filtering and calibration before adopting either alternative. See the [TI INA226 datasheet](https://www.ti.com/lit/ds/symlink/ina226.pdf).

The analog approach loses integrated bus voltage, power, energy and charge measurements. Estimate power using nominal supply voltage only if its variation is acceptable; otherwise evaluate an additional ADC voltage-divider channel. Verify ADC availability alongside the two thermistors, ADC reference quality, input settling, filtering, calibration, and amplifier behavior when USB power and the 12 V supply sequence independently.

- [ ] Use CMFC001 telemetry to characterize off, standby, spinning idle, active I/O and startup loads.
- [ ] Establish minimum useful accuracy, resolution, dynamic range and response time for thermal control and power-state detection.
- [ ] Replay quantized/noisy telemetry through the cooling algorithm to assess sensitivity to reduced precision.
- [ ] Bench-test candidate analog hardware, including near-zero output, temperature drift, saturation and recovery, and power sequencing.
- [ ] Compare full BOM cost, sourcing, PCB routing/area, assembly effort and firmware complexity.
- [ ] Select gain, shunt and package only after validation.

No schematic, PCB, firmware, BOM or manufacturing changes are proposed for CMFC001. No specific future revision is committed to this architecture.

### References

- [TI INA190 datasheet](https://www.ti.com/lit/ds/symlink/ina190.pdf)
- [TI INA228 datasheet](https://www.ti.com/lit/ds/symlink/ina228.pdf)
- [RP2350 datasheet](https://datasheets.raspberrypi.com/rp2350/rp2350-datasheet.pdf)
- [Hardware revision register](hardware-revisions.md)

## Surface-mount alternatives for Q1 and Q2

**Status: Proposed — pending validation.**

Replace the two through-hole 2N3904 NPN transistors in the fan tachometer interfaces with either of the following options. Preserve the existing circuit function and independent channels.

| Parameter | Individual transistors | Dual transistor |
| --- | --- | --- |
| Candidate | MMBT3904 | onsemi MBT3904DW1T1G |
| Quantity | 2 | 1 |
| Package | SOT-23-3 | SOT-363 / SC70-6 |
| Nominal body dimensions | 2.9 × 1.3 mm each | 2.0 × 1.25 mm |
| Lead pitch | 0.95 mm | 0.65 mm |
| Total solder joints | 6 | 6 |
| Nominal combined body area | 7.54 mm² | 2.50 mm² |

Body area excludes pads, courtyards and routing; compare actual KiCad land patterns before selecting a package.

Both options eliminate six through-hole joints and permit reflow assembly. Individual SOT-23 devices offer easier handling, wider pitch and independent placement near each tachometer circuit. The dual package reduces component placements by one and nominal body area by about 67% relative to two SOT-23 devices, but concentrates routing and requires finer placement. Its 0.65 mm pitch is still wider than the existing INA228's 0.50 mm pitch.

- [ ] Verify manufacturer-specific pin mapping, voltage/current ratings, gain and saturation behavior at actual tachometer operating currents.
- [ ] Compare routing, courtyard area, component pricing and assembly/rework effort.
- [ ] Validate both independent tachometer channels and startup behavior with the selected device.

Reference: [onsemi MBT3904DW1T1G datasheet](https://www.onsemi.com/pdf/datasheet/mbt3904dw1t1-d.pdf).

## Transition ordinary resistors and ceramic capacitors from 0805 to 0603

**Status: Proposed — pending validation.**

Evaluate standardizing ordinary low-power chip resistors and suitable multilayer ceramic capacitors (MLCCs) on 0603 (1608 metric) rather than 0805 (2012 metric) for future revisions.

| Parameter | 0805 | 0603 |
| --- | ---: | ---: |
| Nominal body dimensions | 2.0 × 1.25 mm | 1.6 × 0.8 mm |
| Nominal body area | 2.50 mm² | 1.28 mm² |

This represents about 49% less nominal body area per component, not necessarily the same reduction in PCB courtyard area. Potential benefits include routing flexibility and more compact placement. The existing Murata NCU18XH103F60RB thermistors TH1 and TH2 already use 0603 packages, providing relevant assembly experience with CMFC001.

Evaluate PWM series resistors, tachometer bias resistors, thermistor pull-ups, gate bias resistors and any future ADC filter resistor. Retain larger packages wherever power dissipation, voltage rating, pulse capability, tolerance, temperature coefficient or rework requirements justify them. The high-current Kelvin shunt is excluded. For capacitors, C1–C4 currently use Samsung CL21B104KACNFNC (0805, 100 nF, 25 V, ±10%, X7R). Evaluate Samsung CL10B104KA8NFNC (0603, nominally 100 nF, 25 V, ±10%, X7R) or an equivalent as a common replacement for filtering and decoupling. Confirm exact ordering codes and datasheets before selection. Equal nominal ratings do not guarantee equal effective capacitance: compare DC-bias derating, temperature behavior, impedance, ESR/ESL and filtering performance at actual operating voltages. Retain larger capacitors where required. Use 0603 as the preferred ordinary passive package, not a mandatory size for every component.

- [ ] Review CMFC001 assembly and rework experience before committing to smaller passives.
- [ ] Verify electrical ratings and derating for each resistor and select suitable manufacturer parts.
- [ ] Verify effective capacitance and impedance of candidate 0603 MLCCs at operating bias and temperature; validate decoupling and filter response.
- [ ] Compare actual KiCad footprints, stencil apertures, routing and BOM cost.

These proposals are independent of the analog current-sensing proposal and do not change the ordered CMFC001 hardware.
