# Figure strategy and visual audit

> **Companion skill handoff:** This guide owns high-level figure sequencing and headline-figure
> framing inside a manuscript plan. For detailed tool-neutral figure specs (`figure-specs.md`),
> verified data manifests (`data-manifest.md` / `numbers.json` / `palette.json`), automated
> SVG/PNG/PDF checking (`check_figures.py`), and full 18-point multimodal visual audits (including
> image ↔ caption ↔ referring-prose triangulation), hand off to
> [`koolkao/academic-figures`](https://github.com/koolkao/academic-figures).

Readers and reviewers routinely inspect the title, abstract, and figures before reading a paragraph
of Results. Figures are the visual spine of the argument, not decorations glued onto finished prose.

## 1. Visual-Empirical Boundary Rule (core)

Compelling graphics can accidentally deceive reviewers. Enforce a hard line between measured data
and conceptual framing:

- Tag every panel or visual element in `figure-plan.md` as `[measured data]` or
  `[conceptual schematic]`.
- Quantitative plots must reproduce exact supplied values (axes, intervals, sample sizes). Never
  sketch smooth "illustrative" curves that look like real experimental outputs.
- Never show a clinical outcome icon, patient-benefit arrow, or causal pathway arrow implying
  validated clinical efficacy when the evidence is observational, retrospective, or purely
  computational/in silico.
- Keep conceptual schematics visibly schematic (clear labels such as "Hypothesized pathway" or
  "Study architecture") and place measured metrics only where tied to an actual data source.

## 2. Making the figure sequence carry the paper (core)

Design the main figures (typically 3–6 depending on venue display caps) as a **standalone
narrative**:

1. **One question per figure.** If a figure requires eight panels answering three unrelated
   questions, split it or move secondary panels to Supplementary Figures.
2. **The standalone caption test.** Read only the figure titles, panel layouts, and captions in
   sequence (`Fig. 1 → Fig. 2 → … → Fig. K`). A field reader should grasp the study design, main
   finding, key robustness check, and boundary condition without opening the Results prose.
3. **First sentence = finding, not topic — and keep panel/summary text succinct.**
   - Weak: *"Figure 2. Subgroup analysis of 12-month PROMIS scores."*
   - Strong: *"Figure 2. Early rehabilitation (<6 weeks) is associated with larger 12-month physical
     function gains predominantly among patients with baseline neuropathic pain."*
   - Give each panel or figure section **one bold conclusion line** and cut redundant explanatory
     text hard. Apply the summary-sentence craft rules (`references/section-craft.md` §3a): name the
     exact measured quantity, put units on counts, lead with the condition/scope where clearer, and
     keep theorem tags, internal project codes, and repeated caveats out of captions and on-figure
     annotations.
4. **Main text vs. Supplement allocation:**
   - **Main text:** cohort/workflow clarity (when non-obvious), primary endpoint/result, decisive
     control/ablation/sensitivity test, and key mechanism or subgroup boundary.
   - **Supplement:** routine QC, full covariate balance tables, hyper-parameter grids, redundant
     stratifications, and secondary endpoints that confirm the main picture without changing it.
5. **Consistent visual grammar:** Keep identical color assignments across every figure (e.g., if
   Early Rehab is Okabe–Ito blue `#0072B2` in Fig. 1, keep it `#0072B2` in Figs. 2–4).

## 3. Headline figure (planned for every full manuscript)

Every full manuscript plan includes a **headline figure**: one memorable image that gives a reader
the take-home message in about five seconds and the whole paper in about one minute. It is the
figure a reader would sketch on a whiteboard when telling a colleague about the paper.

### 3.1 What the headline figure shows

Build it from these five parts, in this reading order:

1. **Framing:** the problem or question, drawn as a picture rather than a sentence (the clinical
   scene, the biological system, the failure mode, the decision a clinician faces).
2. **Terms and relationships:** the 3–6 key concepts, each drawn once with a short on-figure
   label, and the relationships between them shown as labeled links (*"measured by"*, *"predicts"*,
   *"associated with"*, *"compared against"*). Link labels follow the evidence: a causal arrow only
   for causal evidence.
3. **The study:** design, population or data source, `n`, comparison, and primary outcome, as one
   compact strip or inset.
4. **Major findings:** the 1–3 main results as `[measured data]`, with exact values, uncertainty,
   and `n` from the supplied results.
5. **Take-home message:** one plain-language line that matches the locked one-sentence thesis.

Design rules:

- **One focal anchor.** One visual element is the largest and draws the eye first, and it carries
  the take-home message. Everything else supports it.
- **Memorable over complete.** One strong visual idea (a contrast, a gap, a curve that bends, a
  before/after) beats a box-and-arrow summary of every section. Detail belongs in Figures 2–K.
- **Words on the figure use the manuscript's terms.** Use the same standard terms as the text
  (`references/section-craft.md` §3a and `protect-terms.txt`), so the figure also works as a visual
  glossary.
- **Boundary rule applies in full (§1).** Framing and concept parts are `[conceptual schematic]`;
  findings are `[measured data]` from a named source. Never imply benefit the design cannot show.

### 3.2 Three concepts, then an author choice

Every concept shows all five parts of §3.1, each drawn on the figure. A figure that shows only
results is a results figure: plan it in the main sequence, and keep the headline figure as its own
item (a visual abstract or slide when the display cap is full).

Offer three genuinely different visual architectures (never three palettes of the same flowchart):

1. **Integrated scientific illustration:** context, concepts, study, and the main quantitative
   result in one visual landscape.
2. **Comparative / explanatory architecture:** comparator vs. proposed approach, or failure mode
   vs. fix, without strawmen.
3. **Data-led visual:** the measured result itself (tradeoff frontier, dose–response curve,
   trajectory) is the focal anchor, with concepts and study drawn around it.

For each concept, fill the template slots: **Take-home message**, **Focal anchor & reading path**,
**Terms & relationships shown**, **Study strip**, **Findings shown (with source)**, **Empirical
boundary**, **Draft finding-first caption**, **5-second test** (what a reader would say after one
glance), and **Effort & tradeoff**. Recommend one concept. **Author Gate:** the author chooses the
concept before captions and prose are locked.

### 3.3 Placement

Planning the headline figure is always part of `plan` and `figure` mode; where it appears is the
author's decision. Options: Figure 1, a concluding summary figure, the graphical or visual
abstract, or (for clinical journals with a 4–5 display-item cap already filled by the flow
diagram, primary outcome plot, and forest plot) the visual abstract, cover letter, or talk slides.
Record the placement in `figure-plan.md`.

## 4. Universal visual quality rules

Apply to every proposed brief and every audited draft figure:

- **Typography:** Design at final print width (single-column ~85 mm or double-column ~175 mm) so
  every axis label and annotation stays ≥ 7–8 pt after scaling.
- **Color & accessibility:** Use colorblind-safe palettes (Okabe–Ito: e.g., blue `#0072B2`,
  vermilion `#D55E00`, bluish green `#009E73`, orange `#E69F00`, paired with neutral non-Okabe–Ito
  gray `#7F8C8D` for muted comparators; or Viridis/Cividis for continuous scales). Never encode
  groups by red vs. green alone. Pair color with **dual encoding** (line dash, marker shape, direct
  label) so figures survive grayscale printing. Cap categorical colors at ≤ 5–6.
- **Honest axes & uncertainty:** Label every axis with quantity and units. Show uncertainty
  (95% CI, IQR, SD, or individual points where `n` allows) and state `n` per group. Mark broken or
  log axes explicitly. Do not distort bar-chart baselines away from zero.
- **No chartjunk:** No decorative 3D, drop shadows, heavy gridlines, or redundant in-plot titles
  that duplicate the caption.
- **Format:** Vector export (PDF/SVG/EPS) for plots and diagrams; high-DPI (≥ 300–600 dpi) only
  for micrographs, medical imaging, or raster photography.

## 5. Multimodal visual audit protocol (when draft images exist)

When the user supplies rendered figure files (`.png`, `.jpg`, `.pdf`), inspect them directly using
image reading before giving feedback:

1. **First-glance test (5 seconds):** What jumps out first? Does the visual focal point match the
   caption's claimed finding?
2. **Legibility check:** Are axis ticks, legends, p-values, and panel letters (`a`, `b`, `c`)
   crisp and readable at column width? Any overlapping labels?
3. **Encoding & honesty check:** Colorblind/grayscale discriminability, axis range honesty, error
   bars present, sample sizes visible, `[measured data]` clearly distinct from schematic elements.
4. **Text-figure redundancy check:** Does Results prose recite every bar height, or does it
   interpret patterns while letting the figure carry the detail?

In **text-only mode** (no image file provided), audit structure, data mapping, caption strength,
and encoding plan, and mark visual-only checks (post-scaling font size, overlap, raster artifacts,
color contrast) as **`[user-verify]`** rather than guessing.
