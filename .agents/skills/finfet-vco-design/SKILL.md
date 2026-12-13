---
name: finfet-vco-design
description: >-
  Preserves project context, FinFET analog/layout methodology decisions, VCO
  schematic adaptations, and the KLayout + ASAP7 next-step workflow for the
  AI_Agent repository. Use when resuming work on FinFET analog circuits, VCO
  schematics or sizing, KLayout + ASAP7 layout generation, or continuing
  previous discussions in this repository across sessions or computers.
---

# FinFET Analog & VCO Design Workflow

Use this skill to resume the established FinFET analog/VCO design context and KLayout + ASAP7 workflow without re-explaining prior decisions.

## Repository & Git Setup

- **GitHub Remote (`origin`):** `https://github.com/chengchgithub/AI_Agent.git` (`main` branch)
- **Git Identity:** `user.name = chengchgithub`, `user.email = chengch@fcu.edu.tw`
- **Auth:** HTTPS via Git Credential Manager (`credential.helper=manager`); never store or use plaintext passwords.

## Established Design Decisions

1. **FinFET Analog & Layout Methodology** ([FinFET_Analog_Design_and_Layout.md](../../../FinFET_Analog_Design_and_Layout.md)):
   - Replace continuous `W` sizing with integer fin counts (`N_fin`), multi-finger (`NF`), and unit-cell multiples (`M`), with restricted discrete `L` (`L_min` vs. `L_analog`).
   - Replace square-law hand calculations with simulation-calibrated `g_m / I_D` lookup tables and low-headroom topologies (`V_DD < 1.0 V`).
   - Enforce unidirectional gridded layout, multi-patterning rules, dummy fins/poly, LDE-aware common-centroid matching, multi-via `M0`/`M1` drops, and thermal/SHE balance.

2. **VCO Schematic Adaptations** ([VCO_FinFET_Design.md](../../../VCO_FinFET_Design.md), [vco_finfet_schematics.html](../../../vco_finfet_schematics.html)):
   - **Ring VCO (Preferred for ASAP7):** Replace 4-stack current-starved cells with a **supply-regulated 2-stack CMOS inverter core** (`L_analog` regulator + `L_min` core) and **hybrid tuning** (coarse switched MOM cap bank + small fine varactor).
   - **LC-Tank VCO:** Replace 3-stack tail+PMOS+NMOS with **NMOS-only `-g_m` cross-coupled pair**, **binary-weighted MOM switched-cap bank + small fine varactor**, and a **`2f_0` LC tail noise filter**.

## Next Steps (KLayout + ASAP7 Workflow)

1. Check local environment on the active machine (`klayout`, Python `klayout`/`pya`/`gdstk`, and ASAP7 PDK files including `.lyp`, KLayout DRC deck, standard-cell `.gds`, and BSIM-CMG SPICE models).
2. Confirm remaining Ring VCO targets with the user before generating layout:
   - Target oscillation frequency, supply voltage (`~0.7 V` for ASAP7), stage count, and priority metric (jitter/phase noise, tuning range, power, or VCO-ADC linearity).
   - Layout approach: ASAP7 standard-cell placement/routing vs. scripted Python (`klayout.db` / `pya`) FinFET unit-cell array with dummy fins and MOM cap bank.
3. Generate the `.gds` layout and validate with **KLayout DRC** using the ASAP7 rule deck before running post-layout/SPICE checks (`ngspice` / `Xyce`).

## Reference Files in Repository

- [SESSION_HANDOFF.md](../../../SESSION_HANDOFF.md) — Quick resume summary
- [FinFET_Analog_Design_and_Layout.md](../../../FinFET_Analog_Design_and_Layout.md) — Core FinFET design & layout methodology
- [VCO_FinFET_Design.md](../../../VCO_FinFET_Design.md) — Ring & LC VCO schematic comparisons
- [vco_finfet_schematics.html](../../../vco_finfet_schematics.html) — Standalone interactive SVG schematic viewer
