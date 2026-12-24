---
title: Electronics Fundamentals — CMEEE
---

# Electronics Fundamentals

**CMEEE Engineering Community · Omdurman Islamic University**

A beginner course on low-voltage DC circuits. Learn how to predict circuit behavior, assemble breadboard circuits, measure safely, and explain results. No prior programming is required.

**Duration:** 12–16 hours across ten lessons.  
**Learning method:** calculate → build → measure → compare → explain.  
**Workbook:** [Download the practical measurement log (CSV)](electronics-workbook.csv).

## Outcomes

- Work with voltage, current, resistance, energy rate and component ratings.
- Apply Ohm's law, series/parallel rules, Kirchhoff's laws and divider calculations.
- Measure DC voltages and resistances with a multimeter.
- Describe capacitors, diode polarity, LEDs and transistor switching.
- Build and test a two-input LED indicator, document results and diagnose wiring errors.

## Equipment

| Component | Quantity / note |
|---|---|
| Independent regulated 5 V DC source with current limit | 1; set current limit about 50 mA for these labs |
| Breadboard and jumper wires | 1 set |
| Digital multimeter with DC voltage and resistance ranges | 1 |
| Resistors (1/4 W) | 330 Ω × 3; 1 kΩ × 3; 2.2 kΩ × 2; 3.3 kΩ × 2; 4.7 kΩ × 2; 10 kΩ × 4; 100 kΩ × 3 |
| 5 mm red LED | 2 |
| 1N4148 or similar small signal silicon diode | 1 |
| 100 µF capacitor (rated 10 V or higher) | 1 |
| 2N3904 NPN transistor | 1; verify package pinout from datasheet |
| Momentary pushbuttons | 2 |
| SPDT switch or equivalent | 1, optional for RC experiment |

## Safety before starting

These labs use a current-limited 5 V DC source only. Never connect mains, automotive batteries, or other high-energy supplies to the breadboard. Switch off the supply before rewiring. Use a supply with a visible current-limit setting and do not use a short circuit as a test. Do not use the meter's current input directly across a supply; in these lessons, current is calculated from the voltage across a known resistor instead. Measure resistance or diode continuity only with the circuit disconnected, with capacitors discharged through a resistor. Use the meter's COM and V/Ω terminals for voltage/resistance measurements. Keep polarity correct on LEDs, diodes and electrolytic capacitors. Verify part ratings and the transistor's actual lead arrangement. If a component becomes hot, switch off immediately and inspect the circuit.

## Course outline

1. Electrical quantities and measurement
2. Ohm's law and component dissipation
3. Series and parallel networks
4. Kirchhoff's laws
5. Voltage dividers and loading
6. Capacitors and RC timing
7. Diodes and LED current limiting
8. NPN transistor as a switch
9. Digital input logic using switches
10. Capstone: two-button transistor indicator

---

## 01 — Electrical quantities and measurement

**Goal:** Read units and measure a voltage between two nodes.

### Key concepts

Voltage is potential difference (V); current is charge flow (A); resistance describes voltage/current ratio for an ohmic element (Ω). Ground (GND) is the reference node, not automatically earth. 1 mA = 0.001 A and 1 kΩ = 1000 Ω. On most breadboards, each short row is connected internally while opposite sides of the central groove are separate; long rails may be split.

### Circuit or setup

```text
+5 V ── 1 kΩ ── GND
          R
```
With the supply off, connect the resistor between two separate rows and connect the rails. Put the black meter lead at GND, red lead at the +5 V node, meter in DC volts. Before powering, verify wiring and confirm meter leads are in COM and V/Ω.

### Worked example

If the meter reads 4.97 V, this is the potential of the red probe relative to the black probe. Reversing the probes gives approximately −4.97 V. A nominal 1 kΩ resistor with ±5% tolerance may measure from 950 to 1050 Ω.

### Practical activity

Measure the resistor out of circuit with the source disconnected. Return the meter to DC voltage, energize the 5 V circuit, and measure the source and resistor voltages. Record actual readings in the workbook.

### Practice challenge

Convert 0.0075 A to mA, 4.7 kΩ to Ω, and 2200 mV to V. Why must resistance measurements be made with the source disconnected?

---

## 02 — Ohm’s law and component dissipation

**Goal:** Calculate current and wattage of a resistor.

### Key concepts

For an ohmic resistor, V = I × R. I = V/R; R = V/I. The rate of electrical energy converted in a resistor is P = V × I = I²R = V²/R, in watts. Component ratings must be respected, and practical circuits need thermal margin.

### Circuit or setup

Use a 1 kΩ resistor across 5 V as in Lesson 01. Then switch off and replace it with 330 Ω. Do not change wires while energized.

### Worked example

With 5 V and 1 kΩ: I = 5/1000 = 5 mA; P = 25/1000 = 25 mW. With 330 Ω: I = 15.15 mA; P = 75.8 mW. Both are below the 250 mW rating of the specified resistors.

### Practical activity

Measure voltage across each resistor, and measure its resistance when disconnected. Calculate current and dissipation from actual values. Compare to predictions.

### Practice challenge

What minimum resistance across 5 V limits current to 10 mA? Pick a common resistor value not lower than your result.

---

## 03 — Series and parallel networks

**Goal:** Combine resistors and predict branch currents.

### Key concepts

Series components carry the same current. R_total = R1 + R2. Parallel branches share voltage, and 1/R_total = 1/R1 + 1/R2 + …. For two resistors, R_total = R1R2/(R1+R2).

### Circuit or setup

```text
Series:    +5V ── 1k ── 2.2k ── GND

Parallel:  +5V ──┬── 1k ────┬── GND
                └── 2.2k ──┘
```
Build each separately, turning off the source between configurations.

### Worked example

Series: 3.2 kΩ; I = 1.5625 mA. Drops: 1.5625 V and 3.4375 V. Parallel: 687.5 Ω; branches 5 mA and 2.273 mA, total ≈ 7.273 mA.

### Practical activity

Measure the voltage across each resistor in both networks. With the source disconnected, measure equivalent resistance across the network. Calculate total current.

### Practice challenge

Find the equivalent resistance of 1 kΩ, 2.2 kΩ and 3.3 kΩ in parallel. Is it smaller than the smallest resistor?

---

## 04 — Kirchhoff’s laws

**Goal:** Check current conservation at a junction and voltage sums around a loop.

### Key concepts

Kirchhoff’s current law (KCL): signed currents at a node sum to zero. Kirchhoff’s voltage law (KVL): signed voltage changes around a closed loop sum to zero. Start by labeling nodes and assigning current directions; a negative result means the assumed direction was opposite.

### Circuit or setup

```text
+5V ── 1 kΩ ──● Vx ──┬── 2.2 kΩ ── GND
               │      └── 3.3 kΩ ── GND
               └── measure Vx relative to GND
```

### Worked example

The lower parallel network is 1.32 kΩ, so total resistance = 2.32 kΩ. I_total = 2.155 mA; Vx ≈ 2.845 V. Branch currents: 2.845/2200 ≈ 1.293 mA and 2.845/3300 ≈ 0.862 mA. Their sum equals 2.155 mA. KVL: 5 − 2.155 − 2.845 ≈ 0 V.

### Practical activity

Measure Vx and the drop across 1 kΩ. Use measured values to compute all three currents. Check KCL residual and KVL residual; small disagreement is expected with measurement and rounding.

### Practice challenge

Replace the 3.3 kΩ branch with 2.2 kΩ. Predict the new Vx and both branch currents.

---

## 05 — Voltage dividers and loading

**Goal:** Select resistor ratios and account for the connected load.

### Key concepts

An unloaded divider with upper Rtop and lower Rbottom gives Vout = Vin × Rbottom/(Rtop+Rbottom). When a load is connected from Vout to GND, it is in parallel with Rbottom. Voltage dividers are not suitable as general-purpose supplies for varying loads.

### Circuit or setup

```text
+5V ── 10 kΩ ──● Vout ── 10 kΩ ── GND
                │
          optional 10 kΩ load to GND
```

### Worked example

With no extra load, Vout = 2.5 V. Adding a 10 kΩ load gives Rbottom_eq = 5 kΩ, therefore Vout = 5×5/(10+5) ≈ 1.667 V. The unloaded prediction is no longer valid.

### Practical activity

Measure the unloaded midpoint, switch off and connect the load, then measure again. Record the change and calculate percent difference.

### Practice challenge

Find Rtop with Rbottom = 10 kΩ and Vin = 5 V if unloaded Vout should be 1 V. What changes if a 10 kΩ load is attached?

---

## 06 — Capacitors and RC timing

**Goal:** Predict and measure gradual charging and discharging.

### Key concepts

A capacitor stores charge; its voltage cannot jump instantaneously in an ideal circuit. Q = CV. For an RC step from 0 to Vin, Vc(t) = Vin(1 − exp(−t/RC)). During discharge from V0: Vc(t) = V0 exp(−t/RC). Time constant τ = RC. After 1τ, charging reaches about 63.2%; discharging retains about 36.8%.

### Circuit or setup

```text
SPDT selects +5V or GND ── 100 kΩ ──● Vc
                                     │
                                100 µF (+)
                                     │
                                    GND (−)
```
Connect the capacitor with correct polarity and rating; use a switch that selects either +5V or GND, not both. If no switch is available, skip the live experiment and use a circuit simulator. Discharge through the resistor and confirm with the meter before rewiring.

### Worked example

R = 100 kΩ, C = 100 µF = 0.0001 F. τ = 10 s. From 0 V with 5 V input: t=10 s → 3.16 V; t=20 s → 4.32 V; t=50 s → 4.97 V. From 5 V after 10 s of discharge → 1.84 V. Real capacitors have leakage and tolerances.

### Practical activity

With capacitor discharged, select +5V, start a timer and record Vc at 0, 10, 20, 30 and 50 s. Then select GND, record discharge. Compare to the formula. The meter itself can load a high-resistance RC circuit.

### Practice challenge

Calculate τ for 47 kΩ and 100 µF, and the charging voltage at one time constant from 0 to 5 V.

---

## 07 — Diodes and LED current limiting

**Goal:** Identify polarity and calculate a suitable series resistor.

### Key concepts

A diode conducts much more readily in the forward direction. Forward drop varies with current, temperature and type; a small silicon diode may be near 0.6–0.8 V and a red LED near 2 V at modest current. A resistor limits LED current: R ≈ (Vs − Vf)/I. Do not place an LED directly across 5 V.

### Circuit or setup

```text
+5V ── 330 Ω ── LED anode → cathode ── GND
+5V ── 1 kΩ ── diode anode → striped cathode ── GND
```
Build one circuit at a time. Verify each component polarity and actual ratings.

### Worked example

Red LED estimate: (5 − 2)/330 ≈ 9.09 mA. Resistor dissipation ≈ 27.3 mW. Silicon diode with 0.7 V forward drop and 1 kΩ gives about 4.3 mA.

### Practical activity

Measure forward voltage across the LED and voltage across the resistor; calculate current from the resistor measurement. Repeat with the silicon diode. Disconnect before using diode-test mode.

### Practice challenge

For a 5 V source, an LED with Vf≈2.2 V and target 8 mA, find R. Select a common value not below it.

---

## 08 — NPN transistor as a switch

**Goal:** Use a small base current to control an independent LED branch.

### Key concepts

An NPN transistor can be used as a low-side switch: emitter at GND, collector connected to the load, base driven through a resistor. The base resistor limits base current; a base-to-emitter pull-down keeps the transistor off with the switch open. For this low-current lab, a deliberately small forced current gain of about 10 is a starting estimate, not a substitute for the device datasheet.

### Circuit or setup

```text
+5V ── 330 Ω ── LED ── collector (C)
                            │
                        NPN transistor
                            │ emitter (E) ── GND
+5V ── button ── 4.7 kΩ ── base (B)
                             │
                           100 kΩ
                             │
                            GND
```
Check actual 2N3904 pinout on its manufacturer datasheet; do not infer pin order by its appearance.

### Worked example

Assume VBE≈0.7 V and VCE(sat)≈0.2 V. Base-resistor current ≈ (5−0.7)/4700 = 0.915 mA; pull-down takes ≈ 0.007 mA; approximate base current ≈ 0.908 mA. LED branch ≈ (5−2−0.2)/330 = 8.48 mA. Forced current gain ≈ 9.3.

### Practical activity

With button released, LED should be off. Press it: LED should turn on. Measure collector-to-emitter voltage and resistor drop while pressed. If the LED does not behave as predicted, inspect transistor pinout, shared GND and orientation.

### Practice challenge

Explain why a base resistor and pull-down are both useful. Calculate current through the base resistor if it were 10 kΩ.

---

## 09 — Digital logic using switches

**Goal:** Represent Boolean AND and OR using two physical inputs.

### Key concepts

A Boolean input has two logical states. In this example an open switch is 0 and a closed switch is 1. A series switch arrangement implements AND; two parallel switches implement OR. This is a low-voltage teaching model, not a practical digital logic IC or safety interlock.

### Circuit or setup

```text
AND: +5V ── S1 ── S2 ── 330 Ω ── LED ── GND
OR:  +5V ──┬── S1 ──┬── 330 Ω ── LED ── GND
           └── S2 ──┘
```

### Worked example

Truth table:

| S1 | S2 | AND | OR |
|---:|---:|---:|---:|
|0|0|0|0|
|0|1|0|1|
|1|0|0|1|
|1|1|1|1|

### Practical activity

Build the series circuit, verify all four combinations, switch off and build the parallel circuit, then repeat. Record LED state against the truth table.

### Practice challenge

What switch arrangement lights the LED only when both inputs are active? Why is this arrangement not redundant safety circuitry?

---

## 10 — Capstone: two-button transistor indicator

**Goal:** Combine Boolean logic, transistor switching and circuit analysis in a tested prototype.

### Key concepts

Use a series AND input to drive the NPN switch from Lesson 08. Two switches must both be closed before base current can flow. The LED branch is separate from the input branch. The 100 kΩ resistor keeps the transistor off if either switch is open.

### Circuit or setup

```text
+5V ── 330 Ω ── LED ── C
                        │ NPN
                       E ─── GND
+5V ── S1 ── S2 ── 4.7 kΩ ── B
                                     │
                                   100 kΩ
                                     │
                                    GND
```
Assemble on a small breadboard, check every node with the source disconnected, and energize only after checking the expected load current. This is an educational LED indicator, not a machine safety circuit.

### Worked example

Using the same assumed diode and transistor drops as Lesson 08, input branch ≈ 0.915 mA while both buttons are pressed, LED branch ≈ 8.48 mA, total ≈ 9.4 mA. With either button open, both branches should carry negligible steady current.

### Practical activity

Verify all four input combinations. Record measured VR across the LED resistor, VCE and calculated LED current when on; compare to predictions. Document transistor pinout, wiring diagram, observed truth table, and one troubleshooting step.

### Practice challenge

Explain which current path remains open when S1=1 but S2=0. Suggest a way to indicate either button instead, without changing the LED collector branch.

---

## Quick reference and answer key

| Concept | Equation |
|---|---|
| Resistor | V = I R |
| Dissipation | P = VI = I²R = V²/R |
| Series | R_eq = Σ R |
| Parallel | 1/R_eq = Σ(1/R) |
| Divider (unloaded) | Vout = Vin × Rbottom/(Rtop + Rbottom) |
| Capacitor | Q = CV; τ = RC |
| LED resistor | R ≈ (Vs − Vf)/I |

### Exercise answers

1. 7.5 mA; 4700 Ω; 2.2 V. Disconnect because the meter applies its own test signal and external voltage causes incorrect readings or damage.
2. 500 Ω minimum; a common 560 Ω resistor limits nominal current to about 8.93 mA.
3. About 569 Ω, less than 1 kΩ.
4. Lower network 1.1 kΩ; Vx = 5×1.1/2.1 ≈ 2.619 V; each 2.2 kΩ branch ≈ 1.190 mA.
5. Rtop = 40 kΩ; with 10 kΩ load, lower equivalent is 5 kΩ and Vout ≈ 0.556 V.
6. 4.7 s; approximately 3.16 V at τ.
7. 350 Ω minimum for the assumed forward drop; choose 390 Ω (about 7.18 mA).
8. Series resistor limits base current; pull-down removes an undefined/open base state. 10 kΩ base resistor gives about 0.43 mA before pull-down current.
9. Series. A component or switch can fail; there is no fault detection, diagnostics or certified safety architecture.
10. S2 breaks the base current path; connect the switches in parallel for OR behavior.

## Troubleshooting

| Symptom | First checks |
|---|---|
| Voltage different from prediction | Measure source, resistance tolerance and node reference; check connected loads. |
| LED does not light | Confirm polarity, series resistor and rail continuity. |
| Capacitor voltage fails to rise | Check polarity, switch path, resistor value, and whether a load is drawing current. Disconnect if heating. |
| Transistor LED always on | Check base pull-down, pinout and wiring. |
| Transistor LED dims when pressed | Check base resistor value, collector/emitter orientation, supply current limit and LED forward drop. |
| Meter shows overload in resistance mode | Disconnect the source, check range and probes, confirm the component is isolated. |

## Capstone assessment

- Correct circuit and component ratings: 25%
- Predicted and measured values, units and comparison: 25%
- Truth table and repeatable operation: 25%
- Diagram, explanation and troubleshooting notes: 25%

## References

- [OpenStax: Ohm's law](https://openstax.org/books/university-physics-volume-2/pages/9-4-ohms-law)
- [OpenStax: Resistors in series and parallel](https://openstax.org/books/university-physics-volume-2/pages/10-2-resistors-in-series-and-parallel)
- [OpenStax: Kirchhoff's rules](https://openstax.org/books/college-physics/pages/21-3-kirchhoffs-rules)
- [OpenStax: Electrical energy and wattage](https://openstax.org/books/university-physics-volume-2/pages/9-5-electrical-energy-and-power)
- [OpenStax: RC circuits](https://openstax.org/books/university-physics-volume-2/pages/10-5-rc-circuits)
- [All About Circuits: BJT as a switch](https://www.allaboutcircuits.com/textbook/semiconductors/chpt-4/transistor-switch-bjt/)

[Back to CMEEE](https://cmeee-oiu.github.io/)
