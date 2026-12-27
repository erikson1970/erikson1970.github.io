# Build prompt: Expanding Sphere Redshift Lab

**Status: final for version 1.** No open questions. Gravity is deferred to version 2 (section 14); do not build it now.

## 1. Goal

Build a single-page interactive simulator of a two-dimensional universe: the *surface* of an expanding sphere. Six particles stand in for galaxies, one in the center (C) and five around it (G1 to G5), unevenly spaced, with different masses and some sideways motion. They start bunched together and separate for two independent reasons:

1. each galaxy's own initial velocity across the surface (peculiar velocity);
2. the growth of the sphere itself (expansion).

The page must show, as seen by two different observers, each galaxy's relative velocity and redshift z, and how much of each comes from motion and how much from expansion.

The visitor should leave understanding that redshift accumulates while light is in transit, and that recession "velocity" can exceed c although nothing outruns light locally. They should also see that every galaxy sees the others recede, so the center is not special, and that each observer has an edge to what it can see.

## 2. Where it goes

Repo: `erikson1970/erikson1970.github.io`.

- **Branch from `main`, not `master`.** GitHub's default branch is `master`, which is far behind the live site, so a fresh clone starts on the wrong one.
- Read root `AGENTS.md` first and follow its branch, issue-tracking and milestone-review process. Work on `feature/expanding-sphere`. Do not merge to `main` without Leif's approval.
- New section:
  - `projects/cosmology/index.html` and `README.md`: section index, copying the structure of `projects/exotic-heat-engines/`
  - `projects/cosmology/expanding-sphere/index.html`: the simulator
- Add a project card to the root `index.html`, and update the root `README.md` and the section list in `AGENTS.md`.

Match the existing simulators (use `projects/exotic-heat-engines/thermoacoustics/index.html` as the reference):

- one self-contained HTML file, with inline CSS and plain JavaScript;
- Canvas 2D; no framework, build step, backend or 3D library;
- Barlow, Barlow Condensed and JetBrains Mono from Google Fonts, the only external requests.

## 3. Units and parameters

The initial sphere radius is the unit of length: `R0 = 1`. Time is in units of `T`; at 1x playback, 1 T = 2 seconds of real time.

| Symbol | Meaning | Default | Range |
|---|---|---|---|
| `kappa` | Speed of light, in initial circumferences per T. `c = 2*pi*R0*kappa` | 0.10 | 0.02 to 1 |
| `beta0` | Base peculiar speed of the outer galaxies, as a fraction of c | 0.30 | 0 to 0.95 |
| `H0` | Initial expansion rate, per T | 0.5 | 0 to 2 |
| `theta0` | Base angular distance from C to the outer galaxies, in radians | 0.25 | 0 to 0.6 |
| `law` | Expansion law (section 4) | Accelerating | 4 choices |
| `drag` | Peculiar velocity decays as space expands (section 5) | on | on / off |

`c` stays fixed for the whole run while the sphere grows. Show the derived ratio `H0*R0/c` beside the sliders: it says how strongly expansion competes with light.

**Starting arrangement.** Default values, in a collapsed editable table:

| Galaxy | Bearing from C | Distance (x theta0) | Speed (x beta0) | Heading offset | Mass |
|---|---|---|---|---|---|
| C | - | 0 | 0 | - | 2.0 |
| G1 | 0° | 1.00 | 1.0 | +20° | 1.0 |
| G2 | 62° | 1.35 | 0.8 | -35° | 2.5 |
| G3 | 151° | 0.80 | 1.2 | +50° | 0.6 |
| G4 | 214° | 1.20 | 1.1 | -15° | 1.6 |
| G5 | 297° | 1.60 | 0.7 | +30° | 0.3 |

Heading offset is measured from "directly away from C", positive toward increasing bearing: 0° is purely radial, 90° purely sideways, 180° straight at C. Three buttons: **Default**, **Reshuffle** (seeded random), and **Regular pentagon** (72° spacing, all factors 1, no offset, equal masses). Clamp individual speeds to 0.98c and distances to 3.0 radians.

## 4. Expansion

The radius is `R(t) = R0 * a(t)`. All laws have `a(0) = 1` and an initial rate of `H0`. Three have direct formulas:

| Law | a(t) | eta(t), the angle light can cover from 0 to t |
|---|---|---|
| Coasting | `1 + H0*t` | `(c/(H0*R0)) * ln(1 + H0*t)` |
| Decelerating | `(1 + 1.5*H0*t)^(2/3)` | `(2c/(H0*R0)) * ((1 + 1.5*H0*t)^(1/3) - 1)` |
| Accelerating | `exp(H0*t)` | `(c/(H0*R0)) * (1 - exp(-H0*t))` |

For `H0 = 0`, these three use `a = 1` and `eta = c*t/R0`.

**Recollapsing** is the cycloid of a closed, matter-filled universe. With `h = H0*R0/c`, it is parametrized by an angle `psi`:

- start: `psi0 = 2*atan2(1, h)`; maximum size: `a_max = 1 + h^2`
- `a = (a_max/2) * (1 - cos psi)`
- `t = (a_max*R0/(2c)) * [(psi - sin psi) - (psi0 - sin psi0)]`; solve for `psi` by bisection or safeguarded Newton
- `eta = psi - psi0`, exactly
- turnaround is at `psi = pi`, the Big Crunch at `psi = 2*pi`

It needs no extra slider, because `H0` and `c` set the turnaround time. Limit `H0` to at least 0.05 for this law. At the defaults, turnaround is at t = 3.01 and the crunch at t = 7.10. Mark both on the time scrubber and pause at `a = 0.05`. With drag on, contraction speeds peculiar motion back up; the section 5 formula already does this.

The expansion law is prescribed, not derived from the galaxies' mass, and the galaxies do not attract each other. State this on the page.

Pause automatically and say why when `a(t)` reaches 1000.

## 5. Galaxy motion

- C stays at the pole with zero peculiar velocity.
- G1 to G5 start from the arrangement in section 3. Each follows a great circle set by its starting point and heading.
- With drag on, momentum falls as the universe grows: `p = p0/a`, where `p0 = beta0/sqrt(1 - beta0^2)` and `beta(t) = p/sqrt(1 + p^2)`.
- With drag off, `beta(t) = beta0`. Label this "not physical, for comparison".
- Angular distance covered along that great circle grows at `beta(t)*c/R(t)`. Integrate to a relative error below 1e-6, independent of frame rate.

`theta0 = 0` is allowed: all six start at exactly one point. In that case expansion alone can never separate them, because it only stretches distances that already exist.

## 6. Mass

Mass sets how bright a galaxy is, and nothing else: luminosity `L` is proportional to mass. It drives the flux in the sky views (section 10) and, more gently, the dot size on the sphere (area proportional to mass, with a minimum size that is easy to tap). It has no effect on motion in version 1.

Keep the motion code behind one function that returns each galaxy's position and velocity at time t, so that version 2 can replace the great-circle formula with a stored trajectory.

## 7. Relative velocity (now)

For a pair separated by great-circle angle `theta` at time t:

- proper distance `D = R*theta`
- expansion part `v_exp = (dR/dt)*theta`
- motion part `v_pec` = the rate of separation from both galaxies' own velocities, projected onto the great circle joining them
- total `dD/dt = v_exp + v_pec`

Display velocities as multiples of c. The total may exceed 1. When it does, mark it with a short note and do not clamp it.

## 8. Redshift (what an observer sees)

Compute z from light that actually travelled, not from the velocity at this instant.

For an observer O at time `t_o` and a source S:

1. **Find the emission time** `t_e`, the root of `eta(t_o) - eta(t_e) = angle(S at t_e, O at t_o)`. It is unique because galaxies move slower than light, so bisection on `[0, t_o]` works. If light emitted at t = 0 has not arrived yet, show "no light yet".
2. **Expansion factor:** `E = a(t_o)/a(t_e)`.
3. **Doppler factors:** let `k` be the unit direction the light travels along the great circle, taken as a tangent at each end. Velocities are in units of c.
   - source: `Ds = gamma_s * (1 - beta_s·k)` at `t_e`
   - observer: `Do = 1 / (gamma_o * (1 - beta_o·k))` at `t_o`
4. **Total:** `1 + z = E * Ds * Do`.

Because the factors multiply, compute the split between expansion and motion from logarithms: `ln E` against `ln(Ds*Do)`.

Use only the direct image. Ignore light that goes the long way round the sphere.

A galaxy moving sideways is still slightly redshifted by time dilation (`gamma_s`). The formula above includes this.

## 9. The observable universe

Drawn for C by default, with a switch to the selected outer galaxy.

**Main line: edge of the observable universe.** A circle on the sphere at angle `eta(t)` around the observer, or no line and the label "whole universe visible" once `eta(t) >= pi`. Shade everything beyond it. In conformal angle it only ever moves outward, whether the sphere is expanding or contracting.

**What enters, and when.** The first light to arrive left at t = 0, so a galaxy becomes visible when the line reaches its **starting position**, not its current one. Mark each starting position with a small hollow ring and flash it on first light. Until then, draw the galaxy's dot as an outline labeled "not yet seen".

Consequences the page must get right:

- A source's own velocity never changes *when* it is first seen, only its z. The observer's own motion can change it.
- Coasting and Decelerating: every galaxy is seen eventually.
- Accelerating: `eta` never exceeds `c/(H0*R0)`, which is 1.257 rad (72°) at the defaults. Anything that starts farther from C is never seen by C.
- Recollapsing: light covers 77° by turnaround and 257° by the crunch at the defaults, so everything is seen, some of it only during the collapse.

**Two optional lines, off by default:**

- *Recession at light speed* (Hubble distance): angle `c/|dR/dt|`. Galaxies can cross it in either direction, and C can see galaxies beyond it.
- *Point of no return* (event horizon): angle `eta(end) - eta(t)`, for Accelerating and Recollapsing only, hidden when it is pi or more. Light leaving a galaxy beyond it now will never arrive, though older light may still be arriving.

## 10. Display

**Sphere view (main canvas)**
- A shaded sphere with a latitude/longitude grid fixed to the expanding surface, drag to rotate, galaxies as labeled dots, those on the far side dimmed.
- Toggle: *True size* (the sphere grows, and the camera eases back when needed with a visible scale bar) or *Fixed size* (sphere constant, showing only motion across the grid).
- For the selected pair, draw the great circle between them, and a "ghost" where the source was when its light was emitted.
- Animate a pulse along the light path whose color shifts and wavelength stretches in proportion to 1 + z.

**Controls:** play/pause, reset, time scrubber, speed, the section 3 parameters, and presets.

**Two observers, side by side**

The left panel is the view from C. The right panel is the view from an outer galaxy, G1 by default, selectable G1 to G5. On narrow screens they stack. Each panel has:

- **Sky dial:** the observer in the middle, the other five placed by the direction their light arrives from and the distance they had when it left, colored by z and labeled with its value. This shows what the observer sees, not where things are now.
- **Sky history:** a flat 2D waterfall plot with bearing on the x-axis (0 to 360°) and time on the y-axis, running down. Each galaxy leaves a track that starts at first light, colored by z, with brightness showing flux on a log scale. Do not duplicate or pad the edges to show the wraparound: a track that crosses 0°/360° leaves one side and reappears on the other, with no line drawn across the plot. Hovering or tapping gives time, bearing, z, flux and emission time. The time scrubber moves a cursor line on both panels.
- **Readout:** for each of the five, D now, `v_exp`, `v_pec`, total velocity, emission time, z, and a stacked bar splitting z into expansion and motion. Clicking a galaxy selects it in the sphere view.

**Sky details**

- *Bearing:* use a reference direction carried along with the observer by parallel transport. For the outer galaxies 0° starts toward C; for C it starts toward G1.
- *Aberration:* a moving observer sees sources shifted toward its direction of travel. If `alpha` is the angle between its velocity and the source direction, use `cos(alpha') = (cos(alpha) + beta_o) / (1 + beta_o*cos(alpha))`.
- *Flux in two dimensions:* `F = L / (2*pi*R(t_o)*sin(theta) * E^2 * Ds^3 * Do^2)`, where `theta` is the angle the light travelled. Clamp near `theta = 0` and `theta = pi`; the brightening toward `pi` is real, because a sphere refocuses light at the opposite point.

**Shared charts**, with C and the outer observer distinguished by marker shape as well as color:

1. **Hubble diagram:** z against current distance D, one point per observed galaxy. This is the main chart.
2. **z against time**, with z = 0 marked and blueshift shaded below it. On the Recollapsing law, mark turnaround.
3. **z against current velocity**, with two reference curves: `z = v/c`, and special-relativity Doppler for v < c.

**What to notice:** one caption under the charts that changes with the settings:

- *Nobody is the center.* In an expanding universe the outer galaxy also sees the others recede, though a neighbor moving its way can show little redshift or even a blueshift.
- *Expansion only:* both observers' points fall on the same curve.
- *Motion only:* they do not. In the default arrangement with `H0 = 0`, at t = 4, G1 sees G2 slightly blueshifted (z = -0.009) and G4 strongly redshifted (0.920).
- *First light:* C sees galaxies in order of starting distance; a moving observer may not (corrected in the Milestone 19 review). At the defaults G1 sees G2 first (t = 0.57), then C, G5, G3 and finally G4 (t = 1.55).
- *Recollapse:* redshift outlives expansion. See preset 6.

**Presets**
1. Motion only: `H0 = 0`, law = Coasting
2. Expansion only: `beta0 = 0`
3. Both (the defaults)
4. One point, no motion: `theta0 = 0`, `beta0 = 0`; nothing ever separates
5. Coasting from one point: regular pentagon, `theta0 = 0`, `beta0 = 0.5`, law = Coasting; C's z never changes
6. Recollapse: regular pentagon, law = Recollapsing. The sphere turns around at t = 3.01, but G1 still sees all five galaxies redshifted until t = 5.26. The nearer ones turn blue first, and the far pair not until t = 5.95
7. Found during the collapse: law = Recollapsing, G5 at rest 1.5 rad from C. C first sees it at t = 3.42, after the turnaround at 3.01
8. Never seen: law = Accelerating, G5 starts 1.5 rad from C and heads straight at it at 0.9c. Its dot ends up 0.71 rad from C, well inside the 1.257 rad line, yet its light never arrives

**Explanation:** a short collapsible "How this works" section with the equations above and the limits: no gravity, prescribed expansion, 2D surface only, and nothing exists inside or outside the sphere.

## 11. Quality

- Works from 360 px wide to desktop, with touch and keyboard operation, visible focus, and light and dark themes.
- Color is never the only signal; redshift also shows as a number.
- Honors `prefers-reduced-motion` by starting paused.
- Holds 60 fps on an ordinary laptop. The physics functions are pure and separate from drawing.

## 12. Acceptance tests

Put the physics tests behind `?test=1`, printing pass or fail to the page. Tolerance is 1e-4 absolute. All use `kappa = 0.1` and drag on. The first table uses the regular pentagon. `O <- S` means observer O sees source S.

| Law | H0 | theta0 | beta0 | t | Pair | z |
|---|---|---|---|---|---|---|
| any except Recollapsing | 0 | 0.25 | 0.3 | 3 | C <- G1 | 0.36277 |
| Coasting | 1 | 0 | 0.5 | 1, 3, 6 | C <- G1 | 0.73205 each time |
| Coasting | 1 | 0.25 | 0.3 | 1, 3, 6 | C <- G1 | 1.02872 each time |
| Coasting | 1 | 0.25 | 0.3 | 3 | G2 <- G1 | 1.26633 |
| Decelerating | 1 | 0.25 | 0.3 | 3 | C <- G1 | 0.67100 |
| Decelerating | 1 | 0.25 | 0.3 | 3 | G1 <- C | 0.67886 |
| Accelerating | 1 | 0.25 | 0.3 | 1 | C <- G1 | 1.86015 |
| Accelerating | 1 | 0.25 | 0.3 | 1 | G2 <- G1 | 2.17823 |
| Accelerating | 1 | 0.5 | 0 | 1 | C <- G1 | no light yet |
| Accelerating | 1 | 0.5 | 0 | 3 | C <- G1 | 15.98356 |
| Recollapsing | 0.5 | 0.25 | 0.3 | 2 | C <- G1 | 0.40984 |
| Recollapsing | 0.5 | 0.25 | 0.3 | 2 | G1 <- G3 | 1.10542 |
| Recollapsing | 0.5 | 0.25 | 0.3 | 5.7 | C <- G1 | -0.08017 |
| Recollapsing | 0.5 | 0.25 | 0.3 | 5.7 | G1 <- G2 | -0.08847 |
| Recollapsing | 0.5 | 0.25 | 0.3 | 5.7 | G1 <- G3 | 0.08113 |

For the Accelerating row at t = 1, C <- G1 also has D = 0.9056, `v_exp` = 1.4413c and `v_pec` = 0.1149c.

The two constant Coasting rows are an exact check, not a coincidence. Along a line through C, a coasting universe is flat spacetime in disguise, so with drag on, `1 + z = exp(theta0*H0*R0/c) * sqrt((1+beta0)/(1-beta0))` at all times. An error in emission time, drag or Doppler will break it.

For Recollapsing at these settings, also check `a_max` = 1.63326, turnaround at t = 3.01373 and crunch at t = 7.09688.

**Default arrangement** (`theta0 = 0.25`, `beta0 = 0.3`, `H0 = 0.5`, t = 3):

| Law | C <- G1 | C <- G4 | G1 <- C | G1 <- G4 |
|---|---|---|---|---|
| Accelerating | 1.77997 | 2.12028 | 1.70025 | 4.36893 |
| Decelerating | 0.52419 | 0.62603 | 0.52814 | 1.57889 |

**First light**, for a source starting 1.5 rad from C with `H0 = 0.5`: Coasting t = 4.5983, Decelerating 4.0956, Recollapsing 3.4176, Accelerating never. Each must be identical for a source at rest, one heading straight at C at 0.9c, and one heading straight away at 0.9c.

Also check that `beta0 = 0` gives a motion part of exactly zero, and that `theta0 = 0, beta0 = 0` gives D = 0 at all times (display z as "n/a").

## 13. Decisions

| Topic | Decision |
|---|---|
| Starting point | Galaxies start bunched around one spot on a sphere that already has radius R0 |
| Redshift | What a telescope would measure, including light travel time |
| Initial velocities | Fade as space expands, with an off switch for comparison |
| Expansion laws | Coasting, decelerating, accelerating, recollapsing |
| Site location | New "Cosmology" section |
| Observers | C and one outer galaxy, side by side; no all-pairs table |
| Arrangement | Uneven spacing, masses and headings by default; regular pentagon available |
| Observable universe | Edge drawn for C, with two optional extra lines |
| Sky over time | Flat 2D waterfall, bearing on x and time on y, for each observer; no wraparound aids |
| Mass | Sets brightness only; gravity deferred to version 2 |

## 14. Version 2: gravity (do not build yet)

Recorded so the idea is not lost. When this section is taken up, file it in `ISSUES.md` first.

- Add a gravity slider `g`, default 0 (off), range 0 to 0.1. At `g = 0`, results must match version 1.
- Each galaxy's `p` becomes a tangent vector. It changes at the rate below, summed over the other galaxies j and directed toward j along the great circle: `g * m_j * sin(theta) / (1 - cos(theta) + eps^2/(2a^2)) / (2a)`, with `eps = 0.03`. This is Gauss's law on a sphere with the uniform background subtracted, softened at close range. It is Newtonian and does not change the expansion law.
- C moves too. Integrate all six together with a fixed step of at most 0.002 T, store the trajectories, and look up past positions from them for the redshift calculation. Because C moves, the observable-universe edge must follow its current position.
- Drag is always on when gravity is on.
- Preset, "Gravity against expansion": `g = 0.05`, law = Accelerating. In a rough prototype, G1 and G2 fell in and stayed with C up to t = 5 while G3, G4 and G5 were carried away.
