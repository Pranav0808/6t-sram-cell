# 6T SRAM Bit Cell

## Project Overview

This project presents the design and simulation of a standard 6-transistor (6T) CMOS SRAM cell in Cadence Virtuoso using the 90nm Generic Process Design Kit (`gpdk090`).

The repository covers a comprehensive stability and power performance analysis across all primary operating modes: **Hold**, **Read**, and **Write**, as well as full custom **Physical Layout** and physical verification (DRC/LVS).

---

## 6T SRAM Schematic

![6T SRAM Schematic](./images/sram_schematc_.png)

### Schematic Description

The core memory cell uses two cross-coupled CMOS inverters for data retention, paired with two NMOS access transistors to control communication with the bit lines.

* **Storage Latch (PM0, PM1, NM0, NM1):** Cross-coupled inverters that hold the complementary bit state across storage nodes **Q** and **Qb**.
* **Access Transistors (NM2, NM3):** Pass-transistors connecting the internal nodes ($Q$, $Q_b$) to external bit lines when enabled.
* **Word Line (WL):** Gates the access transistors to toggle the cell between isolated state (Hold) and active states (Read/Write).
* **Bit Lines (BL / BL_bar):** Complementary signal lines used to read stored data or force new data into the cell.

---

## Hold State Stability Analysis

![SRAM DC Hold State Stability Butterfly Curve](./images/SRAM_DC(hold%20state%20stability).bmp)

### Stability Description

* **Sweep Method:** Evaluated using a DC voltage sweep on the internal complementary nodes ($V_Q$ vs. $V_{Qb}$ and $V_{Qb}$ vs. $V_Q$) from $0\text{ V}$ to $1.0\text{ V}$.
* **Static Noise Margin (SNM):** Extracted by measuring the largest square that fits inside the eyes of the Voltage Transfer Characteristic (VTC) butterfly curve. The symmetrical profile confirms strong noise immunity and data retention in standby mode.

---

## Total DC Power Analysis

![6T SRAM Hold State Total DC Power](./images/6t_sram_holdstate_total%20dc%20pwr.bmp)

### DC Power Curve Description

* **Power Trajectory:** Shows the total DC power drawn by the cell across the full input voltage sweep.
* **Peak Power Consumption:** Peaks at **22.3898 µW** near $V_{\text{DC}} \approx 0.35\text{ V}$, which corresponds to the region where both PMOS and NMOS devices in the cross-coupled pair are simultaneously conducting.

---

## ADE L Simulation Environment & Power Metrics

![ADE L Hold Total DC Power Setup](./images/hold(total_dc_pwr).png)

![ADE L Static Power Analysis Setup](./images/sram_static_pwr.png)

### Simulation Setup Description

Simulations were executed in Cadence ADE L using the Spectre APS simulator at $27^\circ\text{C}$ with a nominal $V_{DD}$ of $1.0\text{ V}$.

| Parameter | Measured Value | Simulation Setup / Expression |
| :--- | :--- | :--- |
| **Peak DC Power** | $22.3898\ \mu\text{W}$ | DC Sweep ($V_0 = 0\text{ V} \rightarrow 1\text{ V}$) |
| **Peak-to-Peak DC Power ($\Delta P_{\text{DC}}$)** | $22.42\ \mu\text{W}$ | `peakToPeak(getData(":pwr"))` |
| **Static Power Variation** | $25.19\ \mu\text{W}$ | `peakToPeak` across full sweep range |

---

## Device Sizing & Setup

All functional read simulations use transistor aspect ratios optimized for cell stability and read margins:

* **Pull-Up PMOS (PM0, PM1):** $W = 120\text{ nm},\ L = 100\text{ nm}$ ($\beta_{\text{PU}} = 1.2$)[cite: 1]
* **Pull-Down NMOS (NM0, NM1):** $W = 240\text{ nm},\ L = 100\text{ nm}$ ($\beta_{\text{PD}} = 2.4$)[cite: 1]
* **Access NMOS (NM2, NM3):** $W = 120\text{ nm},\ L = 150\text{ nm}$ ($\beta_{\text{AX}} = 0.8$)[cite: 1]
* **Cell Ratio ($\beta$):** $\frac{(W/L)_{\text{PD}}}{(W/L)_{\text{AX}}} = \frac{2.4}{0.8} = 3.0$ (Ensures read stability by preventing internal storage node bounce)[cite: 1]

---

## Read Operation Transient Analysis

### Read '0' Operation

![Read 0 Schematic](./images/read0_schematic.png)

![Read 0 Waveform](./images/read(0)_operation.bmp)

**Circuit Configuration & Waveform Analysis:**
* **Bit Line Load:** $BL$ and $BL\_bar$ are loaded with $10\text{ fF}$ capacitors ($C1$, $C2$) precharged to an initial state of $1.2\text{ V}$.
* **Initial Node State:** $Q = 0\text{ V}$, $Q_b = 1.2\text{ V}$.
* **Execution:** When $WL$ transitions high ($1.2\text{ V}$ at $t = 1\text{ ns}$), access transistor $NM2$ turns on. Current flows from $BL$ through $NM2$ and $NM1$ to ground, discharging $BL$ down toward $0\text{ V}$. $BL\_bar$ remains high at $1.2\text{ V}$, developing the differential bit line voltage ($\Delta V_{BL}$).

---

### Read '1' Operation

![Read 1 Initial Condition](./images/read_1_initial_condition.png)

![Read 1 Waveform](./images/read(1)_operation.bmp)

**Circuit Configuration & Waveform Analysis:**
* **Initial Condition:** Defined via node set initial conditions ($Q = 1.2\text{ V}$, $Q_b = 0\text{ V}$).
* **Bit Line Load:** $10\text{ fF}$ load capacitors precharged to $1.2\text{ V}$.
* **Execution:** Enabling $WL$ turns on $NM3$, discharging $BL\_bar$ through $NM0$ to ground while $BL$ stays high at $1.2\text{ V}$.

---

## Read Performance & Timing Metrics

### Read Access Time Measurement

![Read Access Schematic Setup](./images/read_access.png)

![Read Access Calculator Measurement](./images/read_access_time%20(1).png)

![Read Access Calculator Detailed Panel](./images/Read_Access_Time.png)

**Metric Analysis:**
* **Definition:** Time delay measured from the $50\%$ point of $WL$'s rising edge ($0.6\text{ V}$) to the moment the discharging bit line ($BL$) drops to $90\%$ of $V_{DD}$ ($1.08\text{ V}$).
* **Calculator Expression:** `delay(?wf1 v("/WL" ?result "tran"), ?value1 0.6, ?edge1 "rising", ?nth1 1, ?td1 0.0, ?tol1 nil, ?wf2 v("/BL" ?result "tran"), ?value2 1.08, ?edge2 "falling", ?nth2 1, ?tol2 nil, ?td2 nil, ?stop nil, ?multiple nil)`
* **Extracted Value:** $106.7\text{ E-}12\text{ s} = \mathbf{106.7\text{ ps}}$

---

## Read Static Noise Margin (RSNM) Analysis

![Read SNM Schematic Setup](./images/READ_SNM_schematic.png)

![Read SNM DC Differential Response](./images/READ_snm_diff.bmp)

**Simulation Setup & Value Conversion:**
* **Schematic Setup:** Word Line ($WL$) is tied high to $1.2\text{ V}$ with $BL$ and $BL\_bar$ held at $1.2\text{ V}$ using $50\text{ fF}$ capacitors ($C1$, $C2$) to simulate worst-case read stress conditions.
* **DC Response Marker Data:**
  * Sweep Input Voltage ($V_{\text{in}}$ at Marker V3): $348.36\text{ mV}$ ($0.34836\text{ V}$)
  * Storage Node $Q$: $924.49\text{ mV}$ ($0.92449\text{ V}$)
  * Storage Node $Q_b$: $162.48\text{ mV}$ ($0.16248\text{ V}$)
* **Converted RSNM Differential Voltage:** Evaluating the worst-case internal voltage differential during read access yields $\Delta V = V_Q - V_{Qb} = 924.49\text{ mV} - 162.48\text{ mV} = \mathbf{762.01\text{ mV}}$.

---

## Write Operation Transient Analysis

### Write '0' Operation

![Write 0 Schematic](./images/WRITE_0_SCHEMATIC.png)

![Write 0 Initial Condition](./images/WRITE_0_IC.png)

![Write 0 Waveform](./images/WRITE_0_graph.bmp)

**Circuit Configuration & Waveform Analysis:**
* **Bit Line Drive:** $BL$ is pulled low to $0\text{ V}$ ($V7 = 0\text{ V}$) while $BL\_bar$ is driven high to $1.2\text{ V}$ ($V6 = 1.2\text{ V}$).
* **Initial State:** Storage node $Q = 1.2\text{ V}$ and $Q_b = 0\text{ V}$ configured via simulator initial conditions.
* **Execution:** When $WL$ transitions high ($1.2\text{ V}$ at $t = 1\text{ ns}$), access transistor $NM2$ turns on and overwrites node $Q$ by discharging it toward $0\text{ V}$. As $V_Q$ drops below the threshold voltage of pull-down transistor $NM0$, $Q_b$ flips and pulls up to $1.2\text{ V}$, successfully writing a logic '0'.

---

### Write '1' Operation

![Write 1 Schematic](./images/write_1_schematic.png)

![Write 1 Initial Condition](./images/write_1_ic.png)

![Write 1 Waveform](./images/WRITE_1_graph.bmp)

**Circuit Configuration & Waveform Analysis:**
* **Bit Line Drive:** $BL$ is held high at $1.2\text{ V}$ ($V7 = 1.2\text{ V}$) and $BL\_bar$ is pulled low to $0\text{ V}$ ($V6 = 0\text{ V}$).
* **Initial State:** Storage node $Q = 0\text{ V}$ and $Q_b = 1.2\text{ V}$ set via initial conditions.
* **Execution:** Word Line ($WL$) enables at $t = 1\text{ ns}$, turning on $NM3$. This discharges $Q_b$ toward ground ($0\text{ V}$), forcing cross-coupled storage node $Q$ to rapidly flip to $1.2\text{ V}$, confirming a successful logic '1' write.

---

## Write Performance & Power Metrics

### Write Access Time Measurement

![Write Access Calculator Measurement](./images/write_access_time.png)

**Metric Analysis:**
* **Definition:** Measured as the propagation delay from $WL$ reaching $50\%$ of $V_{DD}$ ($0.6\text{ V}$) on its rising edge to node $Q$ reaching $50\%$ of $V_{DD}$ ($0.6\text{ V}$) on its rising edge.
* **Calculator Expression:** `delay(?wf1 v("/WL" ?result "tran"), ?value1 0.6, ?edge1 "rising", ?nth1 1, ?td1 0.0, ?tol1 nil, ?wf2 v("/Q" ?result "tran"), ?value2 0.6, ?edge2 "rising", ?nth2 1, ?tol2 nil, ?td2 nil, ?stop nil, ?multiple nil)`
* **Extracted Value:** $45.77\text{ E-}12\text{ s} = \mathbf{45.77\text{ ps}}$

---

### Write Power Analysis (Average & Dynamic Power)

![Write Average Power Transient Waveform](./images/WRITE_avg_pwr.bmp)

![Write Dynamic Power Calculator Measurement](./images/write_dynamic.png)

![Write Instantaneous Power Table Data](./images/write_instan.png)

**Power Metrics Summary:**
* **Average Dynamic Power:** Calculated using continuous time-domain integration `average(I_VDD * VDD)` over the full active transient switching window.
* **Calculator Expression:** `average(i("/V1/PLUS" ?result "tran")*1.2)`
* **Extracted Value:** $-208.4\text{ E-}9\text{ W} = \mathbf{208.4\text{ nW}}$ (magnitude of average power drawn from $V_{DD}$)
* **Peak Instantaneous Power:** Transient current surges occur during internal inverter flipping at $t \approx 1.05\text{ ns}$ (peaking at $-1.390\ \mu\text{W}$ instantaneous power), caused by short-circuit current through the cross-coupled inverter pair during node toggling.

---

## Physical Layout Implementation & Verification

### Physical Layout Overview

![6T SRAM Cell Physical Layout](./images/sram_layout.png)

![6T SRAM Extended View](./images/sram_layout2.png)

**Design & Routing Highlights:**
* **Cell Architecture:** Full custom physical layout of the 6-transistor (6T) SRAM cell designed in Cadence Virtuoso Layout Suite XL using the $90\text{ nm}$ CMOS process technology (`gpdk090`).
* **Symmetry & Compactness:** Designed with a highly symmetrical cross-coupled core and optimized placement of PMOS pull-up transistors within the $N\text{-well}$ region to minimize cell area and parasitic routing capacitance.
* **Interconnect Hierarchy:** Metal1 (blue) and Metal2 (green) layers are utilized for local signal cross-coupling ($Q$, $Q_b$), wordline routing ($WL$), bitlines ($BL$, $BL\_bar$), and $VDD$/$GND$ power rails with proper well and substrate taps.

---

### Physical Verification (DRC & LVS)

![DRC Clean Result](./images/sram_layout_drc.png)

![LVS Extraction Clean](./images/sram_layout_lvs2.png)

![LVS Comparison Match](./images/sram_layout_lvs.png)

**Verification Results:**
* **Design Rule Check (DRC):** **PASSED** — `No DRC errors found.` The layout adheres strictly to all $90\text{ nm}$ design rules, including width, spacing, enclosure, overlap, and density constraints.
* **Layout vs. Schematic (LVS) Extraction:** **PASSED** — `No extraction warnings nor errors were detected.` All connectivity, devices, and substrate contacts were correctly identified.
* **LVS Comparison Match:** **PASSED** — `*** Schematic and Layout Match`. Complete 1-to-1 match between the physical layout netlist and the circuit schematic without any net or pin mismatches.

---

## Project Conclusion

The 6-transistor (6T) SRAM cell has been successfully designed, simulated, and physically verified without any DRC or LVS errors[cite: 1]. 

**Summary Highlights:**
* **Read Stability:** Optimized transistor sizing ratios (Cell Ratio $\beta = 3.0$)[cite: 1] ensure a low ground-bounce on storage node $Q$ during a read operation, preventing unintentional state flipping and ensuring high Static Noise Margin ($\Delta V = 762.01\text{ mV}$)[cite: 1].
* **Write Ability:** Drive strength sizing ratios allow the access transistor to easily overpower the pull-up PMOS during write operations[cite: 1], achieving a fast write access time of $45.77\text{ ps}$[cite: 1].
* **Low Power Performance:** Average dynamic power consumption remains extremely efficient at $208.4\text{ nW}$[cite: 1], confirming that the proposed SRAM cell design satisfies the performance, area, power, and stability criteria required for high-density embedded memory applications[cite: 1].
