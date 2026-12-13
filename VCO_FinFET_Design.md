# VCO Design & Schematic Modifications for FinFET Technology

Transitioning a **Voltage-Controlled Oscillator (VCO)** from planar bulk CMOS to **FinFET** (`V_DD ≈ 0.75–0.9 V`) requires both **topology/schematic changes** and **FinFET-aware layout practices** to address reduced voltage headroom, discrete fin width quantization (`N_fin`), `1/f` flicker noise, and `M0`/`M1` parasitic resistance.

---

## 1. Ring VCO: Schematic Comparison

### Traditional Planar Style (4-Stack Current-Starved Delay Cell)

```text
          VDD
           │
        ┌──┴──┐
 Vbp ──○┤ MP_hdr  (PMOS Header Current Source)
        └──┬──┘
        ┌──┴──┐
  in ──○┤ MP_core
        └──┬──┘
           ├──────────► out (to next stage)
        ┌──┴──┐
  in ───┤ MN_core
        └──┬──┘
        ┌──┴──┐
Vctrl ──┤ MN_ftr  (NMOS Footer Current Sink)
        └──┬──┘
          ═╧═ VSS
```

**Why this breaks in FinFET:**
- **4 stacked `V_DSAT` drops** leave too little swing and headroom at `V_DD ≈ 0.8 V`.
- Large analog `K_VCO` on `Vctrl` increases supply/noise-to-jitter sensitivity.
- Short-channel current-starved devices inject strong `1/f` flicker noise.

---

### FinFET-Adapted Style (Supply-Regulated 2-Stack Core + Hybrid Tuning)

```text
       VDD (0.8 V)
        ├───┬──────────────────┐
        │   │                  │
     ┌──┴──┐│                  │
Vctrl─○┤M_reg│ (L_ana, Nfin=12M)│
     └──┬──┘│                  │
        ▼   │                  │
   V_reg (LDO / IDAC Rail)     │
        │                      │
     ┌──┴──┐                   │
 in ─○┤ MP  │ (L_min, Nfin=8)  │
     └──┬──┘                   │
        ├──────────────┬───────┴─────────┬──────────► out → next stage
     ┌──┴──┐           │                 │
 in ──┤ MN  │ (L_min,  │  MOM Cap Bank   │  Small Fine Varactor
     └──┬──┘  Nfin=4)  │  (D[3:0]+SW)    │  (V_fine)
       ═╧═             ┴──||──(SW)──═╧═  ┴──||── V_fine
       VSS
```

**Key FinFET Modifications:**
- **Remove stacking from the delay core:** Only 2 transistors (`MP` + `MN`) sit in the main switching path, preserving full oscillation swing at `0.8 V`.
- **Separate noise-sensitive bias (`M_reg`):** Use the PDK's longer allowed analog length (`L_analog`) and larger multi-fin count (`N_fin`) in the regulator/IDAC to suppress `1/f` noise.
- **Hybrid coarse/fine tuning:** Use a **switched MOM capacitor bank** (`D[3:0]`) for coarse band selection and a small `V_fine` path for fine control, keeping `K_VCO` low.
- **Layout rules:** Identical unit-cell stages surrounded by **dummy fins & dummy poly**, matched `M2`/`M3` inter-stage routing, and **multi-via drops** to mitigate `M0`/`M1` resistance.

---

## 2. LC-Tank VCO: Schematic Comparison

### Traditional Planar Style (Tail-Biased Complementary PMOS + NMOS)

```text
             VDD
              │
           ┌──┴──┐
    Vb ───○┤M_tail│ (PMOS Tail)
           └──┬──┘
       ┌──────┴──────┐
    ┌──┴──┐       ┌──┴──┐
    │ MP1 ├○──┐┌─○┤ MP2 │  (Cross-coupled PMOS)
    └──┬──┘   ││  └──┬──┘
       ├──────┼┼─────┤
       │   ┌──┴┴──┐  │
   V+  ├───┤L_tank├──┤  V-
       ├───┤C_var ├──┤  (Large single varactor -> high K_VCO)
       │   └──────┘  │
    ┌──┴──┐   ││  ┌──┴──┐
    │ MN1 ├───┘└─┤ MN2 │  (Cross-coupled NMOS)
    └──┬──┘       └──┬──┘
       └──────┬──────┘
             ═╧═ VSS
```

**Why this breaks in FinFET:**
- **3-stack (`M_tail + MP + MN`)** severely restricts tank oscillation swing at `0.8 V`.
- A single large varactor creates high `K_VCO` and strong AM-to-PM phase noise conversion.

---

### FinFET-Adapted Style (NMOS-Only `-g_m` + Switched MOM Bank + `2f_0` Tail Filter)

```text
               VDD (0.8 V)
                   │ (Center-tap)
            ┌──────┴──────┐
       ┌────┤   L_tank    ├────┐
       │    └─────────────┘    │
   V+  ├────||──[SW D[4:0]]────┤  V-   (Coarse Switched MOM Cap Bank)
       ├────||──(V_ctrl)───────┤       (Small Fine Varactor, low K_VCO)
       │                       │
    ┌──┴──┐   ┌───────────┐ ┌──┴──┐
    │ MN1 ├───┤ Cross-    ├─┤ MN2 │   (L_min, Nfin=4 × NF=16, common-centroid)
    └──┬──┘   │ Coupled   │ └──┬──┘
       │      └───────────┘    │
       └───────────┬───────────┘
                   │
            ┌──────┴──────┐
            │ 2f₀ LC Tail │ (Suppresses 2nd-harmonic & tail noise)
            │   Filter    │
            └──────┬──────┘
                ┌──┴──┐
         Vb ────┤M_tail│ (L_analog, Nfin=24)
                └──┬──┘
                  ═╧═ VSS
```

**Key FinFET Modifications:**
- **NMOS-only cross-coupled pair (`-g_m`):** Removes the PMOS stack so the tank can swing cleanly around `VDD` even at `0.8 V`.
- **Split frequency tuning:** Binary-weighted **MOM switched-capacitor bank** handles wide PVT coarse tuning while a **small varactor** provides fine tuning with low `K_VCO`.
- **`2f_0` tail noise filter:** Resonates at twice the oscillation frequency (`2f_0`) to present high impedance to even harmonics and block tail flicker/thermal noise upconversion.
- **Layout rules:** Thick top-metal routing for `L_tank` and differential tank buses, **multi-via stacks** down to `M0`/`M1` to preserve tank `Q`, and **common-centroid `MN1`/`MN2` with dummy fins** + deep N-well / guard rings.

---

## 3. Summary Checklist

| Design Aspect | Planar CMOS | FinFET (`~0.8 V`) |
|---|---|---|
| **Width sizing** | Continuous `W` | Integer `N_fin × NF × M` unit cells |
| **Core stacking** | 3–4 stacked devices common | Keep core to 1–2 stacked devices |
| **Frequency tuning** | Single large analog varactor / `Vctrl` | Coarse MOM cap bank + small fine control |
| **Bias / tail devices** | Arbitrary long `L` | Allowed `L_analog` + large `N_fin` + `2f_0` filter |
| **Layout matching** | Basic symmetry | Strict grid, dummy fins/poly, multi-via `M0`/`M1`, thermal balance |

*(Interactive visual version also included in `vco_finfet_schematics.html`.)*
