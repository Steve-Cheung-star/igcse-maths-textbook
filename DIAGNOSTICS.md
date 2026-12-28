# IGCSE Textbook Diagnostics — 28 Dec 2026

Audit of the **original** `src/content/docs/igcse/` (76 MDX files) against
`maths_syllabus.json` (70 codes) and `master_bank.json` (5,737 past-paper
questions tagged by syllabus code). Method: automated inventory + keyword
skill check + manual read of top-level pages and worst files.

## Verdict

**Coverage is complete; grounding is not.** Every syllabus code has a
lesson and the volume is large (45,319 lines / 253,538 words), but lessons
are essentially unanchored to the exam bank, lean on AI generation, and a
handful have no worked examples at all.

## Findings

### 1. Past-paper anchoring ≈ zero (critical)
- **73 of 76 files contain no year reference at all.** Only E1.12 (Percentages),
  E7.2 (Right-angled triangles) and E10.2 (Interpreting statistical data)
  mention a paper year.
- All practice questions are self-authored `Tabs` (3–13 per file, 8 on
  average — good volume) but **none is sourced or cited**. The exam bank
  (5,737 questions, e.g. 779 for E2.5 Equations, 362 for E5.5 Angles) is
  unused by the textbook.
- Bank thin spots: E5.7 Circle Theorems II has **2** questions, E7.3 Exact
  trigonometric values **8**, E10.1 **8**, E1.13 **10**, E4.1 **11**,
  E3.6 **11**. E10.3 and E10.5 have **zero** tagged questions — these two
  lessons can only ever use textbook-style examples.

### 2. AI-generation dependency (critical)
- **68 files, 414 `<AIGenerator>` / `<SmartAIGenerator>` tags**, backed by
  the Gemini route `src/pages/api/generate.js`. Practice is partly
  *generated on demand* rather than authored.
- `exam-practice.mdx` is 12 lines: a `<QuestionRandomizer>` and nothing else.
- `my-revision.mdx` is 38 lines: an AI-question history portal
  (`HistoryViewer` + `SyncPortal`, localStorage/Firebase-flavoured).
- 15 files import interactive components (CircleSimulator ×3,
  PerpendicularLab ×2, TransformationLab, TrigQuiz, ExactTrigRatios,
  FunctionTranslator, GeometryVisualizer, GrowingAvocado, RoundingQuiz)
  — inconsistent, and a dependency/risk surface.

### 3. Worked examples missing in key lessons
Files with **zero** mentions of "example" (theory only, no worked examples):
`03-functions/01-graphs-of-functons`, `05-geometry/01-geometrical-terms`,
`05-geometry/05-angles`, `05-geometry/06-circle-theorems-i`,
`08-transformations-vectors/03-magnitude-of-a-vector`.
A further 10 files have ≤ 1 example mention (E1.5, E1.9, E1.13, E1.15,
E3.2, E3.6, E5.4, E5.7, E7.3, E8.1, E10.2, E10.3). Practice solutions are
present but only in hidden Tabs — inconsistent with the worked-example
format used elsewhere.

### 4. Duplication
- `00-prior-knowledge/01-rounding` + `00/02-estimation` duplicate
  `01-number/09-estimation-and-rounding` (significant figures taught three
  times). The 00 feeder chapter needs a decision: keep as a distinct
  warm-up or delete/merge.

### 5. Skill coverage (rough keyword check)
67/70 codes pass a coarse keyword test. Eyeball these three:
- **E1.8** Standard form — arithmetic with standard form
- **E1.9** Estimation — rounding in context
- **E8.2** Vectors — adding/subtracting vectors

### 6. Hygiene
- Filename typo: `03-functions/01-graphs-of-functons.mdx` (missing "i") —
  the published URL slug is wrong.
- `reference.mdx` has no `description` in frontmatter; top-level pages
  have inconsistent frontmatter/sidebar ordering.
- No placeholder/TODO content found. No `lorem`/`FIXME` hits.

## Bases covered?

| Base | Status |
|---|---|
| Syllabus 70/70 codes have a lesson | ✅ complete |
| Content volume | ✅ 253k words, all codes > 400 words |
| Past-paper anchoring (bank cross-ref) | ❌ 73/76 files unanchored |
| Worked examples | ⚠️ 5 lessons have none, 10+ have ≤1 |
| Practice problems (volume) | ✅ 3–13/file |
| Practice problems (sourced/cited) | ❌ none cited |
| AI-generation free | ❌ 414 tags + Gemini route |
| Diagrams | ⚠️ hand-drawn SVG in most; PowerPoint TikZ unused |
| Top-level pages | ❌ exam-practice & my-revision are AI-tool stubs |

## Recommended approach (targeted, not a full redo)

1. **Top-level first** — rebuild `exam-practice.mdx` and `my-revision.mdx`
   as real pages; fix the `functons` filename.
2. **Anchor the five zero-example lessons** (E3.1, E5.1, E5.5, E5.6, E8.3)
   with 2–3 past-paper worked examples each, pulled from the bank and cited.
3. **Inject past-paper anchors incrementally** — 2–3 cited worked examples
   per remaining lesson, from `tools/anchors` (already built in the
   reverted rewrite; rebuild with `tools/extract_anchors.py`).
4. **Strip AI tags** and replace with authored practice (do this last, per
   chapter, so a lesson is never left with neither generator nor questions).
5. **De-duplicate** 00 vs 01 Number; decide the feeder chapter's fate.
6. Thin-bank codes (E5.7, E7.3, E10.1, E1.13, E10.3, E10.5) get
   textbook-style worked examples — no invented citations.
