# Background field: a lensed 2-D cosmic web

`src/components/CursorGlyphField.astro` draws a slowly evolving 2-D
**cosmic web** — voids, filaments and nodes — as monospace glyph density
behind the page. The web is generated with the **Zel'dovich
approximation** from a random Gaussian density field. The cursor (with a
short trail) and the profile photo act as **point-mass gravitational
lenses** with circular Einstein rings; the name and section headings
are **extended lenses** whose mass follows their letterforms. On load the web condenses out of a uniform lattice while the
photo fades in and acquires its ring (see [Opening sequence](#opening-sequence)).
A readability mask fades the glyphs wherever text sits on top of them.

A visitor-facing version of this document, with equations rendered at
build time by KaTeX, is the site page `src/pages/background.astro`
(`/background/`, linked from the footer).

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
   and $\lambda_1$ are evaluated per particle (≈ 80 × 26k sin/cos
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
at $2\,\theta_E$ to 0 at $3\,\theta_E$ (where the deflection has
fallen to $\theta_E/3$). An untruncated point mass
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
diverges on the critical curve $\theta = \theta_E$. Near it,
$1 - (\theta_E/\theta)^4 \approx 4(\theta - \theta_E)/\theta_E$, so

$$
\mu \approx \frac{\theta_E}{4\,|\theta - \theta_E|}
\quad\Rightarrow\quad
\text{half-width of } \{\mu > \mu_\text{min}\} = \frac{\theta_E}{4\mu_\text{min}} .
$$

A fixed threshold would make large lenses' rings proportionally thick,
so the threshold scales with the dominant lens at each cell,
$\mu_\text{min} = \max(1.5,\ \theta_E/5S)$, giving every ring a
half-width of about $1.25\,S$ (never thinner than the $\mu > 1.5$ band,
$0.83\,\theta_E < \theta < 1.35\,\theta_E$, which keeps small rings
continuous on the grid). Cells inside the band draw a **shear whisker** —
a short line segment — instead of the web. Its opacity rises with
$\ln(\mu/\mu_\text{min})$ over five levels up to $5.3\,\mu_\text{min}$,
so the ring is brightest on the critical curve and fades on both sides.
Its direction is the **stretch direction**, the eigenvector of
$\mathbf A$ with the smaller $|\lambda|$, quantised to 32 angles
(5.6° steps): tangential to the ring, the same convention as the
whisker plots used to display weak-lensing shear. Whiskers are drawn as
line segments rather than font glyphs because a monospace `/` is far
steeper than 45°.

**Point lenses draw exact circles.** For the softened point mass the
tangential critical curve is $\alpha(r)/r = 1$, i.e.
$r = \sqrt{\theta_E^2 - r_c^2}$, so the cursor's and photo's rings are
stroked analytically as true circles (canvas arcs) with a whisker-length
dash pattern, plus two faint rows at $\pm0.55\,S$ standing in for the
magnification fall-off. Snapping a ring to the glyph grid made it
visibly polygonal; the grid-sampled whiskers above are used only for
text lenses, whose critical curves have no closed form. (The circle
ignores perturbation by neighbouring lenses — a small error, since the
photo and name are well separated relative to their Einstein radii.)

### Text lenses

The name and section headings are extended lenses whose surface mass
density follows their rendered ink. Each element is rasterised with its
computed font at about five samples per em; every ink pixel of coverage
$c_p$ becomes a softened point mass, and the deflection is the
discretised thin-lens integral

$$
\boldsymbol\alpha(\boldsymbol\theta)
= \frac1\pi\int \kappa(\boldsymbol\theta')\,\frac{\boldsymbol\theta - \boldsymbol\theta'}{|\boldsymbol\theta - \boldsymbol\theta'|^2}\,d^2\theta'
\;\approx\; \sum_p \theta_{E,p}^2\,\frac{\boldsymbol\theta - \boldsymbol\theta_p}{|\boldsymbol\theta - \boldsymbol\theta_p|^2 + h_m^2}.
$$

For a line of length $\ell$ with total mass $\Theta^2 = \sum_p\theta_{E,p}^2$
the perpendicular deflection near its middle is $\alpha \approx \pi\Theta^2/\ell$,
and the tangential critical curve sits where $\alpha = d$. The mass is
set so that $d = h/2 + 14\,\text{px} + 0.6h$ (just outside the readability
mask), i.e. $\Theta^2 = d\,\ell/\pi$, distributed over the ink in
proportion to coverage. The resulting critical curve follows the word:
a rounded envelope that bulges at ascenders and descenders.

Each text lens's deflection and Jacobian are precomputed once on a
6 px grid in the element's own coordinates (time-sliced, ≤ 4 ms per
frame) and bilinearly sampled whenever the static lens field is rebuilt.
During the intro FLIP the name scales by $s$; since mass scales with
area and the kernel with 1/distance, $\boldsymbol\alpha \to s\,\boldsymbol\alpha(\boldsymbol\theta/s)$
and $\partial\boldsymbol\alpha$ is scale-invariant.

### Cursor trail

Every 50 ms of motion (if the cursor has moved > 8 px) a ghost point
mass is dropped at its position; up to six ghosts persist with mass
$m\,e^{-\text{age}/0.25\,\mathrm s}$. They deflect the web like the
cursor and draw single faint rings whose radius ($\propto\sqrt m$) and
opacity shrink with age — a tapering, comet-like wake.

### Masses

| Lens | $\theta_E$ | Notes |
|---|---|---|
| Cursor | $40\sqrt{m(t)}$ px | Orange ring. $m$ rises to 1 with time constant 0.12 s while the cursor moves (> 40 px/s) and decays with 1 s at rest; mass, not radius, relaxes because $\theta_E \propto \sqrt M$. |
| Photo | $\sqrt{0.5\,wh}$ | Mass ∝ area: ≈ 68 px in the sidebar (ring ≈ 20 px outside the photo), ≈ 136 px on the intro. Ink-coloured ring. |

During the intro's slide into the sidebar, the photo lens follows the
FLIP analytically from the inline CSS variables (`--intro-progress`,
`--target-x/y`, `--target-scale`), so the ring travels and shrinks with
the photo and no layout is read per frame.

## Opening sequence

Times from page load; CSS delays in `IntroHero.astro` and ramps in the
field script share this timeline.

| Time | Background | Foreground |
|---|---|---|
| 0–0.6 s | Uniform lattice fades in: $D = 0$, so $\rho/\bar\rho = 1$ everywhere — the homogeneous early universe. | — |
| 0.3–2.5 s | Structure formation: $D(t) = D_\ast[1 - (1-\tau)^3]$, an ease-out over 2.2 s. | — |
| 0.5 s | — | Photo fades in. |
| 0.6–1.8 s | Photo lens mass ramps 0 → 1 (smoothstep); $\theta_E \propto \sqrt M$, so the ring grows outward and settles. | — |
| 1.0 / 1.4 s | — | Name, then tagline fade in; the intro readability mask fades in with them (1.0–1.9 s). |
| 2.0 s | — | "Scroll" with its arrow fades in, then bobs. |

On the first scroll input the photo and name slide into the sidebar;
the ring travels with the photo, the intro text mask fades out, and the
intro canvas's strength eases from 1 to the page's 0.7 so the two
canvases match at the handoff. Deep links and reduced-motion users skip
the intro and see the formed web.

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

While the intro is up, the same mask is built from the intro's own
name and tagline line boxes (measured once at rest) and faded with
their entrance and with the slide-out.

The steps are written into a tiny mask image (one pixel per glyph
cell), which each frame erases from the glyph layer with
`destination-out` compositing and bilinear upscaling. Scrolling
therefore moves only this image — no glyph sprite changes — and the
upscaling makes the fade a smooth gradient below the glyph spacing.

## Rendering and latency

- **Glyph atlas:** each sprite (7 density glyphs; 32 whisker
  orientations × 5 opacity levels × 2 tints) is rasterised once with its
  colour and opacity baked in; frames are composed with `drawImage`
  blits at integer device pixels.
- **Half-rate far field:** cells outside every lens's reach change only
  through the drift (0.075 px per frame), so they are evaluated on
  alternate rows per frame; lensed and ring cells every frame.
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
  *software* rendering, 1440 × 900, 12 px grid): idle 0.9–1.4 ms;
  cursor moving continuously at device-pixel ratio 2 — median
  3.2–3.9 ms, p95 4.8–5.8 ms over three runs; scrolling — median
  1.2 ms, p95 2.2 ms. With off-screen blits disabled the moving-cursor
  median is 1.6 ms, so the remainder is software `drawImage` cost
  (≈ 4 µs × ~380 blits), which GPU-accelerated canvases in desktop
  browsers perform far faster. Budget: median ≤ 3 ms, p95 ≤ 5 ms.
- `prefers-reduced-motion: reduce` draws one static frame (no drift or
  breathing), re-rendered only when scrolling moves the mask.

## Constants

| Constant | Value | Reason |
|---|---|---|
| `S` | 12 px | Fine grid: smooth rings and a detailed web (2.25× the cells of 18 px). |
| `FONT_PX` | 8.2 px | ≈ 0.68 S leaves gaps between glyphs. |
| `MODES` | 80 | 40 looked periodic; 80 gives branching filaments. Setup ≈ 40 ms, sliced. |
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
| `CURSOR_THETA_E` | 40 px | Cursor ring ≈ 3.3 glyphs in radius: visible, not dominant. |
| `TRAIL_DT`, `TRAIL_MIN_STEP`, `TRAIL_N`, `TRAIL_TAU` | 50 ms, 8 px, 6, 0.25 s | Trail ghosts: a short wake of ~0.3 s. |
| `TEXT_GAP_BASE`, `TEXT_GAP_PER_H` | 14 px, 0.6 | Text critical curve just outside the readability mask. |
| `TEXT_FIELD_GRID` | 6 px | Precomputed text-lens field resolution (half the glyph spacing). |
| `CURSOR_RISE`, `CURSOR_DECAY` | 0.12 s, 1.0 s | Ring appears promptly on motion and fades gently at rest. |
| `AREA_MASS` | 0.5 | Puts the sidebar photo's ring ≈ 20 px outside its edge. |
| `CORE` | 0.15 θ_E | Softening well inside the ring. |
| `TAPER_IN`, `TAPER_OUT` | 2, 3 θ_E | Lens influence ends smoothly; bounds per-frame work. |
| `MU_MIN`, `RING_HALF_CELLS` | 1.5, 1.25 | Ring band half-width ≈ 1.25 S for every lens size. |
| `MU_SPAN` | 5.3 | Opacity range in μ above the threshold (5 levels). |
| `N_ORIENT` | 32 | Whisker angle steps of 5.6°: visually continuous around the ring. |
| `PHOTO_RAMP` | 0.6–1.8 s | Photo lens mass ramp, aligned with the photo's fade-in. |
| `FORM_DELAY`, `FORM_DUR` | 0.3 s, 2.2 s | Structure formation on load. |

## References

<span id="ref-zeldovich-1970">[1]</span> Zel'dovich, Ya. B. (1970).
*Gravitational instability: an approximate theory for large density
perturbations.* Astronomy and Astrophysics, 5, 84–89.
[Link](https://ui.adsabs.harvard.edu/abs/1970A&A.....5...84Z)

<span id="ref-schneider-1992">[2]</span> Schneider, P., Ehlers, J. &
Falco, E. E. (1992). *Gravitational Lenses.* Springer, Berlin.
[Link](https://doi.org/10.1007/978-3-662-03758-4)
