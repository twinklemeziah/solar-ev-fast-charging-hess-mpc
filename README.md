# Solar-Powered EV Fast Charging Station with Hybrid Energy Storage & MPC

![Status](https://img.shields.io/badge/status-documentation%20%2F%20in%20development-blue)
![Project](https://img.shields.io/badge/type-final--year%20B.Tech%20project-success)
![Tool](https://img.shields.io/badge/simulation-MATLAB%2FSimulink%202024b%20%2F%202023b-orange)

**Official Title:** *Design and Development of a Solar-Powered EV Fast Charging Station Using Hybrid Battery–Supercapacitor Energy Storage and Model Predictive Energy Management.*

---

## Overview

Conventional EV fast charging places heavy, fluctuating demand on the electrical grid. Solar PV helps offset grid dependency, but solar output varies with irradiance, cloud cover, temperature, and time of day.

This project combines:
- **Solar PV generation** with DC-DC conversion
- A **600 V DC bus** (updated from an earlier 48 V configuration)
- A **Hybrid Energy Storage System (HESS)**:
  - **Battery** — high energy density, sustained average power
  - **Supercapacitor** — high power density, rapid transient power support
- **Model Predictive Control (MPC)** for energy management and power allocation
- **Priority-based charging across 4 EV loads**
- **Inverter / V2L output** supporting an AC home load

## System Architecture

```mermaid
flowchart LR
    PV["Solar PV Array"] --> PVDCDC["PV DC-DC Converter (MPPT)"]
    PVDCDC --> BUS["600 V DC Bus (±10%: 540–660 V)"]
    BAT["Battery ESS"] <--> BDCDC["Bidirectional DC-DC"]
    BDCDC <--> BUS
    SC["Supercapacitor ESS"] <--> SDCDC["Bidirectional DC-DC"]
    SDCDC <--> BUS
    BUS --> EV["4 EV Charging Loads (Priority-Based)"]
    BUS --> INV["Inverter (V2L)"]
    INV --> AC["AC Home Load"]
    MPC["MPC Energy Management Controller"] -.-> BDCDC
    MPC -.-> SDCDC
    MPC -.-> EV
```

## Confirmed Working Parameters

### Controller Limits & Bus Reference

| Parameter | Value |
| :--- | :--- |
| DC bus reference (`V_dc,ref`) | **600 V** |
| DC bus target tolerance | **±10%** (`540 V – 660 V`) |
| Maximum battery power | **30 kW** |
| Maximum supercapacitor power | **20 kW** |

> These are working controller references and limits, not continuous operating values.

### EV Charging Loads (Priority-Based Allocation)

| EV | Battery Voltage | Capacity | Initial SOC |
| :--- | :--- | :--- | :--- |
| EV1 | 400 V | 60 Ah | *To be documented* |
| EV2 | 360 V | 20 Ah | 65% |
| EV3 | 300 V | 20 Ah | 67% |
| EV4 | 360 V | 20 Ah | 60% |

One or two priority EVs can receive full charging power while remaining vehicles receive reduced power based on availability and system constraints.

## Key Engineering Equations *(Reference)*

- **Power balance** (storage discharge positive, charge negative): `P_load = P_PV + P_bat + P_SC`
- **Inverter conversion:** `P_AC = η × P_DC`
- **Illustrative MPC objective** *(verify against final implemented model)*:
  `J = Σ [ w_v (V_dc − V_ref)² + w_b P_bat² + w_s P_SC² ]`

## Simulation Environment

- **Preferred:** MATLAB / Simulink **2024b**
- **College environment:** MATLAB / Simulink **2023b** *(keep `.slx` exports compatible when submitting)*

## Repository Structure

```text
solar-ev-fast-charging-hess-mpc/
├── matlab/       # .m scripts, MPC functions, parameter initialization
├── models/       # Simulink .slx models (2024b / 2023b exported)
├── results/      # Plots, DC bus waveforms, SOC curves, comparison tables
├── docs/         # Interview prep, missing specs checklist, final report
├── LICENSE
└── README.md
```

## Pending Details to Add

- [ ] PV array power rating and datasheet parameters
- [ ] Exact MPPT algorithm used in final model (P&O / Incremental Conductance / other)
- [ ] DC-DC converter and inverter topologies
- [ ] Battery chemistry, voltage, and capacity specs
- [ ] Supercapacitor module capacitance and voltage rating
- [ ] Exact implemented MPC cost function, weights, horizon, and sample time
- [ ] Simulation results (irradiance step, load transient, SOC profiles, DC bus deviation)

## License

Released under the [MIT License](LICENSE).
