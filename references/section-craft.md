# Section craft, house style, and Markdown → DOCX + Zotero workflow

Draft clean, publishable scientific prose on the first pass — avoiding structural AI-draft tells so
an optional final `academic-humanizer` pass has minimal churn. Leave detailed sentence-level
cliché catalogs and voice matching to `academic-humanizer`.

## 1. Macro-architecture: every section has one clear job

| Section | Core job | Common failure to avoid |
|---|---|---|
| **Title** | Make contribution and design/scope identifiable on first reading. For methods or platform papers, lead with the method category and its defining properties, with the worked example or application second (or a short literally-true motif + plain subtitle naming the setting). Offer 2–3 options when framing a new paper. | Ambiguous shorthand, puns, caveats in the title, or universal claim from one cohort or architecture. |
| **Abstract** *(or *Nature* **Summary**)* | Open with the reader's world and scientific task → known phenomenon & gap → approach (methods papers enumerate components `(i)–(iv)`, state what is standard vs. added, and name numerical methods/reference codes where applicable) → plain cause-and-effect results (quantity named, condition first where clearer, units on counts, baselines paired, prespecified vs. post hoc separated) → bounded actionable close naming who should act (methods papers may close with clearly labeled future scope where venue style permits). Default to conventional IMRaD headings (`Background / Methods / Results / Conclusions`) where allowed. Every number matches Results/Tables verbatim. | Leading with technical machinery; process/preregistration/review-loop detail in the abstract; theorem tags, internal codes, or parenthetical caveat lists; stale numbers; exceeding journal word limit. |
| **Key Points / Highlights** *(when venue requires)* | JAMA-style **Question / Findings / Meaning** (≤ 100 words) or 3–5 bullet Highlights (≤ 85 chars each) stating concrete, bounded takeaways. | Copying Abstract verbatim; overstating group means or subgroup findings. |
| **Introduction** | Consequential problem in the reader's world → specific unresolved gap (crediting established work first) → define specialized standard terms for the actual audience before first use (optionally via a brief *"Terms used in this paper"* passage with plain definitions, analogies, and foundational citations) → what this study did and contributes → stakes (typically 3–5 tight paragraphs). | Textbook lit-review dump; uncited background statistics; hiding contribution until paragraph 7; assuming applied readers know specialized jargon without defining it. |
| **Methods** | Explain *what* was done and *why* key design choices protect validity (design/cohort/splits → exposures or method → outcomes/metrics → statistical/validation plan → sensitivity checks). Keep full statistical and methodological depth (assumptions, nuisance handling, multiplicity, numerical solvers, reference codes) and explain it clearly rather than trimming it out. | Missing time-zero/eligibility flow; outcome-conditioned eligibility; unstated metric definitions; dumbing down assumptions or multiplicity for a general audience. |
| **Results** | Answer questions in logical reader order. Write Results subheaders as a sequential story of scope-faithful findings (naming the specific quantity and impact, see §3b); open each subheader's first sentence with the key number and condition, point to Figure/Table, give effect sizes + uncertainty + `n` + baselines, keep prespecified and post hoc results clearly separated, and bridge cleanly. | Topic-style or vague subheaders; lab chronology; reciting every table cell; sneaking unsupported mechanism speculation into Results; dropping unfavorable registered results. |
| **Discussion** | Opening paragraph: restate the main take-home findings plainly (who should change what they do, and why). Next: reconcile generously with prior literature, bound mechanism honestly (two-tier wording where assumptions apply; interpretation guardrails where a metric can be misread), field-calibrated limitations (proposing work to close addressable gaps while drafting; keeping real structural caveats concise), concrete real-world scenarios and implications. Closing paragraph: restate the same bounded findings plainly, matching the Abstract's Conclusions. | Opening with Intro recap; closing paragraph drifting from Abstract Conclusions; treating null CI as "no effect"; adversarial "unlike X, we…" framing; conceding fixable gaps while still drafting; defensive filler. |
| **Declarations** | Required venue blocks under **separate, lock-safe headings**: **Ethics Approval**, **Trial/Protocol Registration** (if applicable), **Data Availability**, **Code Availability**, **Funding**, **Conflicts of Interest**, **AI-Use Disclosure** (ICMJE). | Merging `Data and Code Availability` or omitting declarations (breaks `academic-humanizer` section locking). |
| **Cover Letter** *(when requested)* | 3–4 crisp paragraphs: concrete credentials/context without hedging; lead with the project and why it fits *this* readership (never explain the journal's own mission back to the editor); plain problem + scannable contribution list; rigor highlights; required confirmations. See §4a for outreach emails and short-form public copy. | Pasting the Abstract verbatim; overselling impact; cramming granular results into the letter instead of the manuscript. |

## 2. Venue house style (explicit step in `draft` mode)

When a target venue is named, apply its house conventions from the start and record them in
`manuscript-plan.md` (or `PLAN.md`) and the humanizer handoff:

| House style | Representative venues | Key formatting conventions |
|---|---|---|
| **AMA** | *JAMA*, *JAMA Network Open*, *Anesthesiology*, US clinical journals | Structured abstract (≤ 350 words) + **Key Points**; uppercase `P` without leading zero (`P < .001`, `P = .004`); Unicode symbols (`≥`, `≤`, `−`, `×`); numeric refs; `%` repeated in ranges (`13.8%–25.6%`); absolute differences between proportions as **percentage points** (`19.7 percentage points`, not `+19.7%`). |
| **Vancouver / ICMJE** | *NEJM*, *Lancet*, *BMJ*, *Annals of Internal Medicine* | Structured abstract (250–300 words); exact 95% CIs + absolute and relative effects; explicit EQUATOR compliance and trial/protocol registration. |
| ***Nature*-family** | *Nature Medicine*, *npj Digital Medicine*, *Nature Biomedical Engineering* | Unstructured `## Summary` / Abstract (~150–200 words: broad context → specific gap → "Here we show…" → 2–3 quantitative results → wider implication); declarative Results subheadings; mandatory separate `Data Availability` and `Code Availability`. |
| **ML / Computational** | NeurIPS, ICML, ICLR, MLHC, *JAMIA* | Compact 150–250 word abstract; explicit problem setup, patient/site-disjoint splits, matched baselines, calibration + uncertainty across seeds, exact compute/latency hardware named. |

## 3. Paragraph and sentence architecture

- **Context → Content → Conclusion (C-C-C):** Sentence 1 anchors the question/link; middle
  sentences deliver evidence; final sentence states what the evidence establishes and sets up the
  next paragraph.
- **Topic & stress positions:** Put familiar context at the opening of the sentence and the new
  finding or quantitative punchline at the end. Keep grammatical subject and verb close.
- **Declarative headings & grounded wording:**
  - Replace subjective praise (*comprehensive, minimal, optimal, seamless, novel*) with mechanism
    descriptions or measured observations.
  - Use finding-statement Results subheaders (*"Standard pruning degrades cross-site calibration even
    when AUROC holds"* — see §3b), never rhetorical questions (*"Why does AUROC fail?"*) or opaque
    labels (*"Stage 1"*).
- **Plain, modern US English (see §3a).**
- **Structural-not-prose mirroring (self-plagiarism guard):** Mirror section organization and
  paragraph jobs from reference papers — never reuse phrasing or literature-review prose verbatim.
- **Cite foundational sources; cite every factual background claim:** Prefer foundational textbooks
  and classic primary papers the author can personally stand behind; prune bloated or esoteric
  references unless they supply a unique statement, method, or counterexample. Never write uncited
  background statistics ("roughly one in four patients", "prior studies reported mixed results")
  without a verified citekey from the project's reference library — if missing, flag it in
  `revision-notes.md` (or with the project's `[PENDING: ...]` convention) rather than fabricating a
  citekey.
- **Two-tier claims, ambiguity, and interpretation guardrails:**
  - Keep **two-tier wording**: state what holds unconditionally and, separately, what holds only under
    a stated, checked assumption — never merge them into one unconditional claim.
  - Keep `"at least"` / `"at most"` when a number was rounded outward; if the data cannot rank two
    methods, report `"undetermined"` with the bound rather than ranking them anyway.
  - When an official guideline or authoritative source contradicts itself, report every reasonable
    reading side by side rather than silently picking one.
  - Add one plain **interpretation guardrail** sentence whenever a result invites an inverted
    reading (e.g., a wider upper limit is not evidence *for* the signal).
- **Word-budget discipline:** Stated word limits are hard caps, including after adding a new
  passage. When trimming to budget, cut repeated numbers, redundant caveats, secondary clauses, and
  duplicated statistics first — never merge distinct claims, drop qualifiers, or delete an author's
  protected signature motif.

## 3a. Plain, modern US English

The science is complex, so the words should be simple. Write every draft so that a busy reader in
the field can follow each sentence on the first read:

1. **US spelling, always.** *randomization, analyze, behavior, center, tumor, modeling, labeled,
   program, gray, pediatric, anesthesia, hemorrhage, edema, while, among*. Keep non-US spelling only
   inside proper nouns (journal names, institutions), direct quotes, and reference-list entries.
   When the author confirms that the venue requires British spelling, record it in
   `manuscript-plan.md` and run the checker with `--accept LNG-01`.
2. **The standard term for each concept.** Use the phrase a reader would see in recent papers in
   the target journal, the reporting guideline, or MeSH: *pain condition*, *inclusion criteria*,
   *follow-up*, *loss to follow-up*, *adverse event*, *primary outcome*, *sensitivity analysis*,
   *external validation*. Choose one term per concept and use it in every section (add it to
   `protect-terms.txt`). Technical terms with a defined meaning (*hazard ratio*, *incidence*,
   *calibration*, *immortal time bias*) are standard terms: keep them exactly.
3. **The simplest accurate word.**

   | Write | Instead of |
   |---|---|
   | use | utilize, utilise, employ, make use of |
   | to | in order to |
   | before / after | prior to / subsequent to |
   | start, end | commence, terminate |
   | show | demonstrate (for a simple result), evince |
   | help, allow | facilitate |
   | most | the majority of |
   | because | due to the fact that, owing to |
   | while, among | whilst, amongst |
   | until now, so far | hitherto, heretofore |
   | this, these | the aforementioned, the said |
   | explain, clarify | elucidate |
   | improve, reduce | ameliorate |

4. **One idea per sentence; concrete referents.** Put the actor first when it matters (*"We
   excluded 212 patients"*), keep subject and verb close, replace vague demonstratives (*"that
   relationship"*) with the concrete referent when clearer, and break a sentence that needs two
   semicolons into two sentences. Slightly longer prose is better than dense jargon compression.
5. **Clean summary sentences (Abstracts, topic sentences, captions).** Name the exact measured
   quantity (*"coverage averages"*, not *"averages"*), include units on counts, put the condition or
   scope before the result where it clarifies meaning (*"Over X ∈ [10, 50], coverage drops to Y"*),
   and keep theorem tags, scale shorthand, internal codes, and repeated parenthetical caveats out of
   summaries (state each caveat once, in its proper section).
6. **Define standard terms before use; no coined terms, internal codes, or opaque aphorisms.** Never
   invent terminology or leak internal project/job/run codes into reader-facing prose. Define
   specialized standard terms for the actual target audience before first use. Keep a punchy motif
   only when it is literally true and self-explanatory — never use clever aphorisms that need
   decoding.
7. **Prose `p-value` convention.** In running prose, write `p-value` rather than a bare `p`; in
   parenthetical statistics, follow venue house style (e.g., `P < .001` in AMA, `p = 0.04` in
   general/APA style).

Read each paragraph aloud once: a word you would not say to a colleague at a conference gets
replaced with the word you would say.

## 3b. Results subheaders and the skim path

Busy clinical and scientific readers — especially in general-medicine (*NEJM*-type) and broad-scope
journals — rarely read a paper linearly on the first pass. Their actual reading path is:

> **Title → Abstract → Introduction → *(Methods skipped on first pass)* → Results subheaders →
> Discussion / Conclusions**

For most readers, **the Results subheaders are the Results**. Author and audit them with six rules:

1. **Read in sequence, Results subheaders tell the complete story.** A reader who sees only the
   Results subheaders in order should be able to state every main take-home finding of the paper.
2. **State a finding, not a topic label.** Name the specific quantity (which rate, risk, or metric),
   in whom or under what comparison, and — where relevant — the impact on patients or end-users.
   - *Bad (topic / vague):* `"Adherence Patterns and Relapse"` or `"Missed Doses Raise the Rate"`
     *(which rate? in whom? so what?)*
   - *Good (made-up example):* `"Skipping the Second Dose Doubles 12-Month Relapse Risk in Adults
     With Asthma"`
3. **Name the harm or effect direction plainly.** Avoid adjectives that point the wrong way or sound
   alarming without naming what happens. For example, do not call a screening cutoff *"permissive"*
   when it harms patients by over-flagging healthy adults for unnecessary procedures, and do not
   write *"Concerning Shift in Cutoff Behavior"* without naming the shift. State the direction and
   practical consequence directly (*"Lower Screening Cutoffs Triple Unnecessary Biopsies Without
   Detecting More Cancers"*).
4. **Make heading + first sentence quotable as a pair.** The first sentence under each Results
   subheader delivers the key number and its condition (model, population, denominator, or setting),
   so the heading and opening sentence can be quoted together accurately without dropping context.
5. **Stay true to scope inside the subheader.** Carry the essential boundary or condition right in
   the heading (*"Under Independent Sampling"*, *"In Adults Aged 65 Years or Older"*, *"During the
   First 6 Months"*) rather than overgeneralizing a subgroup or model-conditional result.
6. **Close the skim path cleanly in Discussion and Abstract.** The Discussion's opening paragraph
   and closing paragraph restate the same bounded findings plainly and match the Abstract's
   Conclusions.

### The Skim-Path Test

Before finalizing a draft or adversarial review, run `scripts/check_manuscript.py <file> --skim-path`
(or extract manually) to list **only**:
1. the Title;
2. the Abstract's Conclusions (or final sentence of an unstructured Summary);
3. the Results subheaders in order, each paired with its opening sentence; and
4. the Discussion's opening and closing takeaway sentences.

Ask two questions: *(a)* Does this extracted list alone paint the full picture of the paper's
take-home points? *(b)* Are any Results subheaders topic-style, vague, directionally misleading,
overgeneralized, or missing an anchor number and condition in sentence 1? Fix every defect before
handing off to `academic-humanizer`.

## 4. Structural AI-draft tells to eliminate while drafting

1. **No reading instructions** (*"should be interpreted with caution"*, *"readers should bear in
   mind"*). State the concrete boundary as a scientific fact.
2. **No counted prefaces** (*"There are three key limitations"*). State the points directly.
3. **No self-ranking your own results** (*"Our most informative finding is…"*). Let placement and
   effect size carry weight.
4. **Length follows importance, not defensiveness.** Minor caveats get 1–2 sentences. Process and
   bookkeeping (preregistration machinery, deviations) stay proportional, with details in the
   Supplement/Appendix.
5. **No hedge adverbs on evidence-supported comparisons.** Cut softening adverbs (*"commonly"*,
   *"typically"*) when the supplied evidence supports the direct comparative statement against named
   tools; if the evidence does not support it, flag the gap instead of hedging.
6. **Newcomer-reader rule.** Never put internal project history, agent/review loops, internal codes,
   or *"was X, now Y"* draft chronicles in reader-facing prose.
7. **Respectful prior-work framing and neutral labels.** Credit established work first. Avoid
   adversarial framing (*"unlike X, we…"*), sweeping verbs (*"X fails"*), pointed ratios against
   named papers, and condescending or evaluative labels (*"naive"*, *"toy"*, *"unfaithful"*, generic
   *"comparator"*) — use neutral, descriptive method names instead.

Keep field-appropriate **organizational signposting** (*"We next tested…", "To assess
immortal-time bias, we…"*) and natural **first-person plural ("we")**.

## 4a. Cover letters, academic outreach, talk/conference copy, and lay summaries

When drafting companion documents around a manuscript, scale the register and detail to the format
while preserving factual accuracy:

- **Cover letters and academic outreach emails:**
  - Open with concrete credentials directly, without hedging (*specialty, degree, plain list of
    fields*).
  - Lead with the project and why it fits — never describe the recipient's own journal or research
    center back to them.
  - State the problem in one plain sentence, then present parallel contributions as a scannable
    numbered list rather than a dense semicolon sentence.
  - Keep granular numerical results in the attached abstract or manuscript; the email states who you
    are, what you did, and what you are asking for.
  - Prefer a low-pressure, guidance-seeking ask when reaching out to outside-field colleagues, give
    generous credit to what is standard in their field, and be candid in plain words about
    cross-field boundaries or AI assistance where relevant.
- **Talk descriptions, conference abstracts, learning objectives, and bios (short-form public copy):**
  - Academic does not mean dry: open on a concrete clinical or scientific moment, use vivid plain
    verbs oriented to the audience's experience, and avoid hype words.
  - Scale validation detail to the word budget, and cut boilerplate disclaimers and self-labels
    (submission-form disclosures belong on the form; one plain line such as *"Every image shown is
    simulated"* replaces a disclaimer paragraph).
  - Write learning objectives with the general method first and the worked example second, using one
    imperative verb plus a colon list of concrete steps.
  - Compress bios to essential credentials and concrete fields.
- **Lay and spoken summaries:**
  - Say percentages (*"38.4 percent"*) rather than proportions; compute at full precision and round
    only for display.
  - Preserve `"at least"` and `"at most"` when a bound was rounded outward.
  - Define each term before using it, bridge parts with clear segues, pair technical steps with
    plain analogies, and state practical significance and real-world uses clearly.

## 5. Optional: Markdown → `.docx` + Zotero assembly workflow (no Pandoc)

If your project authors manuscripts in keyed Markdown and assembles `.docx` files with live Zotero
citations using external project-local build scripts and a Word CLI (such as `wordcraft-cli`, not
bundled with this skill):

1. **Know which file is the master copy vs. generated output:**
   - **Master copy (edit this):** keyed Markdown (`<name>.keys.md`) using bracketed citekeys
     (`[@key]`, `[@key, p. 3; @key2]`) paired with the project's checked refs JSON
     (`manuscript-refs.json` `{key: {text, doi, src}}`, referenced by `zotero.json`'s `"refs"`
     field) or a Zotero `.bib`. Note that `.keys.md` is a **source format**, not a draft stage.
   - **Generated output (never hand-edit):** numbered Markdown (`<name>.md` produced by
     `number-refs.py`) and built `.docx` files. Always edit `<name>.keys.md` and regenerate
     downstream outputs.
   - **Reference authority:** When `zotero.json` and `sync-refs.mjs` are present, `sync-refs.mjs`
     is the authoritative citation-key check for the build; `check_manuscript.py` provides a quick
     local preflight (with `--stage draft` when `[PENDING: ...]` markers are still open, or
     `--stage submission` before final assembly).
2. **Keep figures and tables modular for assembly:**
   - Store rendered figures as standalone high-DPI PNG/SVG/PDF files paired with finding-first
     captions (`**Figure 1.** …` or `### Figure 1. …`).
   - Keep Markdown tables cleanly structured (`**Table 1.** …` or `### Table 1. …`) with group `n`
     in column headers so `check_manuscript.py` can audit count/percentage arithmetic.
3. **Downstream `.docx` + live Zotero assembly (project build step, outside this skill):**
   - `sync-refs.mjs` syncs checked refs into Zotero and builds the field plan (`ADDIN ZOTERO_ITEM
     CSL_CITATION {...}` + `ADDIN ZOTERO_BIBL`).
   - Project `build-docx.py` drives `wordcraft-cli run` (`insert.field {instr, result}`), sets
     Zotero citation style (e.g., AMA), and runs `wordcraft-cli zotero refresh`.
   - Project `docx_checks.py` verifies rendered fields and bibliography metadata.
4. **Post-assembly audit rules:**
   - Never raw-edit XML or strip live Zotero fields inside an assembled `.docx`.
   - Run `scripts/check_manuscript.py <assembled.docx>` read-only: it **FAILs** if any unconverted
     literal `[@key]`, `{Citation}`, or `[Citation error]` survived into the `.docx`.
   - Use `wordcraft-cli render <assembled.docx> <page.png>` for a multimodal visual audit of the
     laid-out pages and figures.
