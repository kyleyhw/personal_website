# Background field: a 2-D cosmic web

`src/components/CursorGlyphField.astro` draws a slowly evolving 2-D
**cosmic web** — voids, filaments and nodes — as monospace glyph density
behind the page. The web is generated with the **Zel'dovich
approximation** from a random Gaussian density field, and a readability
mask fades the glyphs wherever text sits on top of them.

```
      ·:+-:·             ·-:  ·-:          ::·      voids     → blank
      ·-*+:·             ·-:  :+:          ·:··:--·  filaments → · : - +
      ·--:·               :·  -+-          ····:++-  nodes     → * #
  ·:--··                 ··  ·-+:            ·:--:
 ·-+*-:::··               ·:· ·-+:   ·-+-
 ·-++---::···          ··+*+:·:-:    ·+*+
```

## Physics

### Zel'dovich approximation

Particles start on a uniform Lagrangian grid $\mathbf q$ and move on
straight lines

$$
\mathbf x(\mathbf q, t) = \mathbf q + D(t)\,\boldsymbol\psi(\mathbf q),
\qquad \boldsymbol\psi = -\nabla_{\mathbf q}\phi,
\qquad \nabla^2_{\mathbf q}\phi = \delta_L(\mathbf q),
$$

where $D(t)$ is the linear growth factor and $\delta_L$ the linear
density contrast [[1]](#ref-zeldovich-1970). Mass conservation,
$\rho(\mathbf x)\,d^2x = \bar\rho\,d^2q$, gives the density

$$
\frac{\rho}{\bar\rho} = \frac{1}{\left|\det\!\big(\mathbf I - D\,\mathbf T\big)\right|},
\qquad T_{ij} = \partial_i\partial_j\phi ,
$$

so $\rho/\bar\rho \approx 1 + D\,\delta_L$ at first order (since
$\operatorname{tr}\mathbf T = \nabla^2\phi = \delta_L$). Collapse is
anisotropic: a fluid element first shell-crosses along the eigenvector
of the largest tidal eigenvalue $\lambda_1$, when $D\lambda_1 = 1$,
forming sheets ("pancakes"), and filaments where these intersect. In 2-D
the sheets are the filaments seen on screen and their intersections are
the nodes.

### Initial conditions

$\delta_L$ is a sum of $M = 80$ Fourier modes in a periodic box of side
$L$,

$$
\delta_L(\mathbf q) = \sum_m a_m\cos(\mathbf k_m\!\cdot\mathbf q + \varphi_m),
\qquad \mathbf k_m = \frac{2\pi}{L}\,\mathbf n_m,\ \ \mathbf n_m \in \mathbb Z^2,
$$

with random phases $\varphi_m$ and amplitudes $a_m = \sqrt{P(k_m)}$ from
a red spectrum with a small-scale cutoff,
$P(k) \propto k^{-1} e^{-(k/k_c)^2}$. Integer wavevectors make the box
exactly periodic. Solving $\nabla^2\phi = \delta_L$ mode by mode gives
closed forms for the displacement and the tidal tensor:

$$
\boldsymbol\psi = -\sum_m a_m\frac{\mathbf k_m}{k_m^2}\sin(\mathbf k_m\!\cdot\mathbf q+\varphi_m),
\qquad
T_{ij} = \sum_m a_m\frac{k_{m,i}k_{m,j}}{k_m^2}\cos(\mathbf k_m\!\cdot\mathbf q+\varphi_m).
$$

The largest eigenvalue of the symmetric $2\times2$ tensor is
$\lambda_1 = \tfrac12(T_{xx}+T_{yy}) + \sqrt{\tfrac14(T_{xx}-T_{yy})^2 + T_{xy}^2}$.

### Calibration of $D$

The overall normalisation of $P(k)$ is arbitrary, so $D$ is set from
the field itself: $D_\ast = 1/\lambda_1^{(0.85)}$, where
$\lambda_1^{(0.85)}$ is the 85th percentile of $\lambda_1$ over all
particles. Exactly 15 % of particles are then past first shell
crossing — a developed web with connected filaments around empty
voids. (At 1 %, the field is nearly linear and shows only isolated
clumps; this was tested offline by rendering the density as ASCII.)
In time, $D(t) = D_\ast\,[1 + 0.06\sin(2\pi t/37\,\mathrm s)]$ breathes
gently, and the web drifts at a few px/s.

## Algorithm

1. **Setup (once).** One particle per glyph cell in a box of
   $N_B\times N_B$ cells, $N_B$ from the *screen* size so mobile
   address-bar resizes never regenerate the universe. $\boldsymbol\psi$
   and $\lambda_1$ are evaluated per particle (≈ 80 × 11k sin/cos
   pairs) in main-thread slices of at most 4 ms across animation
   frames, so loading never blocks input; the web fades in when done.
   The seed comes from `crypto.getRandomValues` into a mulberry32
   generator — a new universe on every visit.
2. **Density (per frame).** Particles are moved to
   $\mathbf q + D\boldsymbol\psi$ and deposited on the periodic grid
   with cloud-in-cell (bilinear) weights; the result has mean 1.
3. **Smoothing.** One separable 1-2-1 binomial pass. With one particle
   per cell, compressed regions put particles on alternating cells,
   which shows up as stippled `· · ·` rows in the voids; the binomial
   kernel removes that aliasing and keeps filaments continuous.
4. **Glyphs.** Each screen cell samples $\rho/\bar\rho$ bilinearly at
   its (drifting) position and maps it through thresholds
   $[0.9, 1.15, 1.4, 1.8, 2.4, 3.2, 4.4]$ onto the ramp
   `" ·:·:-+*#"` — blank below 0.9 (voids, ≈ 58 % of cells), `*`/`#`
   at nodes.

## Readability mask

Text line boxes are measured with `Range.getClientRects()` over every
visible text node — but only on load, resize, font load, intro teardown
and 400 ms after scrolling stops. Rects are cached in document
coordinates (viewport coordinates for text inside sticky/fixed
containers such as the sidebar), so during scrolling the loop only
offsets them by `scrollY` and never reads layout. Each glyph cell gets
an attenuation step from its Chebyshev distance $d$ to the nearest line
box:

| $d$ | ≤ 0.25 S | ≤ 0.75 S | ≤ 1.25 S | farther |
|---|---|---|---|---|
| opacity × | 0.15 | 0.3 | 0.55 | 1 |

The steps are baked into the glyph atlas, so masking costs no extra
draw.

## Rendering and latency

- **Glyph atlas:** each (ramp level × mask step) sprite is rasterised
  once with its colour and opacity baked in; frames are composed with
  `drawImage` blits at integer device pixels.
- **Incremental background:** cells are re-blitted only when their
  sprite changes; the web moves slowly, so few cells change per frame.
- **One simulation, two canvases:** the intro overlay and the page
  background show identical frames, so the intro → page cross-fade is
  seamless (glyph opacity $a\,o + a(1-o) = a$ for overlay opacity $o$).
- **Measured cost** (headless Chromium, software rendering,
  1440 × 900): animation callback median 0.7 ms (p95 1.1 ms) at
  device-pixel ratio 1, 1.1 ms (p95 1.6 ms) at ratio 2.
- `prefers-reduced-motion: reduce` draws one static frame (no drift or
  breathing), re-rendered only when scrolling moves the mask.

## Constants

| Constant | Value | Reason |
|---|---|---|
| `S` | 18 px | Glyph spacing: dense enough to read as a field. |
| `FONT_PX` | 11.5 px | ≈ 0.64 S leaves gaps between glyphs. |
| `MODES` | 80 | 40 looked periodic; 80 gives branching filaments. Setup ≈ 20 ms, sliced. |
| `WEB_SCALE` | 230 px | Typical void size ≈ 13 cells: several voids per screen. |
| `K_CUT` | $2\pi/110$ px⁻¹ | Suppresses structure below ≈ 6 cells, which glyphs cannot resolve. |
| `SPECTRAL_INDEX` | −1 | Red spectrum: large filaments dominate over small clumps. |
| `CROSSING_QUANTILE`, `CROSSING_LEVEL` | 0.85, 1.0 | 15 % of particles shell-crossed (see Calibration). |
| `BREATH_AMP`, `BREATH_PERIOD` | 6 %, 37 s | Perceptible life without visible pulsing. |
| `DRIFT_X`, `DRIFT_Y` | 4.5, 1.8 px/s | Slow drift; a feature crosses the screen in minutes. |
| `THRESH` | 0.9 … 4.4 | Voids blank; filaments graded; tuned on the ASCII render. |
| `LEVEL_ALPHA` | 0.11 … 0.27 | Compressed range so filaments, not only nodes, are visible. |
| `READ_GAIN` | 0.7 | Field opacity behind page content relative to the intro. |
| `SLICE_MS` | 4 ms | Setup work per frame; keeps input latency unaffected. |

## References

<span id="ref-zeldovich-1970">[1]</span> Zel'dovich, Ya. B. (1970).
*Gravitational instability: an approximate theory for large density
perturbations.* Astronomy and Astrophysics, 5, 84–89.
[Link](https://ui.adsabs.harvard.edu/abs/1970A&A.....5...84Z)
