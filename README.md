# 50 V LVDC Microgrid Simulation & Conductance/ROCOG Protection

A MATLAB/Simulink model of a multi-node Low-Voltage DC (LVDC) microgrid designed to study converter-interfaced power balancing and fault isolation under low- and high-impedance fault conditions. Developed as part of an industrial internship study at **Visakhapatnam Steel Plant (RINL)**.

## Context & Background
- **Internship Affiliation:** Completed during a two-month industrial internship at Visakhapatnam Steel Plant (RINL), building on practical exposure to industrial power distribution networks, substation protection equipment, switchgear, and synchronization studies.

## Architecture Overview
- **DC Bus:** 50 V nominal distribution bus.
- **PV Generation:** 300 W PV array ($V_{oc} = 37\text{ V}$, $I_{sc} = 10.5\text{ A}$) interfaced via a 20 kHz boost converter with an Incremental Conductance (`MPPT_IncCond`) MATLAB Function controller.
- **Energy Storage:** 36 V / 120 Ah Lead-Acid battery connected through a bidirectional buck-boost converter with PI voltage regulation ($V_{ref} = 50\text{ V}$).
- **Distribution Network:** Segmented feeder lines ($R_{AB}, R_{AC}, R_{AE}, R_{CD}, R_{CF} = 0.5\ \Omega$) feeding four $50\ \Omega$ resistive loads ($R_{L1}$–$R_{L4}$) with Ideal Switch breakers (`S1`–`S8`) and local voltage/current measurements.

## Protection Scheme
- **Relays:** Four discrete relay subsystems (`Relay_S1`, `Relay_S3`, `Relay_S5`, `Relay_S7`) sampled at $1\ \mu\text{s}$.
- **Detection Method:** Apparent conductance ($G = I/V$) and Rate of Change of Conductance ($\text{ROCOG} = dG/dt$) with low-pass filtering and S-R flip-flop latching.
- **Coordination:** Primary and backup tripping with a 20 ms backup delay (`bdly`) to handle both low-impedance (`F1`, $R_{F1} = 0.05\ \Omega$) and higher-impedance (`F3`, $R_{F3} = 9.375\ \Omega$) faults.

## Test Scenarios to Document
1. **Irradiance Transient:** Step change (e.g., 700 to $50\text{ W/m}^2$) to confirm bus regulation and zero nuisance trips.
2. **Low-Impedance Fault (`F1`):** Primary relay operation and bus recovery.
3. **High-Impedance Fault (`F3`):** Sensitivity check and backup coordination timing.

## Repository Structure
- `*.slx` — Main LVDC microgrid and relay Simulink model
- `scripts/` — Parameter initialization, fault-timing sweeps, and plot export scripts (recommended)
- `results/` — Saved waveforms and trip-time logs
