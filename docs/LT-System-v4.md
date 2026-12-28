# LT-System v4: A Minimal Start and Many Directions

**A Dimensional System for Builders of Virtual Worlds**  
**Date:** December 2026  
**Author:** Vitali Colesnicenco  
**Independent Researcher, London, England, United Kingdom**  
**Email:** vitalydecoder@gmail.com  
**Based on:** The Inverse 3/2 Law, a geometric interpretation of Kepler's third law (BaseReal-OS Framework)  
https://vitalydecoder.github.io/BaseReal-OS/  
**Previous versions:** v3, *LT-System v3: A Minimal Start and Many Directions*, Zenodo, December 2026, https://doi.org/10.5281/zenodo.25638667; v2, *LT-System v2: A Dimensional System for Near-Realistic Simulations*, Zenodo, November 2026, https://doi.org/10.5281/zenodo.24016736; v1, *Geometrization of Physical Quantities*, Zenodo, June 2026, https://zenodo.org/records/20788306  
**Status:** An engineering unit system for virtual simulations; not a claim to describe real physics

## Abstract

A world should start small. In this system a body is two numbers, its radius R and the orbital period T at its surface, and everything else is undefined until somebody measures it. Version 2 gave the table: all quantities are powers of length L and time T, mass is the field parameter M = μ = 4π²R³/T², the gravitational coupling is G = 1. Version 3 separated two things that version 2 mixed. The first is the **start package**: a language of cells and six laws, with no physical constant in it, sufficient for stars, planets, moons, orbits, seasons and temperatures. The second is the set of **directions** in which a world may grow: heat, light, charge, magnetism, atoms, strong fields, stars. A direction opens at the first measurement that touches it, and only then are its numbers fixed. The speed of light and Planck’s constant are not parts of the start; they are the two choices that remove the two free scales of a world. The values of our own universe are given as one example, called Home. Version 4 keeps this system unchanged. It adds 96 quantities (20 in the main text, 76 in Appendix A), corrects the statement about the mole and the references, and names parallel works. Dimensional statements were checked by a mechanical count of powers (67 identities and the 96 added cells), and the Home values were recomputed from CODATA 2022.

## 1. Philosophy: Minimal Start, Many Directions

This paper is written for people who build worlds. The architecture of the engine it serves is described in [2].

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
- **Predecessors.** Maxwell defined the astronomical unit of mass by attraction, with dimension L³T⁻² [9]. Brown and Bartini built tables on L and T alone [5, 6]. With G dimensionless the mechanical table is fixed uniquely and coincides with theirs. Matsas et al. quote the same passage of Maxwell and reduce the whole SI to the metre and the second, with G, k_B and the Coulomb constant equal to 1 [11]. Wutke gives mass and charge the dimension L³T⁻² [28]. The closest work is by Qiu: mass L³T⁻² and density T⁻² [25a], published a month before version 2 of this system, then a large table with temperature in L²T⁻² [25b]. Specific to this system: each body has its own R and T, density is read from T, the 3/2 law is the working rule, and the start is separated from the directions.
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

**Twenty more quantities.** Version 4 adds the ones a world is likely to ask for first; 76 others are in Appendix A. All follow from the table above and the conventions of 5.2, 5.4 and 5.7. In the formulas L is any length, t any time, V a volume, N a number of particles; in the rows of resistivity and conductivity R is the electrical resistance.

| Quantity | Formula | LT | Used for |
| --- | --- | --- | --- |
| Moment of inertia | M·r² | L⁵T⁻² | spin of bodies |
| Torque | r·F | L⁵T⁻⁴ | tidal locking, machines |
| Surface density (column mass) | M/L² | L¹T⁻² | discs, atmospheres |
| Stress, elastic modulus | F/L² | L²T⁻⁴ | strength of materials |
| Stiffness | F/L | L³T⁻⁴ | springs, joints |
| Surface tension | F/L | L³T⁻⁴ | drops, bubbles, ripples |
| Pressure gradient | p/L | L¹T⁻⁴ | wind, flow in pipes |
| Temperature gradient | θ/L | L¹T⁻² | heat flow in a crust |
| Thermal expansion coefficient | 1/θ | L⁻²T² | convection, cracking |
| Heat transfer coefficient | P/(L²·θ) | L¹T⁻³ | cooling by air or water |
| Charge density | q/V | T⁻² | clouds, plasma |
| Current density | I/L² | L¹T⁻³ | wires, lightning |
| Resistivity | R·L | T¹ | choice of a conductor |
| Conductivity | 1/(R·L) | T⁻¹ | sea water, metals |
| Radiance | P/(L²·sr) | L³T⁻⁵ | sky, rendering |
| Attenuation coefficient | 1/L | L⁻¹ | fog, water, smoke |
| Number density, concentration | N/V | L⁻³ | gases, solutions |
| Diffusion coefficient | L²/t | L²T⁻¹ | mixing, smell |
| Absorbed and equivalent dose (Gy, Sv) | E/M | L²T⁻² | a planet near an active star |
| Gravity gradient | a/L | T⁻² | tides, Roche limit |

Two of them lie outside the matrix below: thermal expansion, L⁻²T², and number density, L⁻³.

|         | L⁻¹ | L⁰ | L¹ | L² | L³ | L⁴ | L⁵ |
| ------- | --- | --- | --- | --- | --- | --- | --- |
| **T²**  | inductance | | | | | | |
| **T¹**  | resistance | period, resistivity | | | | | |
| **T⁰**  | attenuation | dimensionless, entropy | length, capacitance | area | volume | | |
| **T⁻¹** | | frequency, conductivity, B (ESU) | velocity | r×v, kinematic viscosity, diffusion, magnetic flux (ESU) | volume flow rate | | |
| **T⁻²** | | density, ω², charge density, gravity gradient | acceleration, E-field, surface density, temperature gradient | v², M/r, voltage, temperature θ, dose | mass = μ, charge | | moment of inertia |
| **T⁻³** | | | current density, heat transfer coefficient | dynamic viscosity | current, mass flow | momentum | angular momentum, action |
| **T⁻⁴** | | | pressure gradient | pressure, energy density, stress | stiffness, surface tension | force | energy, torque, temperature Θ |
| **T⁻⁵** | | | | | energy flux density, radiance | | power |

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

Trigger: absolute luminosity is measured. Fixed: nothing in ratios (S5); in absolute values the Stefan–Boltzmann coefficient σ = π²/(60ħ³c²), cell L⁻¹⁷T¹¹ for Θ, which needs directions 5.5 and 5.6. For θ the coefficient is σ·μ_u⁴, cell L⁻⁵T³; its Home value is 7.919·10⁻³⁴ s³m⁻⁵. Radiation energy density and pressure lie in L²T⁻⁴, opacity in L⁻¹T², the Eddington limit is P = 4π·c·μ/κ (L⁵T⁻⁵). The step of a thermal engine is Δθ = (P_abs − P_rad)·Δt/(μ·c_v), the scheme used by existing simulators, which take the heat capacity of the surface or of the atmosphere rather than of the whole body [18, 19]. Data: mass–luminosity relation, greenhouse effect.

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

**Charge in other LT-systems.** Brown gives charge the dimension of mass, L³T⁻², in his electrostatic system [6, 22, p. 213]; his cells for charge, current, voltage, resistance, capacitance and inductance are those of the table above. The value L³T⁻¹, attributed to him by Bolshakov [16b], stands in the electromagnetic column of the same table. It is probably a misprint: current × time, energy / potential and capacitance × potential in that column all give L²T⁻¹. Brown was read in a Russian exposition [22]; the English original was not checked. Chuev does use L³T⁻¹ [23]: he puts current, not charge, in the cell of mass, and ε₀ then has the dimension T². According to Kogan’s review, the other LT-authors he considers keep L³T⁻² [24].

These systems differ by one number k (derived). If charge is L³T^{k−2}, then ε₀ is T^{2k}: k = 0 here, k = 1 in Chuev, k = −1/2 in Qiu [25b]. This is another normalization, not another physics: a cell of such a system is the cell of this system multiplied by T^{kn}, where n is the power of the ampere in SI, and the mechanical cells are identical. The rule was checked on 24 quantities of Chuev and 265 of Qiu. Only k = 0 leaves ε₀ dimensionless.

**Bartini’s own table** [5; 22, p. 43] has charge in L³T⁻², current in L³T⁻³ and voltage in L²T⁻², as here. It differs in self-inductance (L¹), in magnetic induction and magnetic moment (L¹T⁻² and L⁴T⁻², the Gaussian branch of 5.5) and in charge density (L⁻¹T⁻¹). The last does not agree with his own charge, which per volume gives T⁻²; Rajić repeats it [26]. The circuit cells in Erokhov’s later reconstruction of Bartini’s system are those used here [27].

### 5.5 Speed of Light and Magnetism

Trigger: the delay of light is measured, charges move, or a body approaches μ/R ~ c². Fixed: **one number c** (L¹T⁻¹) that ties L to T. It removes one of the two free scales of the world. Brown wrote the same as L = C·T [6]; the count of fundamental constants is disputed [10], and one analysis gives two constants for a Galilean spacetime and one for a relativistic spacetime [11].

Of the several systems of electromagnetic units [20], two are compared here (**convention**). This system uses the electrostatic one, because the circuit table above contains no c.

| Quantity             | ESU branch (used)  | Gaussian branch |
| -------------------- | ------------------ | --------------- |
| Lorentz force        | q(E + v×B)         | q(E + v×B/c)    |
| Magnetic induction B | T⁻¹                | L¹T⁻²           |
| Magnetic flux        | L²T⁻¹              | L³T⁻²           |
| Magnetic moment      | L⁵T⁻³              | L⁴T⁻²           |
| μ₀                   | L⁻²T² (= 4π/c²)    | 1               |
| Impedance of space   | L⁻¹T (= 4π/c)      | same            |

In the ESU branch B is a frequency: q/μ is dimensionless and the cyclotron frequency is (q/μ)·B. The magnetic flux B·A is the flux linkage U·T of the circuit, which is Faraday’s law in cells. In Mashhoon’s form of gravitoelectromagnetism both fields have the dimension of acceleration, L¹T⁻², as in the Gaussian branch [14]; the engine needs it rarely.

### 5.6 Atoms

Trigger: composition, a spectrum or the size of an atom is measured. Fixed: **the action ħ** (L⁵T⁻³) and the numbers of the particles (charge, masses). ħ removes the second free scale: after c and ħ a world has no freedom of size left, and the densities of bodies already measured must agree with the size of atoms (S6, rule 5). Relations (derived): Bohr radius ħ²/(μ_e·e²); α = e²/(ħc), dimensionless; Planck length √(ħ/c³), without G; scale of stellar mass (ħc)^{3/2}/μ_p². The values of α and of the mass ratios are **data** of a world; they are not derived from the 3/2 law.

### 5.7 Counting and Seeing

In the SI, amount of substance is a base quantity with its own dimension N [8]. This system departs from the SI here (**convention**): the mole is a count, amount of substance is dimensionless and N_A is a number, as in [11]. The candela is power per solid angle weighted by a table of the eye’s sensitivity [8]: lumen and candela lie in L⁵T⁻⁵, lux in L³T⁻⁵. Aleinikov and Smarsh place the lumen in L³T⁻⁵ [21]; the difference is one of naming. An angle is a number, as in the SI; whether it should have a dimension is debated [29, 30]. Here none of these units adds a dimension.

### 5.8 Strong Fields

Trigger: a tight orbit or a body near μ/R ~ c². Needs only c; G does not appear.

| Phenomenon               | Formula                              | LT     |
| ------------------------ | ------------------------------------ | ------ |
| Rest energy              | μ·c²                                 | L⁵T⁻⁴  |
| Horizon radius           | 2μ/c²                                | L¹     |
| Periapsis shift per orbit | 6π·μ/(c²·a(1−e²))                   | 1      |
| Gravitational-wave power | ⟨(d³Q/dt³)²⟩/(5c⁵), Q = μL²         | L⁵T⁻⁵  |
| Inspiral time, circular orbit [17] | (5/256)·c⁵a⁴/(μ₁μ₂(μ₁+μ₂))           | T¹     |
| Hawking temperature      | ħc³/(8π·μ)                           | L⁵T⁻⁴  |

### 5.9 Stars and Nuclei

Trigger: the question how long a star lives. Until then a star shines with its given θ★. Fixed: the yield of fusion per unit mass, ε ≈ 0.007·c² (L²T⁻², **data**). Lifetime t ≈ 0.1·ε·μ/P; contraction time μ²/(R·P). Binding energies and reaction rates are data.

## 6. Home: the Values of One Measured World

These are not constants of the system. They are the numbers of our universe, the world called Home, recomputed from CODATA 2022 [7] (a quantity with mass to the power k is multiplied by G^{k}, charge by √G).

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
- **Checks with the added cells:** the capillary length of water √(γ/(ρg)), with γ the surface tension, is 2.73 mm; ε₀ times the resistivity, at a conductivity of 5 S/m, is 1.77·10⁻¹² s; the cyclotron frequency of the electron at 1 T is 1.7588·10¹¹ s⁻¹. SI and this system give the same numbers.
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
- **T⁻²:** density 3π/T², the gravity gradient at the surface 2μ/R³ = 8π²/T², charge density. In the first two the radius cancels: like density, the tidal gradient at the surface depends on T alone. For the Earth it is 3.08·10⁻⁶ s⁻².
- **T¹ and T⁻¹:** period and resistivity; frequency and conductivity. ε₀ times the resistivity is the time in which a charge inside a conductor relaxes.
- **L³T⁻⁴:** stiffness and surface tension. **L¹T⁻³:** current density and heat transfer coefficient.
- **L³T⁻²:** mass and charge. **L³T⁻³:** current and mass flow. **L¹T⁻²:** acceleration and electric field.
- **L²T⁻¹:** r×v, kinematic viscosity, flux linkage, magnetic flux (ESU).
- **L⁵T⁻⁴:** energy, torque, pV, ½L·I², temperature Θ, rest energy. **L⁵T⁻³:** angular momentum, action, magnetic moment (ESU). **L⁵T⁻⁵:** every kind of power.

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

- **Cells.** 67 dimensional identities, carried over from version 3, were verified by a mechanical count of powers of L and T (a few are definitional): the mechanical and circuit closures, S5, the Stefan–Boltzmann coefficient, the Eddington limit, Faraday’s law, the cyclotron frequency, α, the gravitational-wave power, the inspiral time and others. All close.
- **Added cells.** Each of the 96 added quantities was computed twice: from its formula, and from the powers of its SI unit with kg → L³T⁻², A → L³T⁻³, K → L²T⁻², mol → 1, cd → L⁵T⁻⁵. For 74 quantities the SI powers were taken from the QUDT catalogue [31], for 22 they were written out from the unit. All 96 agree.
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
7. **Dimensions are not new.** The mechanical cells coincide with Maxwell, Brown and Bartini; the cells of mass and density were published by Qiu [25a] before version 2 of this system, and most of the added cells are in his table [25b]; the circuit table is the ESU system with M = L³T⁻². The contribution is the engine-oriented form: two numbers per body, laws as ratios, the start package, directions opened by measurement.
8. **Sources.** Bartini’s table was read in the reprint [22, p. 43]; his 1965 paper [5] was not available. Brown was read in a Russian exposition [22], which contains misprints (density is printed as L⁴T⁻²); the English original was not checked. Chuev is cited from one paper [23]. Peters [17] is cited through secondary works, and of Leff [13] only the abstract was read.

## 10. What Is Not Claimed

- that the system describes real physics better than SI, or that real laws are undefined before measurement (this is a rule of an engine);
- that the gravitational constant does not exist (G = 1 is a choice of units);
- that charge is mass, or current is mass flow;
- that the constants of Home, the fine-structure constant or the masses of particles are derived from the 3/2 law;
- that the start package is the only possible minimum;
- that the dimension table is original, or that the cells added in version 4 are new to science;
- that body periods are integer numbers of kiloseconds.

## 11. Changes since Version 3

- The system is the same: the start package, the conventions and the Home values are not changed.
- 96 quantities are added: 20 in §4 and 76 in Appendix A. They fill 22 cells that held no quantity of this system in version 3.
- Version 3 cited the SI Brochure for a dimensionless mole. The Brochure says the opposite; counting the mole is a convention of this system (5.7).
- Version 3 said that Bartini’s table was not available. It is reprinted in [22, p. 43] and is now compared in 5.4.
- Parallel works are named in §2 and 5.4 [25–28], and the statements about [11], [14] and [20] are made exact.
- The authors of [16], the title of [22] and the address of [15] are corrected; other entries are completed.

## Use of AI

Claude (Anthropic), used through Claude Code in December 2026, took part in the preparation of this version: it searched the literature, checked the references against their sources, computed and compared the added cells and the numerical checks with scripts, and drafted and translated text. The AI is not an author. The author set the direction of the work and is responsible for the content.

## Appendix A. Further 76 Quantities

These quantities are derived from §4 and the conventions of §5. Heat is given in the θ-form (5.2), magnetism in the ESU branch (5.5); in the Θ-form or in the Gaussian branch the cells are different. The mole is a count (5.7).

Symbols: L length, t time, V volume, M mass, F force, E energy, P power, p pressure, v velocity, a and g acceleration, ω angular velocity, ρ density, η dynamic viscosity, S entropy and C heat capacity of a body, c specific heat capacity, k thermal conductivity, f frequency, λ wavelength, N number of particles, n amount of substance. In A.4 and A.5, E is the electric field, R the electrical resistance, U voltage, I current, j current density, q charge.

Two cells have fractional powers, fracture toughness and thermal effusivity; they do not fall on the integer grid of §4. Permittivity keeps its SI definition, so its value is ε₀ = 1/(4π), and μ₀ = 4π/c². The gray and the sievert share a cell but are different quantities.

### A.1 Mechanics and Materials

| Quantity | Formula | LT |
| --- | --- | --- |
| Angular acceleration | ω/t | T⁻² |
| Jerk | a/t | L¹T⁻³ |
| Linear density | M/L | L²T⁻² |
| Specific volume | V/M | T² |
| Specific weight | ρ·g | L¹T⁻⁴ |
| Compressibility | 1/p | L⁻²T⁴ |
| Compliance | L/F | L⁻³T⁴ |
| Damping coefficient | F/v | L³T⁻³ |
| Second moment of area | L⁴ | L⁴ |
| Fracture toughness | p·√L | L^{5/2}T⁻⁴ |

### A.2 Fluids and Sound

| Quantity | Formula | LT |
| --- | --- | --- |
| Fluidity | 1/η | L⁻²T³ |
| Vorticity, shear rate | v/L | T⁻¹ |
| Circulation | v·L | L²T⁻¹ |
| Mass flux density | ρ·v | L¹T⁻³ |
| Permeability of a porous medium | η·v·L/p | L² |
| Hydraulic and acoustic resistance | p·t/V | L⁻¹T⁻³ |
| Sound intensity | P/L² | L³T⁻⁵ |
| Specific acoustic impedance | p/v | L¹T⁻³ |

### A.3 Heat (θ-form)

| Quantity | Formula | LT |
| --- | --- | --- |
| Heating rate | θ/t | L²T⁻³ |
| Thermal conductance | P/θ | L³T⁻³ |
| Thermal resistance | θ/P | L⁻³T³ |
| Thermal insulance | L²·θ/P | L⁻¹T³ |
| Volumetric heat capacity | C/V | T⁻² |
| Entropy density | S/V | T⁻² |
| Specific entropy | S/M | 1 |
| Volumetric heating | P/V | L²T⁻⁵ |
| Thermal effusivity | √(k·ρ·c) | L¹T^{−5/2} |

### A.4 Electricity

| Quantity | Formula | LT |
| --- | --- | --- |
| Surface charge density | q/L² | L¹T⁻² |
| Linear charge density | q/L | L²T⁻² |
| Conductance | 1/R | L¹T⁻¹ |
| Sheet resistance | U/I | L⁻¹T¹ |
| Charge mobility | v/E | T¹ |
| Electric dipole moment | q·L | L⁴T⁻² |
| Polarization, displacement D | q/L² | L¹T⁻² |
| Permittivity ε₀ | D/E | 1 |
| Electric flux | E·L² | L³T⁻² |
| Specific charge | q/M | 1 |
| Polarizability | q·L/E | L³ |
| Seebeck and Thomson coefficients | U/θ | 1 |
| Peltier coefficient | P/I | L²T⁻² |
| Hall coefficient | E/(j·B) | T² |

### A.5 Magnetism (ESU branch)

| Quantity | Formula | LT |
| --- | --- | --- |
| Field strength H, magnetization | I/L | L²T⁻³ |
| Magnetomotive force | I | L³T⁻³ |
| Vector potential | B·L | L¹T⁻¹ |
| Reluctance | I/(B·L²) | L¹T⁻² |
| Gyromagnetic ratio | I·L²/(M·r·v) | 1 |
| Poynting vector | E·H | L³T⁻⁵ |
| Magnetic diffusivity | R·L/μ₀ | L²T⁻¹ |

### A.6 Light

| Quantity | Formula | LT |
| --- | --- | --- |
| Radiant and luminous intensity | P/sr | L⁵T⁻⁵ |
| Spectral radiance per wavelength | P/(L²·λ) | L²T⁻⁵ |
| Spectral flux density per frequency (jansky) | P/(L²·f) | L³T⁻⁴ |
| Radiant and luminous exposure | E/L² | L³T⁻⁴ |
| Luminous energy | P·t | L⁵T⁻⁴ |
| Luminous efficacy | lm/W | 1 |
| Optical power, wavenumber | 1/L | L⁻¹ |

### A.7 Chemistry and Transport (the mole is a count)

| Quantity | Formula | LT |
| --- | --- | --- |
| Molality | n/M | L⁻³T² |
| Particle flux density | N/(L²·t) | L⁻²T⁻¹ |
| Catalytic activity (katal) | n/t | T⁻¹ |
| Reaction rate per volume | n/(V·t) | L⁻³T⁻¹ |
| Second-order rate constant | V/(n·t) | L³T⁻¹ |
| Molar mass | M/n | L³T⁻² |
| Molar energy, chemical potential | E/n | L⁵T⁻⁴ |
| Molar heat capacity, gas constant | E/(n·θ) | L³T⁻² |
| Molar volume | V/n | L³ |
| Faraday constant | q/n | L³T⁻² |
| Molar conductivity | V/(R·L·n) | L³T⁻¹ |

### A.8 Ionising Radiation

| Quantity | Formula | LT |
| --- | --- | --- |
| Activity (becquerel) | N/t | T⁻¹ |
| Dose rate | E/(M·t) | L²T⁻³ |
| Exposure (C/kg) | q/M | 1 |
| Cross-section | L² | L² |
| Particle fluence | N/L² | L⁻² |
| Specific activity | N/(t·M) | L⁻³T¹ |
| Linear stopping power | E/L | L⁴T⁻⁴ |

### A.9 Space

| Quantity | Formula | LT |
| --- | --- | --- |
| Hubble parameter | v/L | T⁻¹ |
| Specific power, heating per mass | P/M | L²T⁻³ |
| Mass-to-light ratio | M/P | L⁻²T³ |

## References

1. Colesnicenco, V. (2026). *Inverse 3/2 Law: Geometric Interpretation of Kepler's Third Law* (Version 3). Zenodo. https://doi.org/10.5281/zenodo.24017532
2. Colesnicenco, V. (2026). *General Architecture of the BaseReal-OS Hybrid Four-Layer Computational Model.* Zenodo. https://doi.org/10.5281/zenodo.22060040
3. Colesnicenco, V. (2026). *Geometrization of Physical Quantities: A Modification of Bartini’s LT-System Based on the Inverse 3/2 Law* (v1). Zenodo. https://doi.org/10.5281/zenodo.20788306
4. Landau, L. D., Lifshitz, E. M. (1987). *Fluid Mechanics*, 2nd ed. (Course of Theoretical Physics, Vol. 6). Oxford: Pergamon Press.
5. Oros di Bartini, R. (1965). Some relations between physical constants (in Russian). *Doklady Akademii Nauk SSSR*, 163(4), 861–864. The table of quantities is in: Bartini, R. O. (1966). Relations between physical quantities (in Russian). In *Problems of the Theory of Gravitation and Elementary Particles*, pp. 249–266. Moscow: Atomizdat; reprinted in [22], Table 1 on p. 43.
6. Brown, G. Burniston (1941). A new treatment of the theory of dimensions. *Proceedings of the Physical Society*, 53(4), 418–432. https://doi.org/10.1088/0959-5309/53/4/307
7. Mohr, P. J., Newell, D. B., Taylor, B. N., Tiesinga, E. (2025). CODATA recommended values of the fundamental physical constants: 2022. *Reviews of Modern Physics*, 97, 025002. https://doi.org/10.1103/RevModPhys.97.025002
8. BIPM (2019). *The International System of Units (SI)*, 9th edition, V4.01 (June 2026). https://doi.org/10.59161/AUEZ1291
9. Maxwell, J. C. (1873). *A Treatise on Electricity and Magnetism*, Vol. 1, Preliminary. Oxford: Clarendon Press.
10. Duff, M. J., Okun, L. B., Veneziano, G. (2002). Trialogue on the number of fundamental constants. *Journal of High Energy Physics*, 2002(03), 023. https://doi.org/10.1088/1126-6708/2002/03/023
11. Matsas, G. E. A., Pleitez, V., Saa, A., Vanzella, D. A. T. (2024). The number of fundamental constants from a spacetime-based perspective. *Scientific Reports*, 14, 22594. https://doi.org/10.1038/s41598-024-71907-0 (arXiv:2311.09249, 2023)
12. Gogberashvili, M. (2021). The energy meaning of Boltzmann’s constant. *Modern Physics Letters B*, 35(14), 2150235. https://doi.org/10.1142/S0217984921502353
13. Leff, H. S. (1999). What if entropy were dimensionless? *American Journal of Physics*, 67(12), 1114–1122. https://doi.org/10.1119/1.19094
14. Mashhoon, B. (2003). Gravitoelectromagnetism: A brief review. arXiv:gr-qc/0311030.
15. Bushuev, A. B. (2023). Trends of physical effects. https://cyberleninka.ru/article/n/trends-of-physical-effects
16. a) Oros di Bartini, R. L., Kuznetsov, P. G. (2010). Multiplicity of geometries and multiplicity of physics (in Russian). *Prostranstvo i Vremya [Space and Time]*, 1/2010, 45–50.
   b) Bolshakov, B. E. (2015). The Itigelov phenomenon and the problem of studying fundamental and applied properties of space-time. Part 2 (in Russian). *Prostranstvo i Vremya [Space and Time]*, 4(22), 93–105.
17. Peters, P. C. (1964). Gravitational radiation and the motion of two point masses. *Physical Review*, 136(4B), B1224–B1232. https://doi.org/10.1103/PhysRev.136.B1224
18. Universe Sandbox Wiki. *Temperature Calculation.* https://universesandbox.fandom.com/wiki/Temperature_Calculation (accessed 28 December 2026)
19. Tannock, M. (2023). *The Climate Model: Behind The Scenes.* SpaceEngine. https://spaceengine.org/articles/the-climate-model/
20. Carron, N. J. (2015). *Babel of Units: The Evolution of Units Systems in Classical Electromagnetism.* arXiv:1506.01951.
21. Aleinikov, A. G., Smarsh, D. A. (2020). Viva Di Bartini: Eleven new laws of conservation expanding physics for global strategic management and strategic development. *Business Management and Strategy*, 11(1), 1–16. https://doi.org/10.5296/bms.v11i1.16505
22. Maslov, A. N. (comp.) (2009). *Robert Oros di Bartini: Soviet Aircraft Designer, Theoretical Physicist, Philosopher. Papers on Physics and Philosophy* (in Russian). Moscow: Samoobrazovanie. ISBN 978-5-87140-286-3. Exposition of Brown’s paper [6]: pp. 203–221. https://www.krasnostup.com/wp-content/uploads/2019/09/Bartini.pdf
23. Chuev, A. S. (2012). On the system of physical quantities and the possibility of describing electromagnetic waves in material parameters (in Russian). *Academy of Trinitarism*, publ. 17200. Table 1. https://www.trinitas.ru/rus/doc/0231/008a/1098-chv.pdf
24. Kogan, I. Sh. *A system of quantities based on length L and time T: pro et contra* (in Russian). §§ 3.2, 6.3. http://www.kogan.iri-as.org/stat/LT_systems.pdf (accessed 28 December 2026)
25. a) Qiu, N. (2026). *The Minimalist Cosmological Equation: From the Q′-Reduced Dimensional Structure to Cosmological Distance Relations and Type Ia Supernova Tests.* Zenodo, 7 October 2026. https://doi.org/10.5281/zenodo.23217858
   b) Qiu, N. (2026). *Physical representation with two basic dimensions: exponent structures, physical connections, and candidate equation generation.* Zenodo, 28 November 2026. https://doi.org/10.5281/zenodo.24631382
26. Rajić, D. S. (2020). Compatibility between TRIZ contradiction matrix and LT-units system. *FME Transactions*, 48(2), 460–467. https://doi.org/10.5937/fme2002460R
27. Erokhov, I. V. (2012). The system of physical quantities of Robert Oros di Bartini (in Russian). *Academy of Trinitarism*, publ. 17235. Table on p. 5. https://www.trinitas.ru/rus/doc/0231/008a/1101-er.pdf
28. Wutke, A. (2023). From Newton to universal Planck natural units – disentangling the constants of nature. *Journal of Physics Communications*, 7(11), 115001. https://doi.org/10.1088/2399-6528/ad0090
29. Mohr, P. J., Shirley, E. L., Phillips, W. D., Trott, M. (2022). On the dimension of angles and their units. *Metrologia*, 59(5), 053001. https://doi.org/10.1088/1681-7575/ac7bc2
30. Quincey, P. (2021). Angles in the SI: a detailed proposal for solving the problem. *Metrologia*, 58(5), 053002. https://doi.org/10.1088/1681-7575/ac023f
31. QUDT.org (2026). *QUDT Ontologies: Quantity Kinds*, release 3.5.5. https://github.com/qudt/qudt-public-repo/releases/tag/v3.5.5
