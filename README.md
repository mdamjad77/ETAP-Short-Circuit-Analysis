# ETAP Short-Circuit Analysis

IEC 60909-based short-circuit analysis of a 50 Hz AC power-system model using **ETAP 19.0.1C**.

## Why Short-Circuit Analysis?

Short-circuit analysis determines prospective fault-current levels under abnormal low-impedance faults. The results are fundamental inputs for:

- Protection and relay studies
- Circuit-breaker interrupting-duty assessment
- Short-time and peak withstand assessment
- Equipment short-circuit rating checks
- Protection coordination
- Subsequent arc-flash studies where applicable

## Study Scope

Three representative buses were evaluated:

- **Bus1 — 33 kV**
- **Bus2 — 6.6 kV**
- **Bus4 — 0.415 kV**

Four fault types were evaluated at each bus:

- 3-Phase
- Line-to-Ground (L-G)
- Line-to-Line (L-L)
- Line-to-Line-to-Ground (L-L-G)

**Total: 12 fault cases**

## Standards and Method

The supplied ETAP reports explicitly identify the calculation as **IEC 60909 Standard**.

The current IEC publication is **IEC 60909-0:2026**, which covers short-circuit-current calculation in three-phase AC systems at 50 Hz or 60 Hz.

> Note: the supplied ETAP reports do not state the exact IEC edition number, so this project does not claim independent validation specifically against IEC 60909-0:2026. It accurately reports that ETAP's IEC 60909 calculation option was used.

- Software: ETAP 19.0.1C
- Frequency: 50 Hz
- Configuration: Normal
- Voltage c-factor: 1.10 at Bus1, 1.10 at Bus2, 1.05 at Bus4
- Peak-current calculation: Method C

## Network Source and Load Data

| Parameter | Value |
|---|---|
| Grid U1 | 1800.470 MVA, 33 kV |
| Grid R/X″ | 0.07 |
| Grid grounding | Wye — Solid |
| Total connected lumped load | 30.0 MVA |
| Load composition | 80% motor / 20% static |
| Load power factor | 85% |
| T1 / T5 | 25 MVA, 33/6.9 kV, 10% Z |
| T3 / T4 | 2.5 MVA, 6.6/0.433 kV, 6.25% Z |

## Initial Symmetrical Fault Current

| Bus | Voltage | 3-Phase I"k | L-G I"k | L-L I"k | L-L-G I"k |
|---|---:|---:|---:|---:|---:|
| Bus1 | 33 kV | 33.758 | 32.970 | 29.235 | 33.398 |
| Bus2 | 6.6 kV | 27.283 | 25.404 | 23.628 | 26.599 |
| Bus4 | 0.415 kV | 55.982 | 55.923 | 48.481 | 56.274 |

## Peak Fault Current — Method C

| Bus | 3-Phase ip | L-G ip | L-L ip | L-L-G ip |
|---|---:|---:|---:|---:|
| Bus1 | 86.279 | 84.265 | 74.719 | 85.359 |
| Bus2 | 70.210 | 65.373 | 60.804 | 68.449 |
| Bus4 | 126.566 | 126.434 | 109.610 | 127.227 |

## 3-Phase Steady-State Current

- Bus1: **31.500 kA rms**
- Bus2: **19.739 kA rms**
- Bus4: **46.435 kA rms**

## Engineering Findings

- **Bus4 has the highest calculated fault-current levels** among the selected buses.
- **L-L is the lowest initial symmetrical fault-current case** at Bus1, Bus2 and Bus4.
- At **Bus4**, L-G = 55.923 kA and 3-phase = 55.982 kA — only about **0.11% difference**.
- At **Bus1**, L-G is about **2.33% below** the 3-phase value.
- At **Bus2**, L-G is about **6.89% below** the 3-phase value.
- At Bus4, the **L-L-G initial current (56.274 kA)** is slightly higher than the 3-phase value.
- The highest peak current is **127.227 kA** for an L-L-G fault at Bus4.

## Professional Study Limitation

This project establishes fault-current levels but does **not** claim completion of:

- Breaker/switchgear device-duty rating comparison
- Relay TCC coordination
- Protection-setting optimization
- Arc-flash incident-energy calculation

Those require additional equipment ratings, protection data and study cases.

## Repository Structure

```text
ETAP-Short-Circuit-Analysis/
├── ETAP_Model/
│   └── ETAP project/model file
├── Figures/
│   ├── Figure_1_Initial_Symmetrical_Fault_Current_Trend.png
│   ├── Figure_2_Peak_Fault_Current_Trend.png
│   └── Figure_3_3Phase_Current_Stages.png
├── Report/
│   └── ETAP_Short_Circuit_Analysis_Final_Report.pdf
└── README.md
```

## Author

**Md Amjad**  
M.Tech — Electrical Power System Management  
**Jamia Millia Islamia, India**
