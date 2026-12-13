# Session Handoff & Context Summary

> **Quick Resume Prompt (for a new computer/session):**
> *"Read `SESSION_HANDOFF.md` and `VCO_FinFET_Design.md` in this repo, and let's continue from where we left off with KLayout + ASAP7 FinFET VCO layout generation."*

---

## 1. Repository & Git Configuration
- **GitHub Repository:** `https://github.com/chengchgithub/AI_Agent.git` (branch: `main`)
- **Git Author Identity:**
  - `user.name`: `chengchgithub`
  - `user.email`: `chengch@fcu.edu.tw`
- **Authentication:** HTTPS with Git Credential Manager (`credential.helper=manager`).

---

## 2. Work Completed So Far
1. **FinFET Analog Design & Layout Methodology** (`FinFET_Analog_Design_and_Layout.md`)
   - Discrete width quantization (`N_fin`) and restricted discrete channel lengths (`L`).
   - Shift from square-law equations to calibrated `g_m / I_D` lookup tables and low-headroom architectures (`V_DD < 1.0 V`).
   - Strict unidirectional gridded layout, multi-patterning/coloring rules, dummy fins & dummy poly gates, LDE (WPE/LOD/PSE), `M0`/`M1` parasitic resistance & multi-via drops, self-heating (SHE), and modular common-centroid unit-cell matching.
2. **VCO Schematic & Topology Modifications for FinFET** (`VCO_FinFET_Design.md`, `vco_finfet_schematics.html`)
   - **Ring VCO:** Replace 4-stack current-starved cells with a **supply-regulated 2-stack CMOS inverter core** (`L_analog` regulator/IDAC + `L_min` core) plus **hybrid coarse switched MOM cap bank + small fine varactor** for low `K_VCO` and full swing.
   - **LC-Tank VCO:** Replace 3-stack tail+PMOS+NMOS with **NMOS-only `-g_m` cross-coupled pair**, **binary-weighted MOM switched-cap bank + small fine varactor**, and a **`2f_0` LC tail noise filter**.

---

## 3. Next Step (Where to Resume)
- **Goal:** Generate and verify FinFET VCO layouts using **KLayout** and the **ASAP7 (7 nm FinFET)** open PDK.
- **Confirmed Approach:**
  - **Ring VCO** is the best fit for ASAP7 + KLayout (via ASAP7 standard-cell placement/routing or a Python `klayout`/`pya` parametric FinFET GDSII generator aligned to ASAP7 Fin/Poly grid, followed by KLayout DRC).
  - *(Note: ASAP7 does not include calibrated RF spiral inductors out of the box for full LC-Tank RF verification, though MOM caps on upper metals are supported.)*
- **Pending Specs to Confirm on Resume:**
  1. Confirm **Ring VCO** (or LC-Tank / MOM cap test).
  2. Target oscillation frequency, supply voltage (`~0.7 V` for ASAP7), and number of stages.
  3. Top optimization priority (phase noise/jitter, tuning range, power, or VCO-ADC linearity).
  4. Whether to install KLayout + ASAP7 on the new machine first or start by writing the Python GDSII layout generator script.
