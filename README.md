# 1 MW Parabolic Trough Solar Thermal Power Plant (CSP) — Design & CAD Showcase

> Individual undergraduate course project (MCE 320, Ankara Yıldırım Beyazıt University, Spring 2026).

Thermodynamic cycle modelling, 1D receiver heat-loss analysis, parametric SolidWorks 3D mechanical design, and site techno-economic comparison for a **1 MW net electrical** parabolic trough concentrated solar power (CSP) pilot plant in **Karapınar, Konya (Türkiye)**.

![Pilot Field Isometric Assembly](images/01_field_assembly_isometric.png)

---

## 1. Engineering Scope & Design Summary

The study sizes a modular 1 MW pilot collector field and subcritical steam Rankine power block operating with **Therminol VP-1** heat-transfer fluid (`293 °C → 390 °C`) under Karapınar Energy Industry Zone (YEKA) solar conditions (`DNI = 800 W/m²` design point; `~2,100 kWh/m²/yr` annual resource).

| Subsystem / Metric | Design Value | Basis / Correlation |
| :--- | :--- | :--- |
| **Collector Field Aperture** | `10,500 m²` (148 modules, 4 parallel loops) | `12.0 m × 6.0 m` module, `f = 1,710 mm`, `CR = 27.3` |
| **Gross Solar Input (`Q_solar`)** | `8,400 kW` | `800 W/m² × 10,500 m²` |
| **Optical Efficiency (`η_opt`)** | `81.3%` (`6,831 kW` absorbed) | `ρ = 0.935`, `τ = 0.950`, `α = 0.960`, `γ = 0.950` (Schott PTR-70) |
| **Receiver Thermal Losses** | `584 kW` (`481 kW` rad + `95 kW` conv + `8 kW` cond) | Forristall 1D HCE model, Stefan-Boltzmann, Churchill-Bernstein |
| **Useful Heat to HTF (`Q_useful`)** | `6,247 kW` (**`74.4%` field thermal efficiency**) | Therminol VP-1 (`30.0 kg/s` total, `Re = 68,900`, Gnielinski) |
| **Steam Generator (`η_HX = 0.97`)** | `6,069 kW` (`LMTD = 85.4 °C`, `A ≈ 163 m²`) | Counter-flow shell-and-tube (`35 °C → 375 °C` at `100 bar`) |
| **Rankine Cycle Gross Output** | `1,912 kW` shaft / `1,855 kW` generator | `100 bar, 375 °C → 0.10 bar` (`η_T = 0.85`, `ṁ_steam = 2.09 kg/s`) |
| **Net Electrical Output (`W_net`)** | **`1,009 kW` (~1.01 MW)** | After `846 kW` total parasitic loads (HTF/feed pumps, cooling, tracking) |
| **Overall Solar-to-Electric (`η_sys`)** | **`12.01%`** | Pilot scale without multistage feedwater heating |

---

## 2. Mechanical Design & Parametric CAD (`SolidWorks`)

* **Parabolic Collector Module (`12,000 mm × 6,000 mm`, `f = 1,710 mm`):** Silvered borosilicate mirror panels supported by laser-cut structural steel (`S275`) parabolic ribs, longitudinal torsion-box purlins, central torque tube, and low-shading V-struts holding the evacuated `Ø70 mm / Ø115 mm` HCE receiver tube along the focal line.
* **Tapered A-Frame Support Pylons (`H = 3,500 mm`):** Wide `1,300 mm` base plate (`150 mm` footing) tapering to a `Ø460 mm` (`Ø400 mm` bore) single-axis tracking pivot housing, spaced `6 m` apart with `18 m` inter-row pitch (preventing mutual shading above `20°` solar elevation).

| Single Collector Module (`12 m × 6 m`) | Underside Torsion-Box Rib Structure |
| :---: | :---: |
| ![Single Module](images/02_single_module_top.png) | ![Rib Structure](images/03_torsion_box_ribs_underside.png) |

| A-Frame Support Pylon (Isometric) | A-Frame Pylon Key Dimensions (`mm`) |
| :---: | :---: |
| ![Pylon Isometric](images/05_a_frame_pylon_isometric.png) | ![Pylon Dimensions](images/06_a_frame_pylon_dimensions.png) |

---

## 3. Site Techno-Economic Comparison (Karapınar vs. Seville Reference)

| Metric | Karapınar, Konya (TR) | Seville (ES — Reference) |
| :--- | :--- | :--- |
| **Annual DNI Resource** | `~2,100 kWh/m²/yr` | `~2,100 kWh/m²/yr` |
| **Estimated Total CAPEX (1 MW Pilot)** | `USD 3.5M – 4.5M` | `USD 5.5M – 6.5M` |
| **Estimated Annual OPEX** | `USD 91k – 147k / yr` | `USD 160k – 250k / yr` |
| **Annual Generation (No TES)** | `2.39 – 4.63 GWh / yr` | `2.39 – 4.63 GWh / yr` |

---

> *This repository serves as an engineering design showcase. Parametric SolidWorks part/assembly files and full calculation sheets are kept private and available for walkthrough upon request.*
