# Background field: a lensed 2-D cosmic web

`src/components/CursorGlyphField.astro` draws a slowly evolving 2-D
**cosmic web** — voids, filaments and nodes — as monospace glyph density
behind the page. The web is generated with the **Zel'dovich
approximation** from a random Gaussian density field. The cursor and
page elements (photo, name, section headings) act as **gravitational
lenses**: the web bends around them and Einstein rings form at their
Einstein radii. A readability mask fades the glyphs wherever text sits
on top of them.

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

## Gravitational lensing

### Lens model

Each lens $k$ is a thin, softened, truncated point mass in the screen
plane. With $\mathbf r = \boldsymbol\theta - \boldsymbol\theta_k$ and
$s = r^2 + r_c^2$, the reduced deflection is

$$
\boldsymbol\alpha_k(\boldsymbol\theta) = w(r)\,\theta_{E,k}^2\,\frac{\mathbf r}{s},
$$

where $\theta_E$ is the Einstein radius, $r_c = 0.15\,\theta_E$ a core
that removes the central singularity, and $w$ a smoothstep taper from 1
at $2.5\,\theta_E$ to 0 at $4.5\,\theta_E$. An untruncated point mass
deflects by $\theta_E^2/r$ at any distance, which would shift the whole
web by every lens and make every cell depend on every lens; the taper —
the screen analogue of a tidally truncated halo — keeps each lens local.
In the thin-lens, weak-field limit deflections superpose, giving the
lens equation [[2]](#ref-schneider-1992)

$$
\boldsymbol\beta = \boldsymbol\theta - \sum_k \boldsymbol\alpha_k(\boldsymbol\theta).
$$

### Rendering by backward ray-tracing

Every glyph cell $\boldsymbol\theta$ shows the web density at its
source-plane position, $\rho(\boldsymbol\beta)$. This needs no inversion
of the lens equation and handles any number of lenses. Because the web
is an extended source, surface brightness is conserved: lensing moves
and stretches structure (arcs, multiple images) without brightening it.

### Einstein ring

Lensing a smooth region is invisible, so the ring is drawn from a second,
physically separate population: each cell carries a faint unresolved
background galaxy — a *point* source, whose flux does scale with the
magnification

$$
\mu = \frac{1}{\left|\det\mathbf A\right|},\qquad
\mathbf A = \frac{\partial\boldsymbol\beta}{\partial\boldsymbol\theta}
= \mathbf I - \sum_k \frac{\theta_{E,k}^2}{s}\Big(\delta_{ij} - \frac{2 r_i r_j}{s}\Big)
$$

(the taper's derivative is neglected; it is small where the taper acts).
For a single point lens $\mu = |1 - (\theta_E/\theta)^4|^{-1}$, which
diverges on the critical curve $\theta = \theta_E$. Cells with
$\mu > 1.7$ — the annulus $0.86\,\theta_E < \theta < 1.27\,\theta_E$,
wider than one glyph so the ring is continuous on the grid — draw a ring
stroke instead of the web, at three strengths ($\mu$ > 1.7 / 3 / 6).
The stroke (`-`, `\`, `|`, `/`) follows the **stretch direction**, the
eigenvector of $\mathbf A$ with the smaller $|\lambda|$: tangential to
the ring, so the ring is drawn by the actual shear field. Overlapping
lenses (the masses along a word) merge their critical curves into
elongated shapes, as in real multi-component lenses.

### Masses

| Lens | $\theta_E$ | Notes |
|---|---|---|
| Cursor | $64\sqrt{m(t)}$ px | Orange ring. $m$ rises to 1 with time constant 0.12 s while the cursor moves (> 40 px/s) and decays with 1 s at rest; mass, not radius, relaxes because $\theta_E \propto \sqrt M$. |
| Page elements | $\sqrt{0.5\,wh}$ | One rule — mass ∝ area — for the photo (sidebar and intro), the name and visible section headings. Ink-coloured rings. |
| Text (name, headings) | $\theta_E/\sqrt n$ each | Split into $n = \mathrm{round}(w/120\,\mathrm{px})$ (1–4) equal masses along the width, since $\theta_E^2 \propto M$. |

During the intro's slide into the sidebar, the moving photo and name
lenses follow the FLIP analytically from the inline CSS variables
(`--intro-progress`, `--target-x/y`, `--target-scale`), so no layout is
read per frame.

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

The steps are written into a tiny mask image (one pixel per glyph
cell), which each frame erases from the glyph layer with
`destination-out` compositing and bilinear upscaling. Scrolling
therefore moves only this image — no glyph sprite changes — and the
upscaling makes the fade a smooth gradient below the glyph spacing.

## Rendering and latency

- **Glyph atlas:** each sprite (7 density levels; 4 stroke orientations
  × 3 strengths × 2 tints for rings) is rasterised once with its colour
  and opacity baked in; frames are composed with `drawImage` blits at
  integer device pixels.
- **Static-lens cache:** the page lenses move only on scroll, resize or
  during the intro FLIP. Their summed deflection and Jacobian are cached
  per cell and rebuilt only when a fingerprint of their positions
  changes; per frame only the cursor lens is evaluated live.
- **Redeposit on demand:** the drift is applied at sampling time, so the
  particle deposit is recomputed only when $D$ has changed by > 0.2 %
  (about every 6 frames).
- **Incremental background:** cells are re-blitted only when their
  sprite changes; the web moves slowly, so few cells change per frame.
- **One simulation, two canvases:** the intro overlay and the page
  background show identical frames, so the intro → page cross-fade is
  seamless (glyph opacity $a\,o + a(1-o) = a$ for overlay opacity $o$).
- **Measured cost** (animation callback, headless Chromium with
  software rendering, 1440 × 900): cursor moving continuously — median
  1.8 ms (p95 3.3 ms) at device-pixel ratio 1, 2.5 ms (p95 3.9 ms) at
  ratio 2; scrolling at ratio 2 — median 1.0 ms (p95 3.5 ms). Budget:
  median ≤ 3 ms, p95 ≤ 5 ms.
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
| `CURSOR_THETA_E` | 64 px | Cursor ring ≈ 3.5 glyphs in radius: visible, not dominant. |
| `CURSOR_RISE`, `CURSOR_DECAY` | 0.12 s, 1.0 s | Ring appears promptly on motion and fades gently at rest. |
| `AREA_MASS` | 0.5 | Puts the sidebar photo's ring ≈ 20 px outside its edge. |
| `MASS_SPACING` | 120 px | One point mass per ~120 px of text width. |
| `CORE` | 0.15 θ_E | Softening well inside the ring. |
| `TAPER_IN`, `TAPER_OUT` | 2.5, 4.5 θ_E | Lens influence ends smoothly; bounds per-frame work. |
| `MU_RING` | 1.7, 3, 6 | Ring annulus wider than one glyph spacing (continuous ring). |

## References

<span id="ref-zeldovich-1970">[1]</span> Zel'dovich, Ya. B. (1970).
*Gravitational instability: an approximate theory for large density
perturbations.* Astronomy and Astrophysics, 5, 84–89.
[Link](https://ui.adsabs.harvard.edu/abs/1970A&A.....5...84Z)

<span id="ref-schneider-1992">[2]</span> Schneider, P., Ehlers, J. &
Falco, E. E. (1992). *Gravitational Lenses.* Springer, Berlin.
[Link](https://doi.org/10.1007/978-3-662-03758-4)
