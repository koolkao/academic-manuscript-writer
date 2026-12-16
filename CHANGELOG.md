# Changelog

## 0.6.1 (2026-12-16) — Companion handoffs to `academic-manuscript-reviewer` and `academic-figures`

- **Companion skill pointers (`SKILL.md`, `references/adversarial-review.md`,
  `references/figure-strategy.md`, `README.md`):** delegates standalone isolated red-teaming,
  external refereeing, code-to-Methods auditing, and multi-round rechecks to
  `koolkao/academic-manuscript-reviewer` (preserving built-in `references/adversarial-review.md` as
  a standalone fallback and keeping exact `REV-00`–`REV-06` compatibility), and points detailed
  figure specs, provenance manifests, and multimodal visual audits to `koolkao/academic-figures`.

## 0.6.0 (2026-12-15) — Results subheaders and the skim-path test

- **Results subheaders carry the skim path (`SKILL.md`, `references/section-craft.md` §3b,
  `templates/manuscript-plan.md`):** formalizes how busy general-medicine and general-science
  readers actually read articles (`Title → Abstract → Introduction → [Methods skipped on first pass]
  → Results subheaders → Discussion / Conclusions`). Adds six explicit subheader rules:
  1. Results subheaders read in sequence tell the full take-home story;
  2. each subheader states a concrete finding (specific quantity, population/object, and patient or
     practical impact), never a vague topic label;
  3. harm and effect directions are named plainly without misleading polarity or empty alarmism;
  4. sentence 1 under each subheader delivers the anchor number and condition so heading + sentence
     1 are quotable as a pair;
  5. subheaders carry their key scope boundary rather than overgeneralizing;
  6. Discussion opening and closing paragraphs restate the same bounded findings plainly and match
     the Abstract's Conclusions.
- **Skim-path audit & pre-handoff sweep (`references/adversarial-review.md`,
  `references/revision-and-rebuttal.md`, `references/humanizer-handoff.md`):** integrates the
  **skim-path test** into Handling Editor (Lens 1), Busy Field Reader (Lens 3), the expanded
  six-pass pre-handoff sweep, and the `academic-humanizer` v0.4.1 handoff contract.
- **Checker `--skim-path` & `STY-12` (`scripts/check_manuscript.py`, `tests/test_check_manuscript.py`,
  `evals/cases.md`):** adds `--skim-path` to extract Title, Abstract Conclusions, Results subheaders
  paired with their opening sentences, and Discussion opening/closing; adds opt-in `STY-12`
  (under `--style` or `--skim-path`) to flag generic topic-style, opaque, or question-style Results
  subheaders; adds unit test coverage and Eval Case 20.

## 0.5.0 (2026-12-13) — Bold framing with exact evidence, respectful prior-work craft, and short-form companions

- **Expanded meaning locks & anti-drift rules (`SKILL.md`, `references/humanizer-handoff.md`):**
  preserves conditional mood (`would be` ≠ `became`), status/proxy words (`planned`, `pending`,
  `surrogate`, release state), quantifiers (`all`, `every`, `essentially`, `removed`), range scopes,
  count baselines, outward-rounded bounds (`at least`, `at most`), two-tier (unconditional vs.
  assumption-bound) claims, prespecified vs. post hoc separation, hard word caps (including after
  additions), author-locked verbatim spans, protected signature motifs, and reverting densely drifted
  rewrites rather than patching symptoms.
- **Framing & prior-work generosity (`references/story-and-framing.md`, `references/section-craft.md`):**
  open with the reader's world and scientific task; credit established work first and pinpoint what
  is added; avoid `"unlike X, we…"`, `"X fails"`, pointed ratios against named papers, and
  condescending labels (`naive`, `toy`, `unfaithful`); require named comparators instead of hype;
  keep single-thesis scope, cross-field bridges, proportional process/bookkeeping, and first-read
  method-centered titles without caveats.
- **Summary-sentence, terminology, & technical-depth craft (`references/section-craft.md`,
  `references/figure-strategy.md`):** name exact quantities and units on counts, put condition before
  result where clearer, keep theorem tags/internal codes/parenthetical caveat lists out of summaries,
  define specialized standard terms for the target audience before first use, preserve full
  statistical/methodological depth, add interpretation guardrails where metrics can be misread,
  report self-contradictory guidelines side by side, prefer foundational citations, and use prose
  `p-value` notation alongside venue house style.
- **Build, don't concede & five-pass pre-handoff sweep (`SKILL.md`,
  `references/revision-and-rebuttal.md`, `references/adversarial-review.md`):** propose closing
  addressable gaps while drafting before writing them off as limitations, report unfavorable
  registered results beside favorable ones, and run a five-pass pre-handoff check (definitions,
  coined terms/codes/labels, summary sentences, claim-to-source fidelity, citation/prior-work hygiene).
- **Companion copy guidance (`references/section-craft.md` §4a):** concise rules for cover letters,
  academic outreach emails, talk descriptions, conference abstracts, learning objectives, compressed
  bios, and lay/spoken summaries.
- **Checker `--style` lints `STY-09`–`STY-11` (`scripts/check_manuscript.py`):** optional warnings
  for promotional hype (`novel`, `SOTA`, `state-of-the-art`, `unprecedented`), adversarial
  `"unlike X, we…"` framing, and condescending method labels (`naive`, `toy`, `unfaithful`), with
  unit tests in `tests/test_check_manuscript.py`.

## 0.4.0 (2026-12-05) — Headline figure and plain US English

- **Plain, modern US English:** new hard rule in `SKILL.md` and `references/section-craft.md` §3a —
  US spelling, the standard field term for each concept (e.g., *pain condition*, not *pain
  clause*), and the simplest accurate word (plain-word swap table). Handoff packet records
  spelling and register for `academic-humanizer`.
- **Checker `LNG-01` (WARN, on by default):** flags non-US or dated spellings in prose
  (`randomisation`, `programme`, `analysed`, `whilst`, `paediatric`, …) outside References and
  suggests the US form. Suppress with `--accept LNG-01` for venues that require British spelling.
- **Headline figure, always planned:** replaces the opt-in "central synthesis figure". Every full
  manuscript plan now includes one memorable figure that frames the problem, defines the key terms
  and their relationships, shows the study, and shows the major findings (`references/figure-strategy.md`
  §3, new content-spec table and 5-second test in `templates/figure-plan.md`). The author still
  chooses the concept and the placement (Figure 1, graphical/visual abstract, or slides only).
- Eval case 19 covers plain US English drafting; eval case 2 now checks the headline figure is
  planned without being asked.

## 0.3.0 (2026-11-21) — First public release

Initial public release of `academic-manuscript-writer` under the MIT License.

- **Core skill & 5 modes (`SKILL.md`):** `plan` (default for raw notes/results), `figure`, `draft`
  (default for existing manuscripts, including consistency sweep), `review` (default for critique),
  and `respond` (point-by-point rebuttal + response letter), with explicit Author Decision Gates
  and a "project conventions first" contract (`PLAN.md`, `STATUS.md`, `protect.txt`,
  `[PENDING: ...]`, keyed `.keys.md` vs. generated numbered `.md`).
- **References & templates (`references/`, `templates/`):**
  - Story framing, candidate spines, one-sentence contribution test, and Claims-Evidence Ledger.
  - Standalone figure sequencing, `[measured data]` vs. `[conceptual schematic]` boundary,
    multimodal visual audit, and optional 3-concept central synthesis figures.
  - Field-calibrated drafting craft, venue house style (AMA, Vancouver/ICMJE, *Nature*-family,
    ML/computational), reporting pointers (STROBE, CONSORT, TRIPOD+AI, PRISMA, ARRIVE), and
    optional keyed-Markdown + Zotero/`.docx` workflow notes.
  - Isolated four-lens adversarial review with Subagent Isolation Brief, general 7-step per-claim
    attack procedure, Findings Verification Step, four mutually exclusive verdict tiers, 6-rung
    minimum-defensible-fix ladder, `pending-author-data` honesty, and single-source matrix status.
  - Peer-review rebuttal workflow (`rebuttal-plan.md` + `response-letter.md`) and clean handoff
    contract with [`koolkao/academic-humanizer`](https://github.com/koolkao/academic-humanizer)
    (v0.2.0) including exact `DECLARATION_HEAD`-safe declaration headings and structural
    `preservation_check.py` verification.
- **Zero-dependency consistency checker (`scripts/check_manuscript.py`, Python 3.9+):**
  - Supports Markdown (`.md`, `.qmd`, `.Rmd`), Word (`.docx`), and LaTeX (`.tex`) plus companion
    artifacts and bibliography files (`.bib`, checked refs JSON, `zotero.json` `"refs"` pointers,
    CSL-JSON).
  - Deny-by-default fail-closed `FATAL` review gate, `--stage draft|submission`, authoritative
    `--list-rules` catalog, safe `--accept` / `--accept-substring` / `--accept-file` suppression,
    unclosed code-fence/HTML-comment detection (`IO-04`), exact `academic-humanizer` lock-safe
    declaration checks (`DEC-01`/`DEC-02`), sign-aware Abstract↔Body number drift (`NUM-01`),
    paragraph-joined Figure/Table reference auditing (`REF-01`–`REF-06`), precision-aware table
    arithmetic (`TAB-01`), submission rebuttal enforcement (`REB-01`), mechanical response-letter
    quote verification (`REB-02`–`REB-04`), and opt-in `--style` checks.
- **Worked demonstrations, evaluation specs & CI (`examples/`, `evals/`, `tests/`, `.github/`):**
  - Compact synthetic clinical cohort (AMA/STROBE) and computational medical-AI (*Nature*/TRIPOD+AI)
    demonstrations with Zotero `.bib`, lock-safe declarations, and `protect-terms.txt`.
  - 19 fixture-backed evaluation cases (including observational and held-out RCT/diagnostic
    false-negative controls and a clean false-positive control).
  - Table-driven unit, regression, CLI, rule-catalog sync, and golden tests run on Python 3.9 and
    3.13 via GitHub Actions.
