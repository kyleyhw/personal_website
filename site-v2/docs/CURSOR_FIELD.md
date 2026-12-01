# Cursor glyph field

`src/components/CursorGlyphField.astro` draws an animated field of
monospace glyphs behind the page. A slow "fluid" pattern of character
density drifts across the whole screen; around the cursor, characters
shimmer (re-draw at random) and tint toward the accent colour, leaving a
wake that spreads and fades. The intro screen shows the field at full
strength; behind the reading content the background flow is damped and
the shimmer is capped at half opacity so body text stays legible.

```
  ·  ·  :  -  +  *  +  -  :  ·  ·        background flow F: density ramp
  ·  :  -  +  *  *  +  -  :  ·            drifting in curled bands
  :  -  +  [  %  1  &  +  -  :  ·
  -  +  {  #  0  >  $  /  +  -  :         cursor wake E: random code-like
  -  +  ~  @  ▲  \  }  =  +  -  :         glyphs, orange near the cursor,
  :  -  +  <  ]  ^  +  -  :  ·            fading and diffusing behind it
```

Every grid cell $(i,j)$ at position $\mathbf{x}_{ij}$ (spacing $h$ px)
is driven by two scalar fields.

## Background flow

The flow is a domain-warped interference pattern. With
$u = x/L,\ v = y/L$ and $w = \omega t$, one layer is

$$
u' = u + a\sin(2\pi\cdot 0.7\,v + 0.6w),\qquad
v' = v + a\sin(2\pi\cdot 0.9\,u - 0.5w)
$$

$$
F_1(u,v,w) = \tfrac12 + \tfrac12\,\sin(2\pi u' + w)\,\cos(2\pi v' - 0.8w) \in [0,1].
$$

Without the warp, $F_1$ is a rigid lattice of blobs translating
diagonally. Displacing each coordinate by a sinusoid of the *other*
coordinate bends the level sets into drifting, curling bands — the
appearance of slowly advected dye, at the cost of a few `sin` calls per
cell instead of a Navier–Stokes solve. A second layer, rotated by
$\theta \approx 37^\circ$ ($\cos\theta = 0.8$, $\sin\theta = 0.6$),
scaled to $0.62L$ and running $1.3\times$ faster, breaks the regularity
of the band spacing:

$$
F = 0.6\,F_1(u, v, w) + 0.4\,F_1\!\left(\tfrac{R_\theta(u,v)}{0.62} + \delta,\ 1.3w\right).
$$

$F$ is quantised into an 8-level density ramp
`[" ", " ", "·", "·", ":", "-", "+", "*"]` with increasing opacity. The
two blank levels leave about a quarter of the cells empty, so the bands
read as shapes rather than as uniform texture.

## Cursor wake

The wake is a dye field $E$ obeying diffusion with decay and a source,

$$
\partial_t E = D\nabla^2 E - \frac{E}{\tau} + S,
$$

integrated with explicit (forward) Euler on the glyph grid using the
5-point Laplacian:

$$
E^{n+1}_{ij} = e^{-\Delta t/\tau}\Big[E^n_{ij} + \kappa\big(E^n_{i+1,j} + E^n_{i-1,j} + E^n_{i,j+1} + E^n_{i,j-1} - 4E^n_{ij}\big)\Big] + S^n_{ij},
\qquad \kappa = \frac{D\,\Delta t}{h^2}.
$$

Von Neumann analysis of the explicit 2-D diffusion step gives the
amplification factor $g(k) = 1 - 4\kappa\left[\sin^2(k_xh/2) + \sin^2(k_yh/2)\right]$,
which satisfies $|g| \le 1$ for all wavenumbers iff $\kappa \le 1/4$.
The code uses $\kappa = 0.06$: each step adds $2\kappa h^2$ to the
per-axis variance, so over the ~20 frames of a moving wake it spreads by
$\sigma_d \approx \sqrt{2\kappa n}\,h \approx 1.5$ cells — enough to
look fluid without bloating the wake. The decay is applied as
$e^{-\Delta t/\tau}$ with the measured frame time $\Delta t$, so the
wake fades in the same wall-clock time on 60 Hz and 120 Hz displays.

The decay time depends on cursor speed,

$$
\tau(|\mathbf{v}|) = \tau_\text{idle} + (\tau_\text{move} - \tau_\text{idle})\min\!\big(1, |\mathbf{v}|/v_\text{ref}\big),
$$

short while the cursor moves (a compact trail) and long once it rests,
so a stopped cursor's wake fades out gently instead of vanishing.
Grid edges use clamped neighbours (zero-flux boundary).

The source is a Gaussian stamp at the smoothed cursor position
$\mathbf{p}$, truncated at $3\sigma$ (which retains $1 - e^{-9/2}
\approx 98.9\%$ of a 2-D Gaussian's mass), with strength proportional
to cursor speed $|\mathbf{v}|$:

$$
S_{ij} = s_1\min\!\big(1, |\mathbf{v}|/v_\text{ref}\big)
\exp\!\left(-\frac{|\mathbf{x}_{ij} - \mathbf{p}|^2}{2\sigma^2}\right),
\qquad E \leftarrow \min(E, E_\text{max}).
$$

A resting cursor therefore injects nothing. Pointer events whose screen
coordinates have not changed are discarded, so scrolling under a still
mouse (which can fire synthetic pointer events) never re-lights the
wake. For a Gaussian peak $E_0$ the visible radius is
$\sigma\sqrt{2\ln(E_0/\varepsilon)}$ — about 40 px with the values
below.

The cursor position itself is low-pass filtered with time constant
60 ms, $\mathbf{p} \leftarrow \mathbf{p} + (1 - e^{-\Delta t/0.06})(\mathbf{p}_\text{raw} - \mathbf{p})$,
and $\mathbf{v}$ is the finite difference of the filtered position.

## Shimmer

A cell with $E > \varepsilon$ is drawn from a code-like character set
(`01<>/\{}[]=+*#%&$@~^`) instead of the density ramp. Each frame its
character is replaced with probability

$$
P_\text{swap} = 1 - e^{-rE\,\Delta t},
$$

i.e. swaps form a Poisson process with rate $rE$: hot cells near the
cursor flicker quickly, cooling cells settle. Colour is interpolated
linearly from the ink colour to the accent with mixing weight
$\min(1, 1.4E)$, and opacity rises as $\min(\text{cap}, 0.12 + 0.85E)$.

## Rendering

- **Glyph atlas.** Every distinct sprite (7 ramp glyphs, plus 21
  shimmer characters × 8 quantised energy levels) is rasterised once
  into an offscreen canvas with its colour and opacity baked in, and
  rebuilt only when the theme, device-pixel ratio or web fonts change.
  Frames are composed with `drawImage` blits at integer device-pixel
  positions, which keeps glyphs crisp.
- **Incremental background.** The background layer lives on its own
  offscreen canvas. Each frame recomputes every cell's ramp level
  (about 0.6 ms of arithmetic for ~4k cells) but clears and re-blits
  only cells whose level changed. The flow cycle is ~29 s, so a few
  percent of cells change per frame. Hot cells are blank on this layer
  and drawn on top.
- **Measured cost.** In headless Chromium (software rendering,
  1440 × 900), the animation callback takes a median 2.1 ms (p95
  4.5 ms) at device-pixel ratio 1 and 2.7 ms at ratio 2, within a
  16.7 ms frame budget.
- **Visibility.** Only the visible variant renders (intro while the
  welcome screen is up, ambient afterwards); hidden tabs stop the loop.
  `prefers-reduced-motion: reduce` draws a single static frame of the
  flow with no shimmer.

## Constants

| Constant | Value | Reason |
|---|---|---|
| `SPACING` | 18 px | Dense enough to read as a field; ~4k cells at 1440 × 900. |
| `FONT_PX` | 11.5 px | ≈ 0.64 × spacing leaves visible gaps between glyphs. |
| `FLOW_L` | 340 px | Band wavelength: ~4–5 bands across a laptop screen. |
| `FLOW_WARP` $a$ | 0.28 | Above ~0.35 the bands tear into noise; below ~0.15 they look rigid. |
| `FLOW_OMEGA` $\omega$ | 0.22 rad/s | Cycle $2\pi/\omega \approx 29$ s: drifting, not pulsing. |
| `KAPPA` $\kappa$ | 0.06 | Stable ($\le 1/4$); limits diffusive spread to ~1.5 cells over a wake's life. |
| `TAU_MOVE`, `TAU_IDLE` | 0.35 s, 1.2 s | Short trail while moving; after the cursor stops, a peak of ~0.3 decays to the 0.05 threshold in $1.2\ln 6 \approx 2$ s. |
| `SIGMA` $\sigma$ | 18 px | Source radius ≈ 1 cell. |
| `SRC_SPEED` $s_1$ | 0.3 | Source per frame at $v_\text{ref}$; zero when the cursor rests. |
| `V_REF` | 900 px/s | Speed at which the source (and the short decay time) saturates. |
| `E_MAX` | 0.9 | Caps the peak, which bounds the visible radius. |
| `SHIMMER_RATE` $r$ | 22 Hz | At $E = 1$ a cell changes character ~22 times/s: a shimmer rather than a strobe. |
| `E_EPS` $\varepsilon$ | 0.05 | Below this a cell reverts to the background flow; gives the wake a crisp edge. |
| Ambient flow gain | 0.45 | Background flow strength behind text, relative to the intro. |
| Ambient shimmer cap | 0.5 | Maximum shimmer opacity behind text; 0.9 on the intro. |

Randomness (initial characters and Poisson swaps) uses the browser's
`Math.random`.
