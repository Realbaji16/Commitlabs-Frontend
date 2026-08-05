# CEG 547: Groundwater Hydrology — Complete Exam Solutions

**Course:** CEG 547 / CEG 504 Groundwater Hydrology  
**Source material:** Longe, E.O. — *CEG 547 Lecture Notes / Worked Examples / Practice Questions*  
**Programme:** B.Sc. Civil & Environmental Engineering, University of Lagos  

---

## QUESTION ONE

### (a) Distinguish between the following terms (10 marks)

#### (i) Aquifer and Aquitard

| Feature | Aquifer | Aquitard |
|--------|---------|----------|
| Definition | A geologic formation that contains sufficient permeable material to permit **storage and transmission** of water under ordinary field conditions | A geologic formation of **poorly permeable (semipervious)** material that permits storage but **obstructs** groundwater movement and does not yield water freely to wells |
| Yield to wells | Yields appreciable quantities of water | Does not yield freely; may transmit appreciable water **to or from adjacent aquifers** |
| Example | Unconsolidated sands and gravels | Sandy clay |

An aquifer is also called a groundwater reservoir or water-bearing formation. It may be overlain or underlain by a confining bed of relatively impervious material.

#### (ii) Vadose water and Pellicular water

| Feature | Vadose water | Pellicular water |
|--------|--------------|------------------|
| Location | Occurs in the **zone of aeration** (above the water table), where interstices are partly filled with water and partly with air | Non-moving vadose water held mainly in the **intermediate zone** |
| Nature | General name for shallow water in the unsaturated zone | Water held by **molecular and surface-tension forces** as hygroscopic and capillary films |
| Mobility | Includes gravitational water that can drain downward after rainfall/irrigation | Essentially **non-moving**; temporarily may contain excess water that later drains as gravitational water |

The zone of aeration (containing vadose water) is subdivided into: soil-water zone, intermediate zone, and capillary zone. Pellicular water is characteristic of the intermediate zone.

#### (iii) Specific yield and Specific retention

**Porosity** \(n\) of a rock/soil is the ratio of volume of interstices \(V_i\) to total volume \(V\):

\[
n = 100 \times \frac{V_i}{V}\ (\%)
\]

**Specific yield (\(S_y\))** — ratio of the volume of water that, after saturation, can be **drained by gravity** to the bulk volume of the material:

\[
S_y = 100 \times \frac{W_y}{V}\ (\%)
\]

High specific yield requires the material to be porous **and** highly permeable. Coarse-grained materials release substantial water and serve as aquifers; fine-grained materials yield little.

**Specific retention (\(S_r\))** — ratio of the volume of water retained after saturation **against gravity** (held by molecular and surface-tension forces) to the bulk volume:

\[
S_r = 100 \times \frac{W_r}{V}\ (\%)
\]

**Relationship:**

\[
n = S_y + S_r
\]

#### (iv) Permeability and Intrinsic permeability

**Coefficient of permeability \(K\)** (hydraulic conductivity) measures the rate at which fluid passes through a porous medium and depends on **both medium and fluid** (density, viscosity/temperature):

\[
v = KI = -K\frac{dh}{dl}
\]

where \(v\) is the apparent (Darcy) velocity.

**Intrinsic (specific) permeability \(k\)** is a property of the **medium only**:

\[
k = c\,d^2
\]

where \(c\) is a shape factor related to porosity, grain-size distribution, sphericity and roundness, and \(d\) is a characteristic grain diameter.

Dimensions of \(k\) are \(L^2\) (e.g. cm²). Because these values are very small, the practical unit **Darcy** is used:

\[
1\ \text{Darcy} = 0.987 \times 10^{-8}\ \text{cm}^2
\]

#### (v) Aquifuge and Aquiclude

| Feature | Aquifuge | Aquiclude |
|--------|----------|-----------|
| Definition | Relatively impermeable formation that **neither contains nor transmits** water | Relatively impermeable formation that **permits storage** of water but **cannot transmit** it in sufficient quantity |
| Yield | No water storage or transmission | Contains saturated water but does **not yield** appreciable quantities to wells |
| Example | Solid granite | Clay |

---

### (b) Vertical distribution of groundwater (with diagram) (10 marks)

Subsurface water is divided into two main zones:

```
  Ground surface
  ─────────────────────────────
  │ SOIL-WATER ZONE          │  ← root zone; gravitational,
  │ (part of Zone of         │     capillary & hygroscopic water
  │  Aeration)               │
  ├──────────────────────────┤
  │ INTERMEDIATE ZONE        │  ← pellicular (non-moving) vadose
  │                          │     water; thickness 0 to >100 m
  ├──────────────────────────┤
  │ CAPILLARY ZONE           │  ← capillary rise above water table
  ═══════════════════════════   ← WATER TABLE (P = atmospheric)
  │                          │
  │ ZONE OF SATURATION       │  ← all interstices filled with
  │ (GROUNDWATER)            │     water under hydrostatic pressure
  │                          │
  ├──────────────────────────┤
  │ IMPERMEABLE BEDROCK      │
  └──────────────────────────┘
```

**1. Zone of Aeration (Vadose zone)**  
Interstices partly occupied by water and partly by air. Water here is **vadose water**. Subdivided into:

- **Soil-water zone:** From ground surface to major root zone. Saturated briefly after rain/irrigation; excess drains as **gravitational water**. Remaining water held by surface tension is **capillary water**; extreme drying leaves **hygroscopic water** films.
- **Intermediate zone:** From base of soil-water zone to top of capillary zone. Contains mainly **pellicular water**. Thickness varies from zero (high water table) to more than 100 m.
- **Capillary zone:** From water table up to limit of capillary rise. Pores act like capillary tubes; nearly all pores just above the water table contain capillary water.

**2. Zone of Saturation**  
All interstices filled with water under hydrostatic pressure. Bounded above by the **water table** (or an impermeable stratum) and below by impermeable strata/bedrock. Water here is **groundwater**. At the water table, pressure equals atmospheric pressure. When the saturation zone is capped by an impermeable stratum, water is under pressure (confined/artesian conditions) and there is no free water table.

A formation within the zone of saturation that yields usable quantities of groundwater is an **aquifer**.

---

## QUESTION TWO

### (a) Define porosity and state factors affecting porosity of rocks (7 marks)

**Definition:**  
Porosity \(n\) of a rock or soil is the ratio of the volume of interstices to the total volume of the material, usually expressed as a percentage:

\[
n = 100 \times \frac{V_i}{V}
\]

Soil porosities typically range from about **20%** (graded sand) to about **65%** (very heavy clays).

**Factors affecting porosity:**

1. **Fineness of the material** — porosity increases with finer particles.  
2. **Sharpness / angularity of particles** — sharper particles pack less tightly → higher porosity.  
3. **Uniformity of particle size** — porosity is greatest when all particles are of **uniform size**.  
4. **Grading / sorting** — well-graded materials have lower porosity because smaller particles fill voids between larger ones.  
5. **Compaction and cementation** — reduce pore volume.  
6. **Shape and arrangement of grains** (packing).  
7. **Presence of secondary openings** (fractures, solution channels) in rocks.

---

### (b) Five assumptions before deriving the radial flow equation for a confined aquifer (5 marks)

From the notes (Module 10 — Steady Radial Flow to a Well / Thiem equation):

1. The aquifer is **homogeneous and isotropic**.  
2. The aquifer is of **uniform thickness**.  
3. The aquifer is of **infinite areal extent**.  
4. The well **fully penetrates** the entire aquifer (complete penetration).  
5. The **piezometric surface is initially horizontal** (before pumping).  

Additional related assumptions used in the derivation:

- Flow is **steady** (no change with time).  
- Flow is **horizontal** everywhere (Dupuit assumptions).  
- Flow is **laminar** so Darcy’s law applies.  
- The well diameter is small compared with the radius of influence.

---

### (c) Well discharge calculation — confined aquifer (8 marks)

**Given:**

| Parameter | Value |
|-----------|-------|
| Aquifer thickness \(b\) | \(1000\ \text{cm} = 10\ \text{m}\) |
| Coefficient of permeability \(k\) | \(0.004\ \text{m/s}\) |
| Well radius \(r_w\) | \(100\ \text{mm} = 0.1\ \text{m}\) |
| Drawdown at well face \(s\) | \(4\ \text{m}\) |
| Radius of influence \(R\) | \(300\ \text{m}\) |

**Governing equation (Thiem / equilibrium equation for confined aquifer):**

\[
Q = \frac{2.72\,k\,b\,s}{\log_{10}(R/r)}
\]

( equivalently \(Q = \dfrac{2\pi k b s}{\ln(R/r)}\) )

#### Case 1 — Original well radius \(r = 0.1\ \text{m}\)

\[
\log_{10}\!\left(\frac{300}{0.1}\right) = \log_{10}(3000) = 3.477
\]

\[
Q_1 = \frac{2.72 \times 0.004 \times 10 \times 4}{3.477}
= \frac{0.4352}{3.477}
= \mathbf{0.1252\ m^3/s}
\]

#### Case 2 — Radius tripled: \(r = 0.3\ \text{m}\)

\[
\log_{10}\!\left(\frac{300}{0.3}\right) = \log_{10}(1000) = 3.000
\]

\[
Q_2 = \frac{2.72 \times 0.004 \times 10 \times 4}{3.000}
= \frac{0.4352}{3}
= \mathbf{0.1451\ m^3/s}
\]

#### Percentage increase

\[
\%\ \text{increase} = \frac{Q_2 - Q_1}{Q_1} \times 100
= \frac{0.1451 - 0.1252}{0.1252} \times 100
= \mathbf{15.9\%}
\]

**Comment:** Tripling the well radius increases discharge only modestly (~16%) because discharge varies with the **logarithm** of \(R/r\), not linearly with radius.

---

## QUESTION THREE

### (a) Types of aquifers, confining units, wells and interfaces — with sketch (8 marks)

```
     Recharge area          Artesian / flowing wells
           │                        │
  Ground ──┼────────────────────────┼──────────────────
           │   Unconfined aquifer   │
           │   (water table) ~~~~~~~│~~~~~~~~~~~~~~~~
           │                        │
  ═════════╪════════════════════════╪═══════════════  ← aquiclude /
           │   CONFINED AQUIFER     │ piezometric      aquitard
           │   (artesian)           │ surface ------
  ═════════╪════════════════════════╪═══════════════  ← aquifuge /
           │   Aquifuge (bedrock)   │                  aquiclude
           └────────────────────────┘

  Also show:
  • Perched aquifer above a local impermeable lens in the vadose zone
  • Leaky (semi-confined) aquifer beneath an aquitard
  • Water-table well, artesian well, flowing well
  • Interfaces: water table, piezometric surface, perched water table
```

**Elements to show on the sketch:**

1. **Unconfined (water-table / phreatic) aquifer** — free water table as upper surface.  
2. **Confined (artesian / pressure) aquifer** — bounded by impermeable strata; water under pressure > atmospheric.  
3. **Perched aquifer** — local saturated body above the main water table, separated by a small impermeable lens.  
4. **Leaky / semi-confined aquifer** — overlain by an aquitard allowing vertical leakage.  
5. **Confining units:** aquiclude, aquitard, aquifuge.  
6. **Wells:** water-table well; artesian well (water rises above top of aquifer); flowing well (piezometric surface above ground).  
7. **Interfaces:** water table; piezometric surface; perched water table; recharge area outcrop.

---

### (b) Brief explanation of the terminologies in (a) (5 marks)

- **Unconfined aquifer:** Zone of saturation with the water table as its upper surface. Also called water-table, phreatic, or non-artesian aquifer. Water table rises with recharge and falls with discharge.  
- **Confined aquifer:** Groundwater under pressure greater than atmospheric, confined by overlying (and usually underlying) relatively impermeable strata. Analogous to a pipeline. Water rises in a well to the **piezometric surface**. If that surface is above ground → **flowing well**.  
- **Perched aquifer:** Special unconfined aquifer separated from the main groundwater body by a relatively impermeable stratum of small areal extent in the zone of aeration. Usually poorly recharged; wells yield little and only temporarily.  
- **Leaky (semi-confined) aquifer:** Bounded above by a semipervious stratum (aquitard). Pumping lowers the piezometric head and induces vertical leakage from the aquitard into the aquifer.  
- **Aquiclude:** Stores water but does not transmit appreciable quantities (e.g. clay).  
- **Aquitard:** Semipervious; obstructs free yield to wells but can transmit water to/from adjacent aquifers (e.g. sandy clay).  
- **Aquifuge:** Neither stores nor transmits water (e.g. solid granite).  
- **Piezometric surface:** Imaginary surface representing artesian head in a confined aquifer.  
- **Water table:** Surface in an unconfined aquifer at which pore pressure equals atmospheric pressure.

---

### (c) [second (b) on paper] Effective average permeability of stratified deposit (7 marks)

**Given — three horizontal layers:**

| Layer | \(k\) (cm/s) | Thickness \(z\) (m) |
|-------|--------------|---------------------|
| 1 | \(8.5 \times 10^{-4}\) | 6 |
| 2 | \(55 \times 10^{-4}\) | 4 |
| 3 | \(25 \times 10^{-4}\) | 12 |

Total thickness:

\[
H = 6 + 4 + 12 = 22\ \text{m}
\]

#### Horizontal flow (flow parallel to strata)

Hydraulic gradient is the same in each layer; discharges add:

\[
k_H = \frac{k_1 z_1 + k_2 z_2 + k_3 z_3}{H}
\]

\[
k_H = \frac{(8.5\times10^{-4})(6) + (55\times10^{-4})(4) + (25\times10^{-4})(12)}{22}
\]

\[
= \frac{(51 + 220 + 300)\times10^{-4}}{22}
= \frac{571\times10^{-4}}{22}
= \mathbf{25.95 \times 10^{-4}\ \text{cm/s}}
= \mathbf{2.595 \times 10^{-3}\ \text{cm/s}}
\]

#### Vertical flow (flow normal to strata)

Discharge through each layer is equal; head losses add:

\[
k_V = \frac{H}{\dfrac{z_1}{k_1} + \dfrac{z_2}{k_2} + \dfrac{z_3}{k_3}}
\]

\[
\frac{z_1}{k_1} = \frac{6}{8.5\times10^{-4}} = 7058.82
\]

\[
\frac{z_2}{k_2} = \frac{4}{55\times10^{-4}} = 727.27
\]

\[
\frac{z_3}{k_3} = \frac{12}{25\times10^{-4}} = 4800
\]

\[
k_V = \frac{22}{7058.82 + 727.27 + 4800}
= \frac{22}{12586.09}
= \mathbf{1.748 \times 10^{-3}\ \text{cm/s}}
= \mathbf{17.48 \times 10^{-4}\ \text{cm/s}}
\]

**Result:** \(k_H > k_V\) (as expected for stratified deposits — horizontal permeability is dominated by the most permeable layer; vertical permeability is limited by the least permeable layer).

---

## QUESTION FOUR

### (a) Factors affecting groundwater replenishment (7 marks)

Replenishment (recharge) of groundwater resources depends on:

1. **Geomorphology (hydrogeomorphology)** — topographic gradient and morphology of the hydrographic network; steep slopes favour runoff over infiltration.  
2. **Sub-surface geology** — nature and characteristics of different lithologies (permeability, porosity, fracturing).  
3. **Soil surface (pedology) and vegetation cover** — soil texture, structure, organic matter and plant cover control infiltration capacity.  
4. **Depth to piezometric surface / water table** — deeper water tables may allow more storage capacity but thicker unsaturated zones affect recharge rates.  
5. **Management of water resources and soils** — dams, channelization, drainage of flooded areas, urbanization, and agriculture all modify recharge (artificial recharge also occurs from excess irrigation, canal seepage, reservoir leakage, and purposeful spreading of water).

Natural recharge sources include precipitation, stream/river water, lakes and other surface water bodies. All groundwater ultimately originates from surface water.

---

### (b) Soil permeability from laboratory-type flow data (5 marks)

**Given:**

| Parameter | Value |
|-----------|-------|
| Length \(L\) | 12 cm |
| Cross-sectional area \(A\) | 8 cm² |
| Head at inlet \(h_1\) | 18 cm |
| Head at outlet \(h_2\) | 4 cm |
| Flow volume / time | 4 cm³ per 1.5 min |

**Darcy’s law:**

\[
Q = k\,i\,A = k\,\frac{\Delta h}{L}\,A
\quad\Rightarrow\quad
k = \frac{QL}{A\,\Delta h}
\]

\[
\Delta h = 18 - 4 = 14\ \text{cm}
\]

\[
Q = \frac{4}{1.5} = 2.667\ \text{cm}^3/\text{min}
\]

\[
k = \frac{2.667 \times 12}{8 \times 14}
= \frac{32}{112}
= \mathbf{0.286\ \text{cm/min}}
\]

In SI-like consistent units (cm/s):

\[
Q = \frac{4}{1.5 \times 60} = 0.04444\ \text{cm}^3/\text{s}
\]

\[
k = \frac{0.04444 \times 12}{8 \times 14}
= \mathbf{4.76 \times 10^{-3}\ \text{cm/s}}
\]

---

### (c) General flow equations for 2-D flow in incompressible soil (8 marks)

Consider an elemental parallelepiped \(dx \times dz\) (unit thickness) in the \(x\)–\(z\) plane.

**Assumption:** Incompressible fluid; velocity components \(v_x\), \(v_z\).

**Continuity (steady state):** net inflow = 0

\[
\frac{\partial v_x}{\partial x} + \frac{\partial v_z}{\partial z} = 0
\]

Introduce the **velocity potential** \(\Phi\):

\[
v_x = \frac{\partial\Phi}{\partial x},\qquad
v_z = \frac{\partial\Phi}{\partial z}
\]

Substitution yields **Laplace’s equation for \(\Phi\)**:

\[
\frac{\partial^2\Phi}{\partial x^2} + \frac{\partial^2\Phi}{\partial z^2} = 0
\]

Introduce the **stream function** \(\psi\):

\[
v_x = \frac{\partial\psi}{\partial z},\qquad
v_z = -\frac{\partial\psi}{\partial x}
\]

which likewise satisfies:

\[
\frac{\partial^2\psi}{\partial x^2} + \frac{\partial^2\psi}{\partial z^2} = 0
\]

**Darcy’s law in 2-D:**

\[
v_x = -k_x\frac{\partial h}{\partial x},\qquad
v_z = -k_z\frac{\partial h}{\partial z}
\]

For **isotropic** soil (\(k_x = k_z = k\)) and \(\Phi = -kh\):

\[
\frac{\partial^2 h}{\partial x^2} + \frac{\partial^2 h}{\partial z^2} = 0
\]

**Key properties (diagrammatic):**

- Equipotential lines (\(\Phi = \text{const}\)) are **orthogonal** to streamlines (\(\psi = \text{const}\)).  
- Product of their gradients = \(-1\).  
- Flow rate between two streamlines (per unit thickness) equals the difference in stream function: \(q = \psi_B - \psi_A\).  
- No flow crosses a streamline.  

These orthogonal families of curves form the **flow net**, governed by the hydraulic boundary conditions of the problem.

```
        Streamlines ψ = const  →  →  →
      ───────────────────────────────
   Φ↑     □         □         □
      ───────────────────────────────
          □         □         □      Equipotentials Φ = const
      ───────────────────────────────
```

---

## QUESTION FIVE

### (a) Explain the following terms (5 marks)

**(i) Flow channel**  
The strip located between two adjacent **flow lines (streamlines)**. Discharge through each flow channel is the same in a properly drawn flow net: \(\Delta q = \Delta\psi = \Delta\Phi\).

**(ii) Flow field**  
Every section (curvilinear square) of a flow channel between two adjacent **equipotential lines**. In an isotropic medium, fields are drawn approximately as squares (\(b \approx l\)).

**(iii) Potential drop**  
The difference in piezometric head between two adjacent equipotential lines:

\[
\Delta h = \frac{h_1}{N_d}
\]

where \(h_1\) is the total hydraulic head loss across the seepage domain and \(N_d\) is the number of potential drops.

**(iv) Equipotential lines**  
Lines of constant velocity potential \(\Phi\) (constant piezometric head \(h\)). They are everywhere **normal** to the streamlines. Along an equipotential, head is constant.

---

### (b) Flow-net boundary conditions — diagram and comments (10 marks)

```
        Reservoir (h = const)
    A ●═══════════════════════● B     ← submerged permeable boundary
      │  free surface (ψ=const,│         (equipotential Φ)
      │   u=0)  ~~~~~~~~~~~~  │ C
      │                      ╱│        ← seepage surface C–D
      │    FLOW NET         ╱ │ D
      │                    ╱  │
    E ●═══════════════════════●       ← impermeable base A–E
                                         (streamline ψ = const)
              Downstream
```

**Four principal boundary conditions (from notes Fig. 3.10):**

1. **Submerged permeable boundary (equipotential)** — e.g. upstream face A–B and downstream submerged face D–E. Head is constant on each such surface → line of constant \(\Phi\).

2. **Impermeable boundary (streamline)** — e.g. impermeable base A–E. No flow across the boundary → \(\psi\) is constant → it is a flow line.

3. **Seepage surface (C–D)** — pore pressure \(u = 0\), so \(\Delta\Phi = -k\Delta z\). Equipotentials meet the seepage surface at right angles and are spaced at constant vertical intervals when \(\Delta\Phi\) is constant.

4. **Free surface / phreatic line (B–C)** — not known a priori. Conditions:  
   - \(u = 0\) (same as seepage surface: \(\Delta\Phi = -k\Delta z\));  
   - \(\psi\) constant → the free surface is itself a **streamline**.

**Comments:**  
These boundary conditions close the Laplace problem so that an orthogonal flow net of equipotentials and streamlines can be constructed. From the net one obtains seepage quantity \(q = kH(N_f/N_d)\) and pore pressures within the seepage zone.

---

### (c) Seepage through homogeneous earth dam (5 marks)

**Given:**

| Parameter | Value |
|-----------|-------|
| Dam height | 45 m |
| Freeboard | 3 m |
| Horizontal filter (downstream) | 30 m (geometry; not needed numerically if \(N_f\), \(N_d\) given) |
| Flow lines | 7 |
| Equipotential lines | 13 |
| Permeability \(k\) | \(3 \times 10^{-5}\ \text{m/s}\) |

**Effective head** (water depth on upstream face):

\[
H = 45 - 3 = 42\ \text{m}
\]

**Number of flow channels and potential drops:**

\[
N_f = 7 - 1 = 6,\qquad N_d = 13 - 1 = 12
\]

**Seepage discharge per metre length of dam:**

\[
q = kH\frac{N_f}{N_d}
= (3\times10^{-5})(42)\left(\frac{6}{12}\right)
= (3\times10^{-5})(42)(0.5)
\]

\[
q = \mathbf{6.3 \times 10^{-4}\ \text{m}^3/\text{s per metre length}}
\]

(Alternatively: \(q = 54.4\ \text{m}^3/\text{day per metre}\).)

---

## QUESTION SIX

### (a) Role of groundwater in the hydrologic cycle (5 marks)

From the notes:

1. Groundwater constitutes **one main portion** of the Earth’s water circulatory system (hydrologic cycle).  
2. Water-bearing formations act as **conduits for transmission** and **reservoirs for storage**.  
3. All groundwater **originates from surface water** via infiltration and recharge (natural and artificial).  
4. Water enters formations from the ground surface or surface water bodies, travels slowly, and returns to the surface via **springs**, **evapotranspiration**, and **wells/boreholes**.  
5. Because of large storage capacity, groundwater reservoirs with small flow rates still provide **large, widely distributed water supplies**.  
6. Groundwater discharge into streams (**baseflow**) sustains streamflow when surface runoff is low or absent.  
7. In many regions, water pumped from wells is the **only reliable source** of supply.  
8. Basin water balance: \(P - ETR = PE\), with effective precipitation partitioned into surface runoff and infiltration feeding groundwater discharge \(Q_W\).

---

### (b) Derive the radial flow equation relating well discharge to drawdown in a confined aquifer (7 marks)

**Setup:** Well fully penetrating a confined aquifer of uniform thickness \(b\), homogeneous and isotropic. Steady radial flow; Dupuit assumptions (horizontal flow).

At any cylindrical surface of radius \(r\), discharge equals well discharge \(Q\):

\[
Q = A\,v = (2\pi r b)\,v
\]

Darcy’s law (flow toward the well, \(dh/dr > 0\)):

\[
v = K\frac{dh}{dr}
\quad\Rightarrow\quad
Q = 2\pi r b K\frac{dh}{dr}
\]

\[
\frac{Q}{2\pi K b}\,\frac{dr}{r} = dh
\]

Integrate between the well face \((r_w, h_w)\) and the radius of influence \((R, h_0)\):

\[
\frac{Q}{2\pi K b}\ln\!\left(\frac{R}{r_w}\right) = h_0 - h_w = s
\]

where \(s\) is the drawdown at the well.

**Thiem (equilibrium) equation:**

\[
Q = \frac{2\pi K b\,s}{\ln(R/r_w)}
= \frac{2.72\,K b\,s}{\log_{10}(R/r_w)}
\]

With transmissivity \(T = Kb\):

\[
Q = \frac{2\pi T\,s}{\ln(R/r_w)}
\]

Using two observation wells at \(r_1, r_2\) with heads \(h_1, h_2\):

\[
T = \frac{Q\ln(r_2/r_1)}{2\pi(h_2 - h_1)}
\]

---

### (c) [labelled (b) on paper] Tube-well yield in a confined aquifer (8 marks)

**Given:**

| Parameter | Value |
|-----------|-------|
| Well diameter | 20 cm → \(r = 0.10\ \text{m}\) |
| Strainer length \(b\) | 35 m |
| Drawdown \(s\) | 5 m |
| Permeability \(k\) | 40 m/day |
| Radius of influence \(R\) | 250 m |

**Equation (as used in the course practice questions):**

\[
Q = \frac{2.72\,k\,b\,s}{\log_{10}(R/r)}
\]

\[
\log_{10}\!\left(\frac{250}{0.10}\right) = \log_{10}(2500) = 3.398
\]

\[
Q = \frac{2.72 \times 40 \times 35 \times 5}{3.398}
= \frac{19040}{3.398}
= \mathbf{5603\ m^3/day}
= \mathbf{64.9\ \text{l/s}}
\]

**Pictorial representation of drawdown (cone of depression):**

```
  Ground surface
  ─────────────────────────────────────────────
       piezometric surface (original) ─────────  h₀
                    ╲
                     ╲  drawdown curve
                      ╲____________________
                       │                  │
                    ───┤  well            │ s = 5 m
                       │  r = 0.1 m       │
                    ───┤                  │
                       │                  ↓  h_w = h₀ − 5
  ═════════════════════╪════════════════════════  top of confined aquifer
                       │ strainer b = 35 m
  ═════════════════════╪════════════════════════  base of aquifer
           ←———— R = 250 m (circle of influence) ————→
```

The drawdown curve is approximately **logarithmic** with distance from the well; the outer limit of the cone of depression defines the area of influence (\(R = 250\ \text{m}\)).

---

## Quick numerical answers summary

| Question | Result |
|----------|--------|
| Q2(c) | \(Q_1 = 0.125\ \text{m}^3/\text{s}\); \(Q_2 = 0.145\ \text{m}^3/\text{s}\); **+15.9%** |
| Q3(c) | \(k_H = 2.595\times10^{-3}\ \text{cm/s}\); \(k_V = 1.748\times10^{-3}\ \text{cm/s}\) |
| Q4(b) | \(k = 0.286\ \text{cm/min}\) \(= 4.76\times10^{-3}\ \text{cm/s}\) |
| Q5(c) | \(q = 6.3\times10^{-4}\ \text{m}^3/\text{s}/\text{m}\) |
| Q6(c) | \(Q = 5603\ \text{m}^3/\text{day}\) \(= 64.9\ \text{l/s}\) |

---

*Solutions prepared from CEG 547 lecture notes (Longe, E.O., University of Lagos).*
