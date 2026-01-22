# RC Slab Designer - Biaxial Flexure, Shear & Detailing (ACI 318-25)

**[English](#) | [繁體中文](./README.zh-TW.md)**

## Overview

**RC Slab Designer** is a comprehensive web-based structural engineering application for the analysis and design of reinforced concrete slabs subjected to biaxial bending, one-way shear, and punching shear according to **ACI 318-25** (American Concrete Institute Building Code). The tool provides real-time finite element analysis, 3D visualization, and automated code compliance checks with interactive design feedback.

## Core Features

### Calculation Engine

* **Finite Element Analysis**: Mindlin plate theory with Q4 elements for accurate biaxial moment and shear distribution
* **Biaxial Flexure Design**: Independent capacity checks for Top/Bottom X/Y reinforcement layers
* **One-Way Shear**: Size effect and reinforcement ratio-dependent concrete shear strength
* **Punching Shear**: Critical perimeter analysis with unbalanced moment transfer (γ<sub>v</sub>)
* **Deflection Analysis**: Long-term deflection with cracked section stiffness (Bischoff method)
* **Development Length**: Automatic calculation with top bar, epoxy coating, and size effect factors
* **Seismic Detailing**: Integrity reinforcement checks for Special Moment Frame systems

### User Interface

* **Dual Language Support**: Instant toggling between English and Traditional Chinese (繁體中文)
* **Real-time Visualization**: 
  - 3D reinforcement model with hooks and cutoffs (Field View)
  - Live FEA contour diagrams (Moment Mux, Muy, Shear Vu)
  - Interactive boundary condition editor
* **Batch Design Mode**: Spreadsheet-style interface for multiple slab analysis
  - Frozen headers and columns for easy navigation
  - Live calculation updates per row
  - Visual boundary condition toggles (Continuous/Discontinuous edges)
* **Cloud Synchronization**: Firebase-powered user authentication and project storage
* **PDF Report Generation**: Professional calculation summary via native browser printing
* **Dark Mode**: High-contrast interface for low-light environments

### Advanced Features

* **Automatic Corner Reinforcement**: Detection and verification for exterior panels (ACI 8.7.3)
* **Crack Control Spacing**: Service load stress-based maximum spacing limits
* **Minimum Thickness Check**: Deflection-based h<sub>min</sub> with panel type factors
* **Custom Boundary Conditions**: Per-edge toggle for continuous vs discontinuous supports
* **Effective Stiffness Display**: Gross and effective moment of inertia (I<sub>g</sub>, I<sub>e</sub>)

---

## Design Code Compliance

### ACI 318-25 Alignment

| Component | Description | Code Section |
| --- | --- | --- |
| **Flexure** | Biaxial Strength | Sec 22.3 (Strength) |
| **Min Reinforcement** | Temperature & Shrinkage | Sec 8.6.1 |
| **Development Length** | Straight Bar Anchorage | Sec 25.4.2 |
| **One-Way Shear** | Concrete Shear Strength | Sec 22.5.5 (Size Effect λ<sub>s</sub>) |
| **Punching Shear** | Two-Way Shear | Sec 22.6.5 |
| **Deflection** | Long-Term Serviceability | Sec 24.2.4 |
| **Thickness Limits** | Minimum h | Table 8.3.1.1 |
| **Detailing** | Bar Placement & Spacing | Sec 8.7.2, 8.7.4 |
| **Seismic Integrity** | Progressive Collapse Prevention | Sec 18.14.5 |
| **Corner Reinforcement** | Exterior Slab Panels | Sec 8.7.3 |

---

## Calculation Methods

### 1. Finite Element Analysis (FEA)

The slab is modeled using **Mindlin-Reissner plate theory** with **Q4 (4-node quadrilateral) elements**. Each node has 3 degrees of freedom: vertical displacement (*w*), rotation about x (*θ*<sub>x</sub>), and rotation about y (*θ*<sub>y</sub>).

#### Element Formulation

**Bending Stiffness Matrix (Full Integration 2×2 Gauss):**

$$\mathbf{K}_b = \int_\Omega \mathbf{B}_b^T \mathbf{D}_b \mathbf{B}_b \, dA$$

where:
- **D**<sub>b</sub> = Bending constitutive matrix (3×3):

$$\mathbf{D}_b = \frac{Eh^3}{12(1-\nu^2)} \begin{bmatrix} 1 & \nu & 0 \\ \nu & 1 & 0 \\ 0 & 0 & \frac{1-\nu}{2} \end{bmatrix}$$

- **B**<sub>b</sub> = Curvature-displacement matrix

**Shear Stiffness Matrix (Reduced Integration 1×1 Gauss):**

$$\mathbf{K}_s = \int_\Omega \mathbf{B}_s^T \mathbf{D}_s \mathbf{B}_s \, dA$$

where:
- **D**<sub>s</sub> = Shear constitutive matrix (2×2 diagonal):

$$\mathbf{D}_s = \kappa G h \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}$$

with:
- κ = 5/6 (shear correction factor)
- *G* = *E* / [2(1+ν)] (shear modulus)
- *h* = slab thickness (m)

#### Applied Loads

**Factored Load (LRFD):**

$$q_u = 1.2(D + D_{sw}) + 1.6L$$

where:
- *D* = dead load (tf/m²)
- *D*<sub>sw</sub> = self-weight = ρ<sub>c</sub>·*h* (tf/m²)
- ρ<sub>c</sub> = 2.4 tf/m³ (normal weight) or 2.0 tf/m³ (lightweight)
- *L* = live load (tf/m²)

#### Boundary Conditions

| Edge Type | DOF Constraints | Implementation |
| --- | --- | --- |
| **Continuous** | *w* = 0, *θ*<sub>x</sub> = 0, *θ*<sub>y</sub> = 0 | Fixed rotation (moment transfer) |
| **Discontinuous** | *w* = 0 | Simple support (pinned) |

#### Solver

**Preconditioned Conjugate Gradient (PCG):**

$$\mathbf{K} \mathbf{u} = \mathbf{f}$$

with diagonal preconditioner:

$$\mathbf{M}^{-1} = \text{diag}(\mathbf{K})^{-1}$$

Convergence tolerance: ||**r**|| < 10<sup>-5</sup>

#### Stress Recovery

**Moments (at element center):**

$$M_x = D \left( \frac{\partial \theta_y}{\partial x} - \nu \frac{\partial \theta_x}{\partial y} \right)$$

$$M_y = D \left( \frac{\partial \theta_x}{\partial y} - \nu \frac{\partial \theta_y}{\partial x} \right)$$

$$M_{xy} = D \frac{(1-\nu)}{2} \left( \frac{\partial \theta_y}{\partial y} - \frac{\partial \theta_x}{\partial x} \right)$$

**Shear Forces (gradient method):**

$$V_x = \frac{\partial M_x}{\partial x} + \frac{\partial M_{xy}}{\partial y}$$

$$V_y = \frac{\partial M_y}{\partial y} + \frac{\partial M_{xy}}{\partial x}$$

**Resultant Shear (critical at d from support):**

$$V_u = \sqrt{V_x^2 + V_y^2}$$

evaluated at distance *d* - 3 cm from support face.

---

### 2. Flexural Capacity (ϕM<sub>n</sub>)

For each reinforcement layer (Top X, Top Y, Bot X, Bot Y):

#### Effective Depth (*d*):

**Outer Layer:**

$$d = h - c_c - \frac{d_b}{2}$$

**Inner Layer:**

$$d = h - c_c - d_{b,\text{outer}} - \frac{d_b}{2}$$

where:
- *h* = slab thickness (cm)
- *c*<sub>c</sub> = clear cover (cm)
- *d*<sub>b</sub> = bar diameter (cm)

#### Provided Steel Area:

$$A_{s,\text{prov}} = \frac{A_b \times 100}{s}$$

where:
- *A*<sub>b</sub> = bar area (cm²)
- *s* = spacing (cm)
- Result in cm²/m

#### Required Steel (Flexure):

$$A_{s,\text{flex}} = \frac{M_u \times 100000}{0.9 f_y (0.9d)}$$

#### Required Steel (Minimum):

$$A_{s,\min} = 0.0018 b h = 0.18h \text{ cm}^2/\text{m}$$

for *f*<sub>y</sub> = 4200 kgf/cm² (Grade 60). Scale for other grades:

$$A_{s,\min} = \frac{0.18 \times 4200}{f_y} h$$

#### Governing Required Steel:

$$A_{s,\text{req}} = \max(A_{s,\text{flex}}, A_{s,\min})$$

#### Nominal Capacity (Simplified):

Using Whitney stress block:

$$a = \frac{A_s f_y}{0.85 f'_c b}$$

$$c = \frac{a}{\beta_1}$$

where β₁:
- *f'*<sub>c</sub> ≤ 280 kgf/cm²: β₁ = 0.85
- *f'*<sub>c</sub> > 280 kgf/cm²: β₁ = max(0.65, 0.85 - 0.05(*f'*<sub>c</sub> - 280)/70)

**Moment Capacity:**

$$M_n = A_s f_y \left(d - \frac{a}{2}\right) \times 10^{-5} \text{ tf-m}$$

#### Strength Reduction Factor (ϕ):

**Net Tensile Strain:**

$$\varepsilon_t = 0.003 \frac{d - c}{c}$$

| Condition | ε<sub>t</sub> | ϕ |
| --- | --- | --- |
| Compression-Controlled | ε<sub>t</sub> ≤ ε<sub>y</sub> | 0.65 |
| Transition | ε<sub>y</sub> < ε<sub>t</sub> < 0.005 | Linear |
| Tension-Controlled | ε<sub>t</sub> ≥ 0.005 | 0.90 |

**Transition Zone:**

$$\phi = 0.65 + 0.25 \frac{\varepsilon_t - \varepsilon_y}{0.005 - \varepsilon_y}$$

where ε<sub>y</sub> = *f*<sub>y</sub> / *E*<sub>s</sub> = *f*<sub>y</sub> / 2,040,000

**Design Capacity:**

$$\phi M_n = \phi \times M_n$$

**Demand-to-Capacity Ratio:**

$$\text{D/C} = \frac{M_u}{\phi M_n}$$

**Check:** D/C ≤ 1.0

---

### 3. Development Length (*L*<sub>d</sub>)

Per ACI 318-25 Sec 25.4.2.2 (Table):

$$L_d = \frac{f_y \psi_t \psi_e \psi_s}{C_1 \lambda \sqrt{f'_c}} d_b$$

where:

| Factor | Description | Value |
| --- | --- | --- |
| ψ<sub>t</sub> | Top bar factor | 1.3 if *h* > 30 cm, else 1.0 |
| ψ<sub>e</sub> | Epoxy coating factor | 1.5 if epoxy, else 1.0 |
| ψ<sub>s</sub> | Size factor | 0.8 for D19 and smaller, 1.0 for D22+ |
| λ | Concrete type | 1.0 (normal), 0.75 (lightweight) |
| *C*<sub>1</sub> | Case factor | 6.6 (D19-), 5.3 (D22+) |

**Product Limit:**

$$\psi_t \times \psi_e \leq 1.7$$

**Absolute Minimum:**

$$L_d \geq 30 \text{ cm}$$

---

### 4. One-Way Shear Strength

#### Concrete Shear Capacity (*V*<sub>c</sub>):

**Size Effect Factor (λ<sub>s</sub>):**

$$\lambda_s = \sqrt{\frac{2}{1 + d/25}} \leq 1.0$$

where *d* = effective depth (cm)

**Reinforcement Ratio:**

$$\rho_w = \min\left(\frac{A_{s,x}}{bd}, \frac{A_{s,y}}{bd}\right)$$

capped at ρ<sub>w</sub> ≤ 0.025

**Concrete Contribution:**

$$V_c = 2.1 \lambda \lambda_s \rho_w^{1/3} \sqrt{f'_c} \times \frac{bd}{1000}$$

where:
- *b* = 100 cm (per meter width)
- *d* = effective depth (cm)
- Result in **tf**

#### Design Shear Strength:

$$\phi V_c = 0.75 V_c$$

**Check:**

$$V_u \leq \phi V_c$$

**Note:** If *V*<sub>u</sub> > ϕ*V*<sub>c</sub>, shear reinforcement (stirrups) required but not common in slabs.

---

### 5. Punching Shear (Two-Way)

Applied only when slab is part of **Seismic Force Resisting System (SFRS)**.

#### Critical Perimeter (*b*<sub>o</sub>):

Located at *d*/2 from column face:

| Column Location | α | *b*<sub>o</sub> Formula |
| --- | --- | --- |
| **Interior** | 40 | 2(*c*₁ + *d*) + 2(*c*₂ + *d*) |
| **Edge** | 30 | 2(*c*₁ + *d*/2) + (*c*₂ + *d*) |
| **Corner** | 20 | (*c*₁ + *d*/2) + (*c*₂ + *d*/2) |

where:
- *c*₁, *c*₂ = column dimensions (cm)
- *d* = average effective depth (cm)

#### Concrete Stress Capacity (*v*<sub>n</sub>):

**Governing (minimum of three):**

$$v_{n1} = 1.06 \lambda \lambda_s \sqrt{f'_c}$$

$$v_{n2} = 0.53 \left(1 + \frac{2}{\beta}\right) \lambda \lambda_s \sqrt{f'_c}$$

$$v_{n3} = 0.27 \left(\frac{\alpha_s d}{b_o} + 2\right) \lambda \lambda_s \sqrt{f'_c}$$

where:
- β = (*c*<sub>long</sub> / *c*<sub>short</sub>) ≥ 1.0 (column aspect ratio)
- α<sub>s</sub> = 40 (interior), 30 (edge), 20 (corner)

**Design Capacity:**

$$\phi v_n = 0.75 v_n \text{ (kgf/cm}^2\text{)}$$

#### Applied Stress (*v*<sub>u</sub>):

**Direct Shear Contribution:**

$$v_v = \frac{V_u \times 1000}{b_o d}$$

**Unbalanced Moment Transfer (γ<sub>v</sub>):**

For biaxial moments, use resultant:

$$M_{u,\text{res}} = \sqrt{M_{ux,\text{unb}}^2 + M_{uy,\text{unb}}^2}$$

**Polar Moment of Inertia (*J*<sub>c</sub>):**

Interior Column:

$$J_c = \frac{d(c_1 + d)^3}{6} + \frac{(c_1 + d)d^3}{6} + \frac{d(c_2 + d)(c_1 + d)^2}{2}$$

**Fraction Transferred by Shear:**

$$\gamma_v = 1 - \frac{1}{1 + \frac{2}{3}\sqrt{\frac{c_1 + d}{c_2 + d}}}$$

**Moment-Induced Stress:**

$$v_m = \frac{\gamma_v M_{u,\text{res}} \times 100000 \times c_{AB}}{J_c}$$

where *c*<sub>AB</sub> = distance from centroid to critical section edge

**Total Applied Stress:**

$$v_u = v_v + v_m$$

**Demand-to-Capacity:**

$$\text{D/C} = \frac{v_u}{\phi v_n}$$

**Check:** D/C ≤ 1.0

---

### 6. Deflection (Long-Term)

#### Elastic Deflection (from FEA):

The FEM solver outputs displacement *w* in meters at service load:

$$q_{\text{service}} = D + L + D_{sw}$$

Scaling factor:

$$\alpha = \frac{q_{\text{service}}}{q_u}$$

Service deflection:

$$\Delta_{\text{elastic}} = \Delta_{\text{FEM}} \times \alpha$$

#### Cracked Section Adjustment:

ACI 318-25 permits using reduced stiffness for deflection:

$$I_e = 0.25 I_g$$

where:

$$I_g = \frac{100 \times h^3}{12} \text{ cm}^4/\text{m}$$

**Effective Deflection:**

$$\Delta_{\text{cracked}} = \frac{\Delta_{\text{elastic}}}{0.25}$$

#### Long-Term Multiplier (λ<sub>Δ</sub>):

For 5 years sustained load (Table 24.2.4.1.3):

$$\lambda_\Delta = 2.0$$

**Total Long-Term Deflection:**

$$\Delta_{LT} = \Delta_{\text{cracked}} (1 + \lambda_\Delta)$$

#### Limit (L/240):

$$\Delta_{\text{limit}} = \frac{\min(L_x, L_y) \times 100}{240}$$

**Check:**

$$\Delta_{LT} \leq \Delta_{\text{limit}}$$

---

### 7. Minimum Thickness (*h*<sub>min</sub>)

From ACI 318-25 Table 8.3.1.1:

$$h_{\min} = \frac{L_n (0.8 + f_y/14000)}{k \times m}$$

where:

| Panel Type | *k* | Modifier *m* |
| --- | --- | --- |
| Interior | 33 | 1.0 (normal concrete) |
| Exterior (w/ beam) | 30 | max(0.75, 1.65 - 0.0003*w*<sub>c</sub>) if *w*<sub>c</sub> < 1840 kg/m³ |
| Exterior (no beam) | 30 | 1.0 |
| Cantilever | 10 | 1.0 |

**Absolute Minimum:**

$$h \geq \max(h_{\min}, 12.5 \text{ cm})$$

**Note:** If *h* < *h*<sub>min</sub>, deflection calculation becomes mandatory.

---

### 8. Detailing Requirements

#### Maximum Spacing:

$$s_{\max} = \min(2h, 45 \text{ cm})$$

#### Crack Control Spacing (Sec 24.3.2):

Service stress:

$$f_s = \frac{2}{3} f_y$$

Maximum spacing:

$$s_{\text{crack}} = \min\left(38\frac{2800}{f_s} - 2.5c_c, \, 30\frac{2800}{f_s}\right)$$

where *c*<sub>c</sub> = clear cover (cm)

#### Bar Cutoff & Extension (Sec 8.7.4):

**Top Bars (Negative Moment):**

Extend 0.30*L*<sub>n</sub> from face of support

**Bottom Bars (Positive Moment):**

Minimum embedment into support ≥ max(15 cm, *h*)

---

### 9. Seismic Integrity Reinforcement (Sec 18.14.5)

For slabs in **Special Moment Frames**, at least **two continuous bottom bars** in each direction must pass through the column core.

#### Required Spacing:

$$s_{\text{req}} \leq \frac{c}{2}$$

where *c* = column dimension perpendicular to bars

#### Governing Spacing (per direction):

$$s_{\text{gov}} = \max(s_{\text{top}}, s_{\text{bot}})$$

**Check (per direction):**

$$s_{\text{gov}} \leq s_{\text{req}}$$

**Estimate bars through core:**

$$N_{\text{bars}} \approx \frac{c}{s_{\text{gov}}}$$

Must have *N*<sub>bars</sub> ≥ 2 in both X and Y directions.

---

### 10. Corner Reinforcement (Sec 8.7.3)

For **exterior slab panels** with edges **discontinuous** (not continuous over supports):

#### Required Zone (*L*<sub>corner</sub>):

$$L_{\text{corner}} = \frac{\max(L_x, L_y)}{5}$$

#### Required Reinforcement (Top & Bottom):

Must resist maximum positive moment:

$$M_{\text{corner}} = \max(M_{ux,\text{pos}}, M_{uy,\text{pos}})$$

**Required Area:**

$$A_{s,\text{corner}} = \frac{M_{\text{corner}} \times 100000}{0.9 f_y (0.9d)}$$

**Check:**

Both top and bottom mesh (minimum of X and Y) must satisfy:

$$A_{s,\text{prov}} \geq A_{s,\text{corner}}$$

in the corner zone extending *L*<sub>corner</sub> from each discontinuous edge.

---

## Batch Design Mode

### Features

* **Spreadsheet Interface**: Frozen row/column headers for easy navigation
* **Live Updates**: Each row independently calculates D/C ratios
* **Visual Boundary Editor**: Click edges to toggle Continuous (////) vs Discontinuous (—)
* **Dynamic Columns**: Punching parameters appear only when seismic is enabled
* **Duplicate/Delete**: Quick row management tools
* **Print Optimized**: Compact table format with status colors preserved

### Workflow

1. **Add Row**: Creates new slab with default parameters
2. **Edit Inputs**: Click cell to modify geometry, material, loads, or rebar
3. **Toggle Boundary**: Click mini-visualizer edges to set support conditions
4. **Review Status**: Color-coded Pass/Fail indicators for As, Flexure, Shear, Punching
5. **Activate Row**: Click row to load into main 3D view for detailed inspection
6. **Print Sheet**: Generate compact summary table for all slabs

---

## Material Limits & Warnings

### Concrete & Steel

* **Concrete (*f'*<sub>c</sub>):** Min 140 kgf/cm²
* **Steel (*f*<sub>y</sub>):** Min 2800 kgf/cm²

### Geometric Checks

#### Rebar Spacing:

$$s \leq \min(2h, 45 \text{ cm})$$

#### Cover (Table 20.5.1.3.1):

Minimum clear cover = 2.0 cm (interior slabs, #36 and smaller)

#### Ductility (Strain Check):

Tension-controlled requirement:

$$\varepsilon_t \geq 0.005$$

If ε<sub>t</sub> < 0.004, warning: "Compression Controlled"

---

## Technology Stack

* **Frontend:** HTML5, Tailwind CSS, JavaScript (ES6+)
* **Visualization:** Three.js r128 (WebGL 3D)
* **Backend:** Firebase 9.22.0 (Authentication + Firestore)
* **Icons:** Font Awesome 6.4.0
* **FEM Solver:** Custom Q4 Mindlin plate implementation (PCG solver)
* **Chart:** Chart.js (optional, for future features)

---

## Units Convention

| Parameter | Unit | Description |
| --- | --- | --- |
| **Force (*V*, *P*)** | tf | Ton-force (Metric Ton, 1 tf = 1000 kgf) |
| **Moment (*M*)** | tf-m | Ton-force meter |
| **Length** | m / cm | Span (m), Thickness/Cover (cm) |
| **Stress** | kgf/cm² | Concrete/Steel Strength |
| **Load** | tf/m² | Distributed Load |
| **Area** | cm²/m | Reinforcement per meter width |

---

## Safety Notes

⚠️ **Critical Considerations:**

1. **Professional Review Required**: All calculations must be verified by licensed professional engineers.
2. **Local Code Compliance**: While based on ACI 318-25, users must verify applicability to local jurisdiction (Taiwan uses modified ACI provisions).
3. **FEM Mesh Sensitivity**: Default mesh is 25cm elements; increase resolution for irregular geometries.
4. **Boundary Idealization**: Continuous/Discontinuous assumptions must match actual support details.
5. **Punching Shear**: Only checked for seismic slabs; gravity-only slabs may still require verification.
6. **Corner Reinforcement**: Auto-detection assumes exterior panels; verify applicability.
7. **Load Combinations**: User must input correct factored loads (tool uses LRFD 1.2D+1.6L for self-weight).

---

## Browser Compatibility

* Chrome/Edge (v90+)
* Firefox (v88+)
* Safari (v14+)
* Mobile: iOS Safari, Chrome Mobile (Touch controls enabled for 3D view)

---

## References

* **ACI 318-25**: Building Code Requirements for Structural Concrete
* **Taiwan Building Code 112**: Concrete Design Specifications (adapted from ACI 318)
* **ACI 318R-19**: Commentary on Building Code Requirements
* **Mindlin Plate Theory**: "Influence of Rotatory Inertia and Shear on Flexural Motions of Isotropic, Elastic Plates" (R.D. Mindlin, 1951)

---

## Report Generation

### Included Sections

1. **Geometry & Materials**: Slab dimensions, concrete type, rebar layout
2. **Loads & Analysis Envelope**: Dead/live loads, FEA moment/shear results
3. **Flexural Design**: Layer-by-layer capacity table with D/C ratios
4. **Serviceability & Shear**: Deflection, one-way shear, spacing checks
5. **Punching Shear Check**: Critical perimeter, unbalanced moment transfer (if seismic)
6. **Seismic Integrity**: Bottom bar continuity verification (if seismic)

### Print Features

* **3D Snapshot**: Captures current view (rebar/FEA diagram)
* **Color-Coded Status**: Pass/Fail indicators with background shading
* **Equations Included**: Key formulas displayed for transparency
* **Batch Print**: Optimized table format for all slabs in one sheet

---

## Support

**Email:** gacchuguts@gmail.com

---

**Disclaimer**: This software is provided as a calculation aid for professional engineers. The user assumes all responsibility for the accuracy and appropriateness of input data and the interpretation of results. Always verify calculations independently and ensure compliance with applicable building codes and standards. The finite element analysis is a simplified elastic model and may not capture all structural behaviors (e.g., cracking, time-dependent effects, construction sequences). Punching shear checks assume critical sections are valid; users must verify column locations relative to slab edges.