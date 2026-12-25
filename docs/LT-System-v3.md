# LT-System v3: A Minimal Start and Many Directions

**A Dimensional System for Builders of Virtual Worlds**  
**Date:** December 2026  
**Author:** Vitali Colesnicenco  
**Independent Researcher, London, England, United Kingdom**  
**Email:** vitalydecoder@gmail.com  
**Based on:** The Inverse 3/2 Law, a geometric interpretation of Kepler's third law (BaseReal-OS Framework)  
https://vitalydecoder.github.io/BaseReal-OS/  
**Previous versions:** v2, *LT-System v2: A Dimensional System for Near-Realistic Simulations*, Zenodo, November 2026, https://doi.org/10.5281/zenodo.24016736; v1, *Geometrization of Physical Quantities*, Zenodo, June 2026, https://zenodo.org/records/20788306  
**Status:** An engineering unit system for virtual simulations; not a claim to describe real physics

## Abstract

A world should start small. In this system a body is two numbers, its radius R and the orbital period T at its surface, and everything else is undefined until somebody measures it. Version 2 gave the table: all quantities are powers of length L and time T, mass is the field parameter M = μ = 4π²R³/T², the gravitational coupling is G = 1. Version 3 separates two things that version 2 mixed. The first is the **start package**: a language of cells and six laws, with no physical constant in it, sufficient for stars, planets, moons, orbits, seasons and temperatures. The second is the set of **directions** in which a world may grow: heat, light, charge, magnetism, atoms, strong fields, stars. A direction opens at the first measurement that touches it, and only then are its numbers fixed. The speed of light and Planck’s constant are not parts of the start; they are the two choices that remove the two free scales of a world. The values of our own universe are given as one example, called Home. All dimensional statements were re-checked by a mechanical count of powers (67 identities), and all Home values were recomputed from CODATA 2022.

## 1. Philosophy: Minimal Start, Many Directions

This paper is written for people who build worlds.

- **Nothing loads the system before it is measured.** The interior of a planet, its climate, the laws of its chemistry stay undefined until the first measurement. An unobserved system costs zero operations and stores almost nothing.
- **A body is two numbers.** R and T. Mass, density, gravity, year, day and temperature are answers to questions, computed when the question is asked.
- **Laws are ratios.** The 3/2 law says how many times longer the year is when the orbit is so many times wider than the body. A law of this form needs no constant and works at any scale.
- **Laws are closed formulas.** The state at any moment is a function of time, so a jump of a million years costs the same as a jump of a second.
- **Constants are choices of direction.** A constant enters a world when a builder opens a direction: light, atoms. Before that the world is free in scale.
- **Diversity comes later, and cheaply.** The same start supports worlds with different atoms, different light, different stars. Our universe is one of them.

Statuses used below: **definition**, **derived** (from the definitions and classical physics), **convention** (a choice of units or of a branch), **hypothesis**, **data** (numbers that are neither derived nor chosen freely: coefficients, material properties).

## 2. Core Conventions

- Base quantities: length L, time T.
- **Mass** (definition): M = μ = 4π²R³/T² = ω²R³, dimension L³T⁻². T is the orbital period at the surface of the given body. The mass of a body and its field parameter are one quantity.
- **Gravitational coupling** (consequence): G = 1, dimensionless. Newton’s law is F = M₁M₂/r²; a body produces the acceleration a = M/r².
- **Density** (derived): ρ = 3π/T², dimension T⁻². The body’s time is its density.
- **Orbits** (derived): P = T·(a/R)^{3/2}, the 3/2 law [1].
- **Kilograms** (convention): M[kg] = μ/G_SI. G_SI is a conversion factor, like k_B for temperature. The engine never needs kilograms.
- μ is **not** energy. Energy F·L = M·v² has dimension L⁵T⁻⁴.
- **Predecessors.** Maxwell defined the astronomical unit of mass by attraction, with dimension L³T⁻² [9]. Brown and Bartini built tables on L and T alone [5, 6]. With G dimensionless the mechanical table is fixed uniquely and coincides with theirs. Specific to this system: each body has its own R and T, density is read from T, the 3/2 law is the working rule, and the start is separated from the directions.
- **Why time is in mass.** The geometric mass of version 1, M = 4π²R³ [3], gives every body one density, 3π. Calibrated on the Earth, Mars comes out heavier by 1.40, the Sun by 3.9, and the Earth/Moon ratio is 49.3 instead of 81.3. With M = μ the same 3π is divided by the body’s own T².

## 3. The Start Package (current stage of the project)

This is the minimum the project uses today to start a world. It contains π and the numbers of the bodies, and no physical constant.

**Stored.**

| Object          | Numbers                                                        |
| --------------- | -------------------------------------------------------------- |
| Any body        | R, T                                                           |
| Body on orbit   | orbit relative to its parent: a, e, orientation, phase at epoch |
| Rotation        | synchronous orbit h (in radii), axial tilt                     |
| Star            | surface temperature θ★                                         |
| Everything else | the address of the body (a seed)                               |

**S0. Language of cells** (grammar, not a law). Every quantity is a cell LᵃTᵇ. Only quantities of one cell can be added or compared. Temperature is the squared speed of disordered motion, up to a numerical factor: cell L²T⁻², the cell of v² and M/r.

**S1. Source (the 3/2 law).** A body is (R, T); its mass and its field are μ = 4π²R³/T². Orbital form: P = T·(a/R)^{3/2}. Force form: a = μ/r², and the fields of different bodies add. One law in two notations.

**S2. Pair.** Without a field a body keeps its velocity. Two bodies accelerate towards each other, a₁ = μ₂/d², a₂ = μ₁/d². The period of the pair is P = 2π√(a³/(μ₁ + μ₂)). No “dominant body” is needed.

**S3. Balance** (continuity and conservation are one law). Nothing appears or vanishes; it only flows: the change inside a boundary equals the flow through it. It holds for mass, momentum, angular momentum and energy, later for charge. For gravity the conservation of momentum follows from S2; S3 is needed where S2 does not act: flows, collisions, mergers, heat.

**S4. Direction.** Heat flows only from the higher temperature to the lower. Disordered motion does not gather itself back into ordered motion. Without this law time has no direction.

**S5. Radiation (the 1/2 law).** The heat flux from a surface is proportional to θ⁴. Light from a point spreads over spheres (S3), so it falls as 1/r². Together:

θ_planet = θ★ · √(R★/(2d)) · (1 − A)^{1/4}

Temperature falls with distance as d^{−1/2}. A is the albedo of the body, taken from the seed until measured. The law is a ratio, so θ may be kept in any unit, kelvin included, and no radiation constant is needed.

**S6. Measurement.** (1) Before a request a value does not exist and is not computed. (2) On request it is computed from the stored numbers, S1–S5 and the address. (3) After that it does not change. (4) The result does not depend on the order of measurements. (5) A new measurement cannot contradict earlier ones: the links between cells are checked at every fixation.

**Why this is sufficient** (everything is computed only when measured):

| What                                                             | From                       |
| ---------------------------------------------------------------- | -------------------------- |
| Kepler’s three laws; position of a body at any moment            | S1, S2                     |
| Density 3π/T², gravity 4π²R/T², escape speed                     | S1                         |
| Year, day, seasons, synchronous orbit                            | S1 with h and tilt         |
| Double stars, zones of stable orbits, Hill sphere, Roche limit, tides | S1, S2                |
| Interior pressure, estimate 6π³R²/T⁴                             | S2, S3                     |
| Pipe flow, Bernoulli’s law                                       | S3                         |
| Temperature of a planet, day and night, frost line               | S3, S5                     |
| Whether a body keeps its atmosphere                              | θ of the gas against μ/R (one cell) |
| Cooling, tidal locking, outcome of a collision                   | S3, S4                     |

**Why not less.** Without S1 there is no field and no orbit. Without S2 there are no bodies of comparable mass. Without S3 bodies and energy come from nothing and light does not fall as 1/r². Without S4 nothing reaches equilibrium. Without S5 planets have no temperature. Without S6 the system must compute everything always.

**Acceptance checks.** The year of the Earth from the two numbers of the Sun (R = 695 700 km, T = 10 008 s): 3.1557·10⁷ s, error 4·10⁻⁶ (computed). The temperature of the Earth by S5 with θ★ = 5772 K, A = 0.3: 254.6 K (computed). Requirements on the engine: total momentum of a pair is constant; r×v is equal at periapsis and apoapsis; A·v is constant along a pipe; an unobserved system performs no operations; a time jump equals stepping; measuring A then B equals B then A; the start code contains no constant except π.

**Reservations.** Closed-form orbits hold for nested pairs (star, planet, moon; double star); mutual perturbations of planets are outside the start. S5 treats a body as black with an albedo; there is no greenhouse effect. The exponents 3/2, 1/2 and 4 are given, not derived; the exponent 4 is taken from the known physics of radiation.

## 4. The Table

| Quantity                                 | Formula              | LT     | Status                    |
| ---------------------------------------- | -------------------- | ------ | ------------------------- |
| Length, radius                           | R                    | L¹     | base                      |
| Period                                   | T                    | T¹     | base                      |
| Mass = field parameter μ                 | 4π²R³/T²             | L³T⁻²  | definition                |
| Velocity                                 | 2πR/T                | L¹T⁻¹  | derived                   |
| Acceleration                             | M/R²                 | L¹T⁻²  | derived                   |
| Density                                  | 3π/T²                | T⁻²    | derived                   |
| Momentum                                 | M·v                  | L⁴T⁻³  | derived                   |
| Force                                    | M₁M₂/r²              | L⁴T⁻⁴  | derived                   |
| Angular momentum, action                 | r·M·v ; E·T          | L⁵T⁻³  | derived                   |
| Energy, work                             | M·v²                 | L⁵T⁻⁴  | derived                   |
| Power, luminosity                        | E/T                  | L⁵T⁻⁵  | derived                   |
| Pressure, energy density                 | F/A                  | L²T⁻⁴  | derived                   |
| Kinematic viscosity, r×v                 | ν ; r×v              | L²T⁻¹  | derived                   |
| Specific energy, potential, temperature θ | ½v², M/r, p/ρ, θ    | L²T⁻²  | derived                   |
| Volume flow, mass flow                   | A·v ; ρ·A·v          | L³T⁻¹ ; L³T⁻³ | derived            |
| Energy flux density                      | P/A                  | L³T⁻⁵  | derived                   |

|         | L⁻¹            | L⁰                               | L¹                    | L²                                           | L³                  | L⁴       | L⁵                                     |
| ------- | -------------- | -------------------------------- | --------------------- | -------------------------------------------- | ------------------- | -------- | -------------------------------------- |
| **T²**  | inductance     |                                  |                       |                                              |                     |          |                                        |
| **T¹**  | resistance     | period                           |                       |                                              |                     |          |                                        |
| **T⁰**  |                | dimensionless, entropy           | length, capacitance   | area                                         | volume              |          |                                        |
| **T⁻¹** |                | frequency, B (ESU)               | velocity              | r×v, kinematic viscosity, magnetic flux (ESU) | volume flow rate   |          |                                        |
| **T⁻²** |                | density, ω²                      | acceleration, E-field | v², M/r, voltage, temperature θ              | mass = μ, charge    |          |                                        |
| **T⁻³** |                |                                  |                       | dynamic viscosity                            | current, mass flow  | momentum | angular momentum, action               |
| **T⁻⁴** |                |                                  |                       | pressure, energy density                     |                     | force    | energy, temperature Θ                  |
| **T⁻⁵** |                |                                  |                       |                                              | energy flux density |          | power                                  |

The table is not loaded into a world. It is the grammar S0: it tells in which cell an answer must land. The diagonal L¹T⁻¹ … L⁵T⁻⁵ consists of the powers of one velocity; the Bartini school reads it as the invariant of linear speed [15].

## 5. Directions

A direction opens when the first measurement touches it. Each entry gives what triggers it, what is then fixed, and the cells it uses.

### 5.1 Fluids

Trigger: a flow is measured. Nothing new is fixed; S3 is enough. Bernoulli’s law is **derived** inside the cells [4]: (1) continuity, A·v constant (L³T⁻¹); (2) pressure work pV is energy (L⁵T⁻⁴); (3) ½ρv² + p = const (L²T⁻⁴), or ½v² + p/ρ = const (L²T⁻²); (4) with weight, the term ρgh lies in the same cell. Conditions: ideal, steady, incompressible flow. Halving the radius of a round pipe multiplies the velocity by 4.

### 5.2 Heat

Trigger: a temperature is measured in kelvin or compared with an energy. Fixed: the conversion k_B (**convention**, like G_SI). Two forms differ by the mass of the particle: Θ = k_B·T per particle (L⁵T⁻⁴) and θ = Θ/μ_u per unit mass (L²T⁻²), where μ_u is the atomic mass unit, the same for every substance, so that bodies in contact at equal temperature have equal θ. The engine keeps θ. Brown put temperature in the same cell L²T⁻² in 1941 [6, 22].

| Quantity                       | Cell                       | Status     |
| ------------------------------ | -------------------------- | ---------- |
| Entropy, heat capacity of a body (Θ-form) | 1               | convention |
| Entropy, heat capacity of a body (θ-form) | L³T⁻²           | derived    |
| Specific heat capacity (θ-form) | 1                         | derived    |
| Specific heat capacity (Θ-form) | L⁻³T²                     | derived    |
| Latent heat per mass           | L²T⁻²                      | derived    |
| Heat flux density              | L³T⁻⁵                      | derived    |
| Thermal conductivity (θ-form)  | L²T⁻³                      | derived    |
| Thermal conductivity (Θ-form)  | L⁻¹T⁻¹                     | derived    |
| Thermal diffusivity            | L²T⁻¹                      | derived    |

- Entropy is dimensionless once k_B = 1 [12, 13]. The Bartini school also keeps temperature in the energy cell [15].
- G cancels in θ, so every per-mass quantity keeps its SI number: the latent heat of water is 2.26·10⁶ m²s⁻².
- Specific heat capacity is a pure number in the θ-form: c = c_SI/(k_B/m_u), for water 4184/8314.46 ≈ 0.503; for an ideal gas c_v = f/(2μ_mol), f being the number of degrees of freedom. Brown also takes it as dimensionless [22].
- Gas (derived): p = ρθ/μ_mol; sound speed c_s² = γθ/μ_mol; scale height H = θ/(μ_mol·g); retention parameter λ = (μ/R)/(θ/μ_mol). μ_mol is the dimensionless molecular weight.
- Interior (derived, order of magnitude): θ of the interior is of the order of the surface potential μ/R = (2πR/T)².
- Data: equations of state, heat capacities and conductivities of materials.

### 5.3 Light as Energy

Trigger: absolute luminosity is measured. Fixed: nothing in ratios (S5); in absolute values the Stefan–Boltzmann coefficient σ = π²/(60ħ³c²), cell L⁻¹⁷T¹¹ for Θ, which needs directions 5.5 and 5.6. For θ the coefficient is σ·μ_u⁴, cell L⁻⁵T³; its Home value is 7.919·10⁻³⁴ s³m⁻⁵. Radiation energy density and pressure lie in L²T⁻⁴, opacity in L⁻¹T², the Eddington limit is P = 4π·c·μ/κ (L⁵T⁻⁵). The step of a thermal engine is Δθ = (P_abs − P_rad)·Δt/(μ·c_v), the scheme used by existing simulators [18, 19]. Data: mass–luminosity relation, greenhouse effect.

### 5.4 Charge and Circuits

Trigger: a charge is measured. Fixed: nothing; Coulomb’s law is written like S1, F = q₁q₂/r² (**convention**), with a sign. Charge then shares the cell of mass. This does not mean that charge is mass.

| Quantity       | From      | LT     |
| -------------- | --------- | ------ |
| Charge         | q² = F·r² | L³T⁻²  |
| Current        | q/T       | L³T⁻³  |
| Voltage        | E/q       | L²T⁻²  |
| Resistance     | U/I       | L⁻¹T¹  |
| Capacitance    | q/U       | L¹     |
| Inductance     | U·T/I     | L⁻¹T²  |
| Flux linkage   | U·T       | L²T⁻¹  |
| Electric field | F/q       | L¹T⁻²  |

Ohm’s law, U·I = E/T and ½L·I² = ½C·U² close in cells. The coefficients of Ohm’s and LC laws are not derived.

**Charge in other LT-systems.** Brown gives charge the dimension of mass, L³T⁻², in his electrostatic system [6, 22, p. 213]; his cells for charge, current, voltage, resistance, capacitance and inductance are those of the table above. The value L³T⁻¹, attributed to him in secondary literature [16], stands in the electromagnetic column of the same table. It is probably a misprint: current × time, energy / potential and capacitance × potential in that column all give L²T⁻¹. Brown was read in a Russian exposition [22]; the English original was not checked. Chuev does use L³T⁻¹ [23]: he puts current, not charge, in the cell of mass, and ε₀ then has the dimension T². This is another normalization, not another physics: in 24 quantities compared, his cell is the cell of this system multiplied by Tⁿ, where n is the power of the ampere in SI, and the mechanical cells are identical. According to Kogan’s review, the other LT-authors he considers keep L³T⁻² [24].

### 5.5 Speed of Light and Magnetism

Trigger: the delay of light is measured, charges move, or a body approaches μ/R ~ c². Fixed: **one number c** (L¹T⁻¹) that ties L to T. It removes one of the two free scales of the world. Brown wrote the same as L = C·T [6]; the count of fundamental constants is disputed [10], and one analysis gives a single constant for a relativistic spacetime [11].

Magnetism has two branches (**convention**) [20]. This system uses the electrostatic one, because the circuit table above contains no c.

| Quantity             | ESU branch (used)  | Gaussian branch |
| -------------------- | ------------------ | --------------- |
| Lorentz force        | q(E + v×B)         | q(E + v×B/c)    |
| Magnetic induction B | T⁻¹                | L¹T⁻²           |
| Magnetic flux        | L²T⁻¹              | L³T⁻²           |
| Magnetic moment      | L⁵T⁻³              | L⁴T⁻²           |
| μ₀                   | L⁻²T² (= 4π/c²)    | 1               |
| Impedance of space   | L⁻¹T (= 4π/c)      | same            |

In the ESU branch B is a frequency: q/μ is dimensionless and the cyclotron frequency is (q/μ)·B. The magnetic flux B·A is the flux linkage U·T of the circuit, which is Faraday’s law in cells. Gravitomagnetism has the same cells with G = 1 [14]; the engine needs it rarely.

### 5.6 Atoms

Trigger: composition, a spectrum or the size of an atom is measured. Fixed: **the action ħ** (L⁵T⁻³) and the numbers of the particles (charge, masses). ħ removes the second free scale: after c and ħ a world has no freedom of size left, and the densities of bodies already measured must agree with the size of atoms (S6, rule 5). Relations (derived): Bohr radius ħ²/(μ_e·e²); α = e²/(ħc), dimensionless; Planck length √(ħ/c³), without G; scale of stellar mass (ħc)^{3/2}/μ_p². The values of α and of the mass ratios are **data** of a world; they are not derived from the 3/2 law.

### 5.7 Counting and Seeing

The mole is a count: amount of substance is dimensionless and N_A is a number [8]. The candela is power weighted by a table of the eye’s sensitivity [8]: lumen and candela lie in L⁵T⁻⁵, lux in L³T⁻⁵. Aleinikov and Smarsh place the lumen in L³T⁻⁵ [21]; the difference is one of naming. Neither unit adds a dimension.

### 5.8 Strong Fields

Trigger: a tight orbit or a body near μ/R ~ c². Needs only c; G does not appear.

| Phenomenon               | Formula                              | LT     |
| ------------------------ | ------------------------------------ | ------ |
| Rest energy              | μ·c²                                 | L⁵T⁻⁴  |
| Horizon radius           | 2μ/c²                                | L¹     |
| Periapsis shift per orbit | 6π·μ/(c²·a(1−e²))                   | 1      |
| Gravitational-wave power | ⟨(d³Q/dt³)²⟩/(5c⁵), Q = μL²         | L⁵T⁻⁵  |
| Inspiral time [17]       | (5/256)·c⁵a⁴/(μ₁μ₂(μ₁+μ₂))           | T¹     |
| Hawking temperature      | ħc³/(8π·μ)                           | L⁵T⁻⁴  |

### 5.9 Stars and Nuclei

Trigger: the question how long a star lives. Until then a star shines with its given θ★. Fixed: the yield of fusion per unit mass, ε ≈ 0.007·c² (L²T⁻², **data**). Lifetime t ≈ 0.1·ε·μ/P; contraction time μ²/(R·P). Binding energies and reaction rates are data.

## 6. Home: the Values of One Measured World

These are not constants of the system. They are the numbers of our universe, the world called Home, recomputed from CODATA 2022 [7] (a quantity with mass to the power k is multiplied by G^k, charge by √G).

| Quantity                          | LT          | Value in m, s              |
| --------------------------------- | ----------- | -------------------------- |
| c                                 | L¹T⁻¹       | 2.99792458·10⁸ (exact)     |
| ħ                                 | L⁵T⁻³       | 7.0385·10⁻⁴⁵               |
| Elementary charge                 | L³T⁻²       | 1.2409·10⁻¹⁹               |
| Electron μ_e                      | L³T⁻²       | 6.0799·10⁻⁴¹               |
| Proton μ_p                        | L³T⁻²       | 1.1164·10⁻³⁷               |
| 1 K, per particle                 | L⁵T⁻⁴       | 9.2149·10⁻³⁴               |
| 1 K, per mass and unit μ_mol      | L²T⁻²       | 8314.46                    |
| Planck length                     | L¹          | 1.6163·10⁻³⁵               |
| Bohr radius                       | L¹          | 5.2918·10⁻¹¹               |
| Impedance of space 4π/c           | L⁻¹T        | 4.1917·10⁻⁸                |
| Scale of stellar mass             | L³T⁻²       | 2.4595·10²⁰ (1.85 M☉)      |

- **Checks inside Home:** α, the Bohr radius, the classical electron radius and the Hartree energy computed in the system equal the tabulated values to 10⁻¹¹ or better. Chandrasekhar mass 1.456 M☉. Periapsis shift of Mercury 42.98″ per century. Horizon radius of the Sun 2953 m. Main-sequence lifetime of the Sun 10.4·10⁹ years. Scale height of the Earth’s atmosphere 8.7 km; retention parameter 732 for N₂ and 52.7 for H₂. Interior of the Sun from μ/R with μ_mol = 0.61: about 1.4·10⁷ K (standard value 1.57·10⁷ K).
- **Precision is reversed relative to SI.** GM of the Sun and the Earth are known to about 10⁻¹⁰ and 10⁻⁹. Atomic masses, ħ and the per-particle kelvin carry G, known to 2.2·10⁻⁵. Per-mass quantities do not carry G.

| Body    | T, s   | ρ = 3π/T², s⁻² | ρ/G_SI, kg/m³ | Geometric mass of v1, kg/m³ |
| ------- | ------ | -------------- | ------------- | --------------------------- |
| Earth   | 5 061  | 3.680·10⁻⁷     | 5513          | 5513                        |
| Moon    | 6 498  | 2.232·10⁻⁷     | 3344          | 5513                        |
| Mars    | 5 991  | 2.626·10⁻⁷     | 3934          | 5513                        |
| Jupiter | 10 319 | 8.851·10⁻⁸     | 1326          | 5513                        |
| Sun     | 10 008 | 9.409·10⁻⁸     | 1410          | 5513                        |

T is taken from measured R and μ, not predicted; the densities agree by construction. Earth/Moon = 81.30. Periods of 16 solid bodies show no preference for round kiloseconds; any T is admissible.

## 7. Coinciding Cells and Exchange Pairs

Coincidence of cells is not identity of quantities; these are places for checks.

- **L²T⁻²:** v², M/r, p/ρ, voltage, temperature θ. Orbit, pipe, charge and heat keep their balances in one cell.
- **L³T⁻²:** mass and charge. **L³T⁻³:** current and mass flow. **L¹T⁻²:** acceleration and electric field.
- **L²T⁻¹:** r×v, kinematic viscosity, flux linkage, magnetic flux (ESU).
- **L⁵T⁻⁴:** energy, pV, ½L·I², temperature Θ, rest energy. **L⁵T⁻³:** angular momentum, action, magnetic moment (ESU). **L⁵T⁻⁵:** every kind of power.

| System               | What is exchanged | Invariant              | Cell   |
| -------------------- | ----------------- | ---------------------- | ------ |
| Ellipse              | r ↔ v             | r×v                    | L²T⁻¹  |
| Superconducting loop | L ↔ I             | magnetic flux L·I      | L²T⁻¹  |
| Pipe                 | R ↔ v             | A·v                    | L³T⁻¹  |
| Junction             | inflow ↔ outflow  | Σ ρ·A·v = 0 ; Σ I = 0  | L³T⁻³  |
| Pipe, energy         | v ↔ p             | ½v² + p/ρ              | L²T⁻²  |
| Transformer          | U ↔ I             | U·I                    | L⁵T⁻⁵  |

The flux of a closed superconducting loop falls into the cell of r×v of the ellipse. In the standard mechanical–electrical analogy the flux corresponds to momentum, not to angular momentum. Status: observation.

## 8. Checks

- **Cells.** 67 dimensional identities of this paper were verified by a mechanical count of powers of L and T (a few are definitional): the mechanical and circuit closures, S5, the Stefan–Boltzmann coefficient, the Eddington limit, Faraday’s law, the cyclotron frequency, α, the gravitational-wave power, the inspiral time and others. All close.
- **Start package.** The year of the Earth and its temperature by S1 and S5 (§3) were computed. The remaining acceptance checks are requirements on the engine and were not run for this paper.
- **Home.** See §6.

Demonstrations (HTML, MIT licence): a constricting pipe and an orbital scene of the Solar System with mass = μ, an elliptical comet and an r×v counter.

## 9. Known Limitations

1. **The start is a model.** Nested two-body orbits, black bodies with an albedo, mean density only. Perturbations, greenhouse effect and internal structure are directions, not parts of the start.
2. **Given exponents.** 3/2, 1/2 and 4 are given. Coefficients (Stefan–Boltzmann, virial, Chandrasekhar, Ohm, LC) come from physics outside the 3/2 law.
3. **Conventions.** Coulomb’s law without a constant, the ESU branch, k_B = 1 and the per-mass temperature are choices; others are equally valid.
4. **Consistency after measurement** (S6, rule 5) is stated as a requirement; an algorithm that guarantees it for every order of measurements is not given here.
5. **Small scales.** For atoms and nuclei the surface period is a formal number.
6. **Kilograms and atoms** need G_SI, known to 2·10⁻⁵.
7. **Dimensions are not new.** The table coincides with Maxwell, Brown and Bartini; the circuit table is the ESU system with M = L³T⁻². The contribution is the engine-oriented form: two numbers per body, laws as ratios, the start package, directions opened by measurement.
8. **Sources.** The Russian LT-literature was read mostly through secondary sources; the Bartini–Kuznetsov table was not available to the author. Brown was read in a Russian exposition [22], which contains misprints (density is printed as L⁴T⁻²); the English original was not checked. Chuev is cited from one paper [23].

## 10. What Is Not Claimed

- that the system describes real physics better than SI, or that real laws are undefined before measurement (this is a rule of an engine);
- that the gravitational constant does not exist (G = 1 is a choice of units);
- that charge is mass, or current is mass flow;
- that the constants of Home, the fine-structure constant or the masses of particles are derived from the 3/2 law;
- that the start package is the only possible minimum;
- that the dimension table is original;
- that body periods are integer numbers of kiloseconds.

## References

1. Colesnicenco, V. (2026). *Inverse 3/2 Law (Geometric Interpretation of Kepler's Third Law)*. Zenodo. https://doi.org/10.5281/zenodo.19799606
2. Colesnicenco, V. (2026). *General Architecture of the BaseReal-OS Hybrid Four-Layer Computational Model.* Zenodo. https://doi.org/10.5281/zenodo.22060039
3. Colesnicenco, V. (2026). *Geometrization of Physical Quantities: A Modification of Bartini’s LT-System Based on the Inverse 3/2 Law* (v1). Zenodo. https://zenodo.org/records/20788306
4. Landau, L. D., & Lifshitz, E. M. *Fluid Mechanics* (Course of Theoretical Physics, Vol. VI).
5. Bartini, R. L. (1965). Some relations between physical constants. *Doklady Akademii Nauk SSSR*, 163(4), 861–864.
6. Brown, G. Burniston (1941). A new treatment of the theory of dimensions. *Proceedings of the Physical Society*, 53(4), 418–432. https://doi.org/10.1088/0959-5309/53/4/307
7. Mohr, P. J., Newell, D. B., Taylor, B. N., Tiesinga, E. (2024). *CODATA Recommended Values of the Fundamental Physical Constants: 2022.* arXiv:2409.03787.
8. BIPM. *The International System of Units (SI)*, 9th edition (2019).
9. Maxwell, J. C. (1873). *A Treatise on Electricity and Magnetism*, Vol. 1, Preliminary.
10. Duff, M. J., Okun, L. B., Veneziano, G. (2002). Trialogue on the number of fundamental constants. *JHEP* 03, 023.
11. Matsas, G. E. A., Pleitez, V., Saa, A., Vanzella, D. A. T. (2023). The number of fundamental constants from a spacetime-based perspective. arXiv:2311.09249.
12. Gogberashvili, M. (2021). The energy meaning of Boltzmann’s constant. arXiv:2104.03910.
13. Leff, H. S. (1999). What if entropy were dimensionless? *Am. J. Phys.* 67, 1114.
14. Mashhoon, B. Gravitoelectromagnetism: A Brief Review. arXiv:gr-qc/0311030.
15. Bushuev, A. (2023). Trends of physical effects. https://doi.org/10.24412/cl-37100-2023-12-90-98
16. Bolshakov, B. E., Kuznetsov, O. L. Papers on the Bartini–Kuznetsov LT-table in *Space and Time* (2010, 2015), read as archived copies.
17. Peters, P. C. (1964). Gravitational radiation and the motion of two point masses. *Phys. Rev.* 136, B1224.
18. Universe Sandbox, developer wiki, *Temperature Calculation*.
19. SpaceEngine (2023). *The Climate Model: Behind The Scenes.* https://spaceengine.org/articles/the-climate-model/
20. *Babel of Units: The Evolution of Units Systems in Classical Electromagnetism.* arXiv:1506.01951.
21. Aleinikov, A., Smarsh, I. (2020). Viva Di Bartini: Eleven New Laws of Conservation. *Business Management and Strategy* 11(1).
22. Maslov, A. N. (ed.) (2009). *The World of Bartini: Papers on Physics and Philosophy* (in Russian). Moscow: Samoobrazovanie. ISBN 978-5-87140-286-3. Exposition of Brown’s paper [6]: pp. 203–219. https://www.krasnostup.com/wp-content/uploads/2019/09/Bartini.pdf
23. Chuev, A. S. *On the system of physical quantities and the possibility of describing electromagnetic waves in material parameters* (in Russian). Academy of Trinitarism. Table 1. https://www.trinitas.ru/rus/doc/0231/008a/1098-chv.pdf
24. Kogan, I. Sh. *A system of quantities based on length L and time T: pro et contra* (in Russian). §§ 3.2, 6.3. http://www.kogan.iri-as.org/stat/LT_systems.pdf
