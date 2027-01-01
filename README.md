# BaseReal-OS

**A universe built from two numbers.**
Every body is set by its radius **R** and its surface orbital period **T**. Mass, gravity, density, orbits, days and years follow from them through one law: Kepler's third law read as the **inverse 3/2 law**, P = T·(a/R)^{3/2}.

[![Play Genesis](https://img.shields.io/badge/▶_Play-Genesis-ffb84d?style=for-the-badge)](https://basereal-os.dev)
[![License: MIT](https://img.shields.io/badge/code-MIT-62d8ff?style=for-the-badge)](LICENSE)

| Body = two numbers | One law | No hidden constants |
|---|---|---|
| R (length) and T (time) | P = T·(a/R)^{3/2} | μ = 4π²R³/T², G = 1, ρ = 3π/T² |

BaseReal-OS is a space game in the browser where the physics is real. Most space games fake their orbits, and most physics software is not a game; this project sits in between. You build stars, planets and moons, and what you see — years, days, seasons, moons that stay or get lost — is real celestial mechanics, computed from two numbers per body. Every quantity is expressed in length and time only (an LT system, after Bartini). At galaxy scale the game borrows from astronomical observations and turns them into mechanics: it does not claim to explain them.

A one-person, independent project, built in spare time. The papers below are preprints, not peer-reviewed.

---

## New observation: Halving by Eye

Hold a pipe at arm's length, look at it at an angle and halve its **visible** length. The real pipe is not halved: the far part is longer, by exactly the ratio of the depths of its ends. The split becomes the golden section **0.382 : 0.618** when the far end is φ times deeper than the near end. With the near end one pipe-length away, that happens at **α = arccos(1/φ) = 51.83°**, and the pipe together with its depth forms a **Kepler triangle** (1 : √φ : φ). First noticed by eye, now made exact; to our knowledge not stated before.

Version 2 looks from the eye itself: a one-metre pipe, and one distance that changes. With the near end at **0.618 m** the eye and the two ends of the pipe form a **golden triangle**, at **0.786 m** a **Kepler triangle**, at **1 m** a **golden gnomon**. Each distance is √φ times the previous one, and all these eyes stand on one circle whose radius is the pipe. The extra cases were found by the curious AI assistant Claude, known here as Claude Anthropikovich.

[![Open demo](https://img.shields.io/badge/▶_Open-demo-ffb84d?style=for-the-badge)](https://vitalydecoder.github.io/BaseReal-OS/demo/halving-one-distance.html)
[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24728539-62d8ff?style=for-the-badge)](https://doi.org/10.5281/zenodo.24728539)

---

## Interactive demos

All demos are single HTML files: open them online or download and double-click.

| Demo | What it shows |
|---|---|
| **[Genesis](https://vitalydecoder.github.io/BaseReal-OS/demo/genesis.html)** | The main sandbox. Build stars, binary stars, planets, moons and moons of moons from R and T; real periods, seasons, axial tilt, Hill spheres. Pick the barycentre of a binary star and watch the pair from it; move the frame to put a neighbouring system in the shot; or let the guided demo build a world for you. Two modes: *Genesis* (guided) and *Limitless* (no limits, no undo: bodies leave orbit, bounce, collide). Nine languages (EN, DE, FR, IT, ES, RO, UA, TT, RU). |
| **[Genesis Force](https://vitalydecoder.github.io/BaseReal-OS/demo/genesis-force.html)** | A game of pushing, for one player: knock planets off their orbits, steal moons, send stars across the galaxy. Pull the arrow and the sight shows where the new orbit leads; name a target and it looks for the ways there, each with its price in km/s: one straight push, a weaker push past a planet, or no push at all, with a newly created planet or star that bends the way. The Solar System is home and cannot be touched; the playground is another system, with a red giant, eleven planets and thirty moons. For computers and tablets; nine languages (EN, DE, FR, IT, ES, RO, UA, TT, RU). |
| **[Kepler 3/2 tool](https://vitalydecoder.github.io/BaseReal-OS/demo/kepler-3-2-tool.html)** | Kepler's third law as geometry: arcs of radius n·R and length 2π/n^{3/2} show how far a body travels in one period T at each distance. |
| **[Day · Orbit](https://vitalydecoder.github.io/BaseReal-OS/demo/day-sync.html)** | One slider sets the length of the day t; the synchronous orbit follows it, r̃ = (t/T)^{2/3}. The formula shows the relation by the size of its letters, not by numbers. When the day shrinks to T, the orbit touches the surface and the equator becomes weightless. Eight languages (EN, DE, FR, ES, RO, UA, TT, RU). |
| **[Year · Spiral](https://vitalydecoder.github.io/BaseReal-OS/demo/year-spiral.html)** | 3D. How far the Earth travels in a year, by the theorem of Pythagoras. The Sun flies, the Earth circles it, and the year is a spiral on a paper tube. The tube unrolls into a sheet and the spiral becomes a straight line: a² + b² = c², where a is the circle round the Sun, b the path of the Sun and c the path of the Earth. At the real 230 km/s round the centre of the Galaxy: 0.94, 7.26 and 7.32 billion km. At the end of every year the sheet breaks into confetti. Simplified: the Sun and the Earth are drawn much larger, and the orbit stands square to the flight (really its plane is tilted about 60° to the path, which changes c by about 0.1 %). Nine languages (EN, DE, FR, IT, ES, RO, UA, TT, RU), phone-friendly. |
| **[Bernoulli's pipe](https://vitalydecoder.github.io/BaseReal-OS/demo/bernoulli-lt.html)** | 3D. Bernoulli's law P + ½ρv² = const as a night garden: a glass pipe feeds a row of fountains, and each one rises as high as the pressure under it. Squeeze the pipe: the water races, the fountains sink, and the word *pressure* inside the glass shrinks and turns from orange to light blue. Squeeze harder and the pipe starts to drink from the bowl below. Nine languages (EN, DE, FR, IT, ES, RO, UA, TT, RU), phone-friendly. |
| **[Sail · Pressure](https://vitalydecoder.github.io/BaseReal-OS/demo/sail-pressure.html)** | 3D. A sailboat beating to windward on a stormy sea; one slider sets the wind. The air rushes round the curved lee side of the sail and the pressure there falls (Bernoulli, the Coandă effect); on the windward side it rises. The word *pressure* is printed on both faces of the sail and turns with it: it grows to dark red on the windward face and shrinks to sky blue on the leeward one. The formula F ~ S · v² stands beside the scene, its letters growing with the force and the wind. Written in the LT system, like the rest of the project: no kilograms, the density of air is a squared rate (Gρ ≈ 8.2·10⁻¹¹ s⁻²) and pressure is measured in m²/s⁴. Rotate and zoom; nine languages (EN, DE, FR, IT, ES, RO, UA, TT, RU), phone-friendly. |
| **[The formula is the circuit](https://vitalydecoder.github.io/BaseReal-OS/demo/formula-circuit.html)** | 3D. Ohm's law I = U/R bent from one glowing wire: the charges run through the letters themselves, and the letter I is the filament of a lamp. U and R grow and shrink with the voltage and the resistance; too much current, and the lamp bursts. Nine languages (EN, DE, FR, IT, ES, RO, UA, TT, RU), phone-friendly. |
| **[Thunderstorm](https://vitalydecoder.github.io/BaseReal-OS/demo/storm.html)** | Ohm's law again, now as weather: the cloud gathers the voltage U, the air is the resistance R, and when the air gives way, the lightning is the current I. Nine languages (EN, DE, FR, IT, ES, RO, UA, TT, RU), phone-friendly. |
| **[The line to the city](https://vitalydecoder.github.io/BaseReal-OS/demo/power-line.html)** | 3D. Electric power P = U · I as a night line to a city. The power is the same, so the higher the voltage, the smaller the current, the colder the wires and the brighter the city. Lower the voltage, and the wires glow, sag and snap. Nine languages (EN, DE, FR, IT, ES, RO, UA, TT, RU), phone-friendly. |
| **[Paper · Fire](https://vitalydecoder.github.io/BaseReal-OS/demo/paper-fire.html)** | 3D. The geometry of a rocket nozzle, made by hand: paper circles with 1/8 or 1/16 cuts roll into cones, the cones stack, and the curve of an engine appears; the same arc turned outwards gives a bell. Then the engine runs, from the ground to space. Nine languages (EN, DE, FR, IT, ES, RO, UA, TT, RU), phone-friendly. |
| **[Halving by Eye 0: the pipe](https://vitalydecoder.github.io/BaseReal-OS/demo/halving-by-eye.html)** | 3D. The author's drawing of a steel pipe, the simplest of the three: halve its visible length and see how the real pipe divides. Rotate and zoom; the angle, the distance and the split follow what is on screen. One button, *51.83° · Kepler*, lights up the Kepler triangle. English and Russian. |
| **[Halving by Eye 1: one distance](https://vitalydecoder.github.io/BaseReal-OS/demo/halving-one-distance.html)** | 3D. A one-metre pipe lies still and the eye slides along a ruler; one dimension line changes, as on a drawing. At 0.618, 0.786 and 1 m the golden triangle, the Kepler triangle and the golden gnomon light up. A round window shows what the eye sees: always 0.5 and 0.5. English and Russian, phone-friendly. |
| **[Halving by Eye 2: golden rails](https://vitalydecoder.github.io/BaseReal-OS/demo/halving-golden-rails.html)** | For lovers of every digit after the decimal point. Thirteen golden points on one rail, each with its exact formula and ten digits, cut off and not rounded. English and Russian, phone-friendly. |
| **[Galaxy Booster](https://vitalydecoder.github.io/BaseReal-OS/demo/galaxy-booster.html)** | 3D. One booster at the heart of a young galaxy slowly releases stars; it turns slowly and its nozzle precesses, and a spiral galaxy with star clusters, nebulae and dust lanes grows from nothing. Rotate, zoom, fly into the core. Eight languages (EN, DE, FR, ES, RO, UA, TT, RU), phone-friendly. |

## Papers

Preprints on Zenodo. The English texts are in [`docs/`](docs/). The two papers on adaptive perception come as a pair on purpose: one starts from perception, the other from rendering.

| Paper | Text | DOI |
|---|---|---|
| Inverse 3/2 Law: a geometric interpretation of Kepler's third law | [PDF](docs/Inverse-3-2-Law.pdf) | [10.5281/zenodo.19799606](https://doi.org/10.5281/zenodo.19799606) |
| LT-System v4: a minimal start and many directions | [PDF](docs/LT-System-v4.pdf) · [MD](docs/LT-System-v4.md) | [10.5281/zenodo.25718606](https://doi.org/10.5281/zenodo.25718606) |
| General Architecture of the BaseReal-OS Hybrid Four-Layer Computational Model | [MD](docs/General-Architecture-4-Layer.md) | [10.5281/zenodo.22060039](https://doi.org/10.5281/zenodo.22060039) |
| Duet of Algorithms: a two-process architecture of threshold transitions (v2.0) | [MD](docs/Duet-of-Algorithms.md) · [code](code/duet-vix-replication/) | [10.5281/zenodo.20804271](https://doi.org/10.5281/zenodo.20804271) |
| Adaptive Perception and Lazy Rendering | [MD](docs/Adaptive-Perception-Lazy-Rendering.md) | [10.5281/zenodo.21283080](https://doi.org/10.5281/zenodo.21283080) |
| Adaptive Perceptual Resolution: a relative information scale for living systems | [MD](docs/Adaptive-Perceptual-Resolution.md) | [zenodo.org/records/20376632](https://zenodo.org/records/20376632) |
| Halving by Eye v2: a perspective characterization of the Kepler triangle, and why the far half is bigger | [PDF](docs/Halving-by-Eye.pdf) · [PDF in Russian](docs/Halving-by-Eye-RU.pdf) · demos [0](https://vitalydecoder.github.io/BaseReal-OS/demo/halving-by-eye.html), [1](https://vitalydecoder.github.io/BaseReal-OS/demo/halving-one-distance.html), [2](https://vitalydecoder.github.io/BaseReal-OS/demo/halving-golden-rails.html) | [10.5281/zenodo.24728539](https://doi.org/10.5281/zenodo.24728539) |
| Galaxy Booster v2: growing a spiral galaxy from one rotating, precessing source | [PDF](docs/Galaxy-Booster.pdf) · [MD](docs/Galaxy-Booster.md) · [code](code/galaxy-booster/) | [10.5281/zenodo.24406046](https://doi.org/10.5281/zenodo.24406046) |
| We Reinvented the Bicycle, and It Flies: two rocket nozzles from paper circles | [PDF](docs/Paper-Nozzle.pdf) · [PDF in Russian](docs/Paper-Nozzle-RU.pdf) · [demo](https://vitalydecoder.github.io/BaseReal-OS/demo/paper-fire.html) | [10.5281/zenodo.25657194](https://doi.org/10.5281/zenodo.25657194) |

![The 3/2 tail: arcs 2π/n^{3/2} turn into the inverse-square law](assets/inverse-3-2-tail.svg)

## Reproducibility

- [`code/duet-vix-replication/`](code/duet-vix-replication/) — one Python script reproduces every number in Section 8 of *Duet of Algorithms* (VIX spikes 1990–2026, surrogate tests).
- [`code/galaxy-booster/`](code/galaxy-booster/) — the numbers and Figure 2 of *Galaxy Booster v2* (Python, no dependencies). Figures 1, 3–5 are frames of the demo opened with links such as `demo/galaxy-booster.html#t=150&view=core`.
- Genesis computes everything from R and T at run time; the Solar System is built from measured radii and GM values, so its years, months and days come out real.

## Roadmap

| Stage | Status |
|---|---|
| **01 Sandbox** — build bodies from R and T, real celestial mechanics in the browser | open: [Genesis](https://basereal-os.dev), [Genesis Force](https://vitalydecoder.github.io/BaseReal-OS/demo/genesis-force.html) |
| **02 Founders** — an interactive universe: ignite stars, push planets, send stars across the galaxy; school universes — a teacher runs a closed server for the class, and each graduating class leaves its universe and its chronicle to the next | design |
| **03 Miners** — real matter: dig into planets; matter is defined by what players need for cities and ships | concept |
| **04 State registry** — a universe that keeps a registry of states and computes only what is observed | concept |

## Status and limitations

- The physics core is classical Newtonian gravity rewritten in length and time. It reproduces known orbits; it does not claim new physics.
- The Galaxy Booster is a game mechanic inspired by observations (stars ejected by central black holes, star formation in outflows), not a model of real galaxies.
- Genesis moves bodies along analytic orbits ("on rails"), not by N-body integration. Genesis Force does the same: a push puts a body on a new orbit, and a close pass by a planet turns its path as in the patched-conic method.

## Cite

See [`CITATION.cff`](CITATION.cff), or use the DOI of the paper you rely on.

## License

Code: [MIT](LICENSE). Papers: as stated on their Zenodo records.

**Author:** Vitali Colesnicenco · [basereal-os.dev](https://basereal-os.dev) · [github.com/VitalyDeCoder/BaseReal-OS](https://github.com/VitalyDeCoder/BaseReal-OS)
