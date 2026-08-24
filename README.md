# ME302 — Closed-Loop Turbomachinery Scale Analysis

## 📌 Project Overview

This project analyzes the experimental testing of a scaled turbomachine component inside a **closed-loop high-pressure flow facility**.

The objective is to determine the **maximum geometric scale** of the model that can be tested while satisfying:

- Target Mach number: **M = 0.5**
- Target Reynolds number: **Re = 3.0 × 10⁶**
- Minimum allowable static pressure: **200 kPa**
- Closed-loop condition: **p₀₅ ≥ p₀₁**

The analysis combines compressible-flow relations, Reynolds-number similarity, mass-flow scaling, pressure losses, duct geometry, and compressor operating characteristics.

---

## 🎯 Objectives

The project aims to:

1. Determine the **maximum model scale**
   \[
   s = \frac{l_{model}}{l_{prototype}}
   \]

2. Calculate the corresponding **inlet stagnation pressure \(p_{01}\)**.

3. Determine the required **compressor operating point**.

4. Verify that the selected operating condition satisfies the facility constraints.

5. Plot the operating point on the **compressor pressure-ratio vs reference mass-flow characteristic**.

The prototype length is **0.2 m**, while the test-section inlet diameter is defined as:

\[
D_4 = 2l_{model}
\]

The facility has a pipe diameter of **0.6 m** and an available duct length of **1.5 m**.

---

## ⚙️ Given Conditions

| Parameter | Value |
|---|---:|
| Prototype length \(l_{prototype}\) | 0.2 m |
| Target Mach number | 0.5 |
| Target Reynolds number | \(3.0\times10^6\) |
| Inlet stagnation temperature \(T_{01}\) | 293 K |
| Specific heat ratio \(\gamma\) | 1.4 |
| Gas constant \(R\) | 287 J/(kg·K) |
| Dynamic viscosity \(\mu\) | \(1.83\times10^{-5}\) Pa·s |
| Pipe diameter \(D_3\) | 0.6 m |
| Available duct length \(L\) | 1.5 m |
| Minimum allowable pressure | 200 kPa |
| Pipe total-pressure loss | 1.5% of \(p_{02}\) |
| Test-section total-pressure loss | 5% of \(p_{04}\) |

These conditions and constraints are specified in the ME302 project statement. 
---

## 🔬 Methodology

The analysis follows the sequence below.

### 1. Mach Number Similarity

At the test-section inlet:

\[
M_4 = 0.5
\]

Using the isentropic relations:

\[
\frac{T_{04}}{T_4}
=
1+\frac{\gamma-1}{2}M_4^2
\]

and

\[
\frac{p_{04}}{p_4}
=
\left(\frac{T_{04}}{T_4}\right)^{\frac{\gamma}{\gamma-1}}
\]

For \(M_4=0.5\):

\[
\frac{T_{04}}{T_4}=1.05
\]

\[
\frac{p_{04}}{p_4}=1.1862
\]

---

### 2. Reynolds Number Matching

The model must satisfy:

\[
Re_4 =
\frac{\rho_4 C_4 l_{model}}{\mu}
=
3.0\times10^6
\]

Since:

\[
l_{model}=s\,l_{prototype}
\]

the required momentum flux becomes inversely proportional to the scale:

\[
\rho_4 C_4 \propto \frac{1}{s}
\]

---

### 3. Mass Flow Calculation

The test-section diameter is:

\[
D_4=2l_{model}=0.4s
\]

Therefore:

\[
A_4=\frac{\pi D_4^2}{4}
=0.04\pi s^2
\]

Combining the Reynolds-number condition with the test-section area gives:

\[
\dot m = 34.495s
\]

where \(\dot m\) is the actual facility mass flow rate.

---

### 4. Compressor Scaling

The compressor characteristic data is provided using reference mass flow and pressure/temperature ratios.

The actual mass flow is related to the reference mass flow through the inlet stagnation pressure:

\[
\dot m =
\dot m_{ref}
\left(\frac{p_{01}}{101325}\right)
\]

Combining this with the Reynolds-number requirement gives a scale equation for every compressor operating point.

The scale is calculated for all available compressor data points, and the operating point producing the largest valid scale is selected.

---

## 📉 Pressure Losses

The pressure loss between stations 2 and 3 is:

\[
p_{03}=0.985p_{02}
\]

The test-section loss is:

\[
p_{05}=0.95p_{04}
\]

The duct between stations 3 and 4 is found to be a **converging nozzle** for the complete range \(0<s\leq1\).

Therefore:

\[
\theta<0
\]

and according to the given project condition:

\[
K=0
\]

Hence:

\[
p_{03}=p_{04}
\]

The final solution confirms that at the optimum scale the duct semi-angle is approximately **−6.553°** and the total-pressure loss coefficient is **K = 0**.

---

## 🏆 Final Results

The analysis gives the following optimum operating condition:

| Parameter | Result |
|---|---:|
| **Maximum scale \(s\)** | **0.6385** |
| Model length | **127.69 mm** |
| Test-section diameter \(D_4\) | **255.38 mm** |
| Duct semi-angle | **−6.553°** |
| Loss coefficient \(K\) | **0** |
| Inlet stagnation pressure \(p_{01}\) | **211.51 kPa** |
| Compressor pressure ratio \(p_{02}/p_{01}\) | **1.2105** |
| Compressor temperature ratio \(T_{02}/T_{01}\) | **1.0685** |
| Reference mass flow \(\dot m_{ref}\) | **10.550 kg/s** |
| Actual mass flow \(\dot m\) | **22.023 kg/s** |

These are the final values reported in the project solution. 
---

## ✅ Constraint Verification

### Minimum Pressure Constraint

At the optimum scale:

\[
p_4 = 212.60\text{ kPa}
\]

Since:

\[
212.60 > 200\text{ kPa}
\]

the structural pressure constraint is satisfied.

### Closed-Loop Constraint

The outlet stagnation pressure is:

\[
p_{05}=239.57\text{ kPa}
\]

while:

\[
p_{01}=211.51\text{ kPa}
\]

Therefore:

\[
p_{05}>p_{01}
\]

and the closed-loop condition is satisfied.

### Mach and Reynolds Number Verification

The final solution verifies:

\[
M_4=0.5
\]

and:

\[
Re_4=3.00\times10^6
\]

confirming that both similarity requirements are satisfied.

---

## 📊 Compressor Operating Point

The selected compressor operating point is located at the **highest available reference mass-flow rate** in the supplied compressor characteristic data:

- \(\dot m_{ref}=10.550\) kg/s
- \(p_{02}/p_{01}=1.2105\)
- \(T_{02}/T_{01}=1.0685\)

The compressor characteristic plot in the report marks this point at the high-flow end of the available characteristic range.

---

## 🔎 Key Finding

The **minimum static pressure constraint is the binding constraint**.

The optimum operating condition gives:

\[
p_4=212.60\text{ kPa}
\]

which is only **12.6 kPa above the 200 kPa limit**.

The loop-closure constraint has considerably more margin, with:

\[
\frac{p_{05}}{p_{01}}\approx1.133
\]

Therefore, increasing the scale beyond approximately **0.6385** would cause the test-section pressure to fall below the allowable limit.

---

## 💡 Practical Considerations

Although **0.6385** is the mathematically maximum feasible scale, the solution notes that operating slightly below this value, around **0.62–0.63**, could provide a more comfortable pressure margin.

The selected operating point is also close to the high-flow boundary of the compressor characteristic, so careful control of the throttle and inlet pressure would be important during an actual experiment.

---

## 🗂️ Project Structure

A typical repository structure is:

```text
ME302-Turbomachinery-Scale-Analysis/
│
├── README.md
├── src/
│   └── <analysis / calculation scripts>
│
├── data/
│   └── <compressor characteristic data>
│
├── results/
│   ├── compressor_characteristic.png
│   └── pressure_vs_scale.png
│
└── report/
    └── ME302_Project_Report.pdf
```

The ME302 project requires the final report along with the MATLAB/Python/Excel files used for the analysis.

---

## 🛠️ Tools & Technologies

- **Python**
- Numerical analysis
- Compressible flow / isentropic relations
- Reynolds-number similarity
- Compressor characteristic analysis
- Data processing
- Matplotlib for visualization

---

## 📚 References

The analysis is based primarily on the ME302 Fluid Mechanics course project specification and the submitted project report.

Additional references used in the report include:

- J. D. Anderson — *Modern Compressible Flow*
- F. M. White — *Fluid Mechanics*
- Dixon & Hall — *Fluid Mechanics and Thermodynamics of Turbomachinery*
- ME302 Fluid Mechanics Lecture Notes, IIT Kanpur

The project report lists these references in its bibliography.

---

## 📌 Conclusion

The maximum feasible geometric scale for testing the turbomachine component is:

\[
\boxed{s=0.6385}
\]

corresponding to a model length of approximately:

\[
\boxed{127.7\text{ mm}}
\]

at an inlet stagnation pressure of:

\[
\boxed{p_{01}=211.51\text{ kPa}}
\]

while maintaining:

\[
\boxed{M_4=0.5,\qquad Re_4=3.0\times10^6}
\]

and satisfying both facility constraints.

The limiting factor is the **200 kPa minimum static-pressure requirement at the test section**, while the closed-loop pressure condition remains comfortably satisfied.