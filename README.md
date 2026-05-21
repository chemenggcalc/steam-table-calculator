# IAPWS-IF97 Steam Table Calculator & Thermodynamic Solver

A premium-grade, zero-dependency, and fully interactive **Steam Table Properties Calculator** implemented in a single self-contained deployment. Fully compliant with the international **IAPWS-IF97 industrial standard**, this engineering solver calculates thermodynamic and physical properties of water and steam in real-time, plots state coordinates on dynamic phase diagrams, and generates custom saturation steam tables.

---

## 🚀 Live Interactive Tool
> [!IMPORTANT]
> The full, interactive calculator is hosted online. Access the live tool directly on the website:
> ### 🔗 [Live Steam Table Calculator on ChemEnggCalc](https://chemenggcalc.com/steam-table-calculator-iapws-if97-properties/)

---

## 📖 About the Calculator

This tool is a professional-grade, high-fidelity **Steam Properties Calculator** designed for chemical engineers, mechanical engineers, and plant operators. It acts as a digital replacement for traditional paper-based steam tables, enabling users to input any two independent intensive thermodynamic properties and instantly solve all remaining state parameters with zero rounding or interpolation errors.

### Tech Stack & Libraries Used:
* **Calculation Core:** The standard-compliant **`iapws-if97`** engine, loaded dynamically from jsDelivr CDN (`https://cdn.jsdelivr.net/npm/iapws-if97/+esm`) as an ES Module. It implements all Gibbs and Helmholtz analytical formulations for Regions 1 through 5.
* **Data Visualization:** **Chart.js** via CDN, used to plot real-time thermodynamic state indicators on dynamic Temperature-Entropy ($T$-$s$) and Pressure-Enthalpy ($P$-$h$) diagrams.
* **Layout & Style:** Modern **Vanilla CSS** with responsive glassmorphism modules, flexbox, grid systems, custom animations, transitions, and hover micro-interactions.
* **Markup:** Clean, semantic **HTML5** structure featuring structured grid elements, responsive forms, phase badges, and tables.

---

## 🌟 Key Features

* **8 Intensive Coordinate Solvers:**
  * Pressure & Temperature ($P$-$T$) — *Standard liquid & superheated solver*
  * Pressure & Quality ($P$-$x$) & Temperature & Quality ($T$-$x$) — *Saturated wet steam solver*
  * Pressure & Enthalpy ($P$-$h$) — *Ideal for constant-enthalpy throttle expansions*
  * Pressure & Entropy ($P$-$s$) & Temperature & Entropy ($T$-$s$) — *Ideal for isentropic turbine/compressor designs*
  * Temperature & Enthalpy ($T$-$h$) & Enthalpy & Entropy ($h$-$s$) — *Mollier coordinate inputs*
* **Dynamic Thermodynamic Phase Diagrams:** Powered by Chart.js, the interface automatically maps your exact calculation coordinate on either a **Temperature-Entropy ($T$-$s$)** or **Pressure-Enthalpy ($P$-$h$)** diagram, showing liquid, vapor, and saturation dome boundaries in real-time.
* **Instant Saturation Table Generator:** A dedicated steam table grid exporter. Select either temperature or pressure bases, input ranges and step sizes, and instantly pre-generate or export complete datasets as Excel-ready `.csv` files.
* **Universal Engineering Unit Converter:** Fully customizable output display options for Pressure ($bar$, $MPa$, $kPa$, $psi$, $atm$), Temperature ($^\circ\text{C}$, $^\circ\text{F}$, $\text{K}$), Enthalpy/Energy ($kJ/kg$, $Btu/lb$, $kcal/kg$), and Entropy ($kJ/(kg\cdot K)$, $Btu/(lb\cdot^\circ\text{F})$).
* **Smart Spinners & Keyboard Stepping:** Features precise dynamic scroller increments tailored to each property (specifically `0.01` for vapor quality fractions) to prevent out-of-range jumps.
* **Rapid Exports:** Single-click copy options for copying results directly as beautifully structured Markdown tables or raw JSON datasets.
* **Zero-Dependency Standalone Embedding:** Written entirely in vanilla HTML, custom CSS, and modern ES module Javascript. It requires no compilers or complex packages and is perfectly ready for `<iframe>` embedding or direct CMS integration.

---

## 🔬 Scientific Formulations & Verification

This repository contains a dedicated, highly exhaustive academic and engineering calculations guide. It documents the mathematical formulas, Helmholtz and Gibbs free energy derivatives, triple/critical parameters, and lever-rule equations used under the hood.

📁 **[View the Reference Document: IAPWS-IF97 Calculations and References](iapws_if97_calculations_and_references.md)**

### Benchmark Verification
Calculator results are verified and show a **100% exact match** against official **IAPWS R7-97** validation checkpoints:

| Region / Coordinate | Reference Parameter (IAPWS) | Solver Output | Match |
| :--- | :--- | :--- | :--- |
| **Region 1 (Liquid)** at $3\text{ MPa}, 300\text{ K}$ | $v = 0.00100215\text{ m}^3\text{/kg}$ | $v = 0.00100215\text{ m}^3\text{/kg}$ | **100% Exact** |
| **Region 2 (Vapor)** at $30\text{ MPa}, 700\text{ K}$ | $h = 2631.49\text{ kJ/kg}$ | $h = 2631.49\text{ kJ/kg}$ | **100% Exact** |
| **Region 4 (Saturation)** at $T = 500\text{ K}$ | $P_{sat} = 2.638898\text{ MPa}$ | $P_{sat} = 2.638898\text{ MPa}$ | **100% Exact** |


## 📚 Standard Citations
All thermodynamic properties are calculated in accordance with standards published by the **International Association for the Properties of Water and Steam (IAPWS)**:
1. *IAPWS, Release on the IAPWS Industrial Formulation 1997 for the Thermodynamic Properties of Water and Steam (IAPWS-IF97)*.
2. *IAPWS, Supplementary Release on Backward Equations for the Regions 1, 2, and 5 of the Industrial Formulation IAPWS-IF97*.
3. *IAPWS, Revised Advisory Note No. 3: Thermodynamic Properties on the Saturation Line*.

---

## 📄 License
This project is open-source and released under the [MIT License](LICENSE). 

*Built with passion for the chemical engineering community by [ChemEnggCalc](https://chemenggcalc.com/steam-table-calculator-iapws-if97-properties/).*
