# Changelog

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
