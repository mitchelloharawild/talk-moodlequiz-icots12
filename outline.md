# moodlequiz talk — 30 min version (20 min content + 10 min Q&A)

Working outline for the expanded talk. Original was ~12 min / ~15 slides for a stats-audience
conference (ICOTS). New audience: unfamiliar with R/Python and literate programming, no
guarantee of live demo capability. Target ~20 min of content, paced generously since the
audience needs more scaffolding than the original crowd.

Changes from original locked in:
- Cut "Show of hands" slide (participation format doesn't suit new venue/audience).
- Cut "Why Moodle?" slide (mostly irrelevant to this audience).
- `exams`/R-exams package demoted from its own two-slide treatment to one line in the
  "tools that generate Moodle XML" slide (scale/maturity only), plus a caveated
  "different philosophy" comparison on the moodlequiz intro slide. **Not** an ergonomics
  put-down — `exams` has improved its cloze authoring since the companion paper was written,
  so don't lean on "exams cloze syntax is painful" as the pitch.
- Nothing depends on live software demos — screenshots/code listings only, as in the original.
- Cross-checked against the companion paper (`paper.qmd`) for details/framing not in the
  original deck — folded in below (cloze() mechanics, problem statement framing, the
  Tanaka et al. usability citation, cloze-as-composite framing, the render pipeline beat).
- Cross-checked against Moodle's own docs (XML format page, Embedded Answers/Cloze page) —
  folded in below: real XML snippet + full "Useful utilities" tool list on the XML slide, and
  cloze split out into its own slide with real syntax examples and dedicated cloze-authoring
  tools (slide 5).
- Cut the standalone "Future work" slide and the standalone "Student experience" slide to
  bring runtime back to ~20 min after adding the cloze slide. The SETU "consolidate learning"
  quote survives, folded into the summary slide's "for students" column instead of getting
  its own slide.
- Moved the Monash usage example to the very start (just after the title), ahead of the
  "quizzes for teaching statistics" slide — it introduces the speaker and motivates why
  cumbersome authoring tools are limiting before the talk explains the how.

---

## 1. Title slide
**~0.5 min**
Reuse existing title slide. Update date, location, conference name, and slide URL.

---

## 2. Application: teaching forecasting at Monash
**~2.5 min**
Now the opening content slide (moved up, just after the title) — it introduces who I am and
how I actually use quizzes, and motivates why cumbersome authoring tools are limiting before
the talk gets into the how. Needs screenshots of real quizzes from the Monash forecasting
unit (not yet in `resources/`, need to source/redact these).
- **Low-stakes, regular quizzes**: instant automatic feedback, unlimited attempts, reduces
  incentive to lean on AI for answers, gives the teaching team a read on student progress
  week-to-week.
- **High-value exam**: rich question content (figures/data-driven questions), same
  authoring workflow scales up to summative assessment.
- This is the "who is this / why should I care" opener — keep concrete and visual, light on
  package internals.

*(Action item: grab 2–3 screenshots — one regular quiz question, one exam-style question.)*

---

## 3. Quizzes for teaching statistics
**~1.5 min**
Follows the Monash opener. Reframed to emphasise the *complexity* of statistics quizzes
rather than the general pedagogical case:
- A statistics quiz is not an ordinary multiple-choice trivia test — good questions
  incorporate datasets, tables, plots, code, equations, and models (shown as a two-column
  list to stay compact).
- That rich content is exactly what makes statistics worth teaching, and exactly what's
  cumbersome to assemble through a typical LMS interface (lots of clicking in a WYSIWYG
  editor) — that's the gap this talk fills.
- Builds on the Monash example just shown; keep it short — scene-setting for the pain point,
  not the pitch.

---

## 4. Creating quizzes directly in Moodle
**~1.5 min**
Reuse/expand the old "Demo: creating a quiz in Moodle" slide (`resources/moodle-question.png`)
but broaden it into the pain-point setup. Trimmed from the earlier draft since cloze specifics
now get their own slide (5) — this slide stays at the overview level:
- Walk through Moodle's native question types briefly (multiple choice, free text, free
  numerical — per the Moodle docs' own framing).
- Land on: cloze is Moodle's way of combining several of those basic types *inline within
  running text* — powerful, but that's exactly what makes it fiddly to hand-author. Sets up
  slide 5.
- No live demo needed — screenshot + talking through it is enough, and is safer given the
  audience/format.

---

## 5. Cloze questions: fiddly by design
**~2 min**
New slide, split out from the old combined slide 4 — cloze deserves dedicated treatment
with real examples now that we have Moodle's own documentation to draw from
(<https://docs.moodle.org/502/en/Embedded_Answers_(Cloze)_question_type>).
- Show 1–2 real cloze syntax snippets so the audience *feels* the awkwardness rather than
  being told about it, e.g.:
  ```
  The capital of France is {1:SHORTANSWER:%100%Paris#Correct!~%50%Marseille#Second largest city~*#Wrong}.

  23 + 0.8 = {2:NUMERICAL:=23.8:0.1#Correct answer~%50%23.8:2#Half credit answer}
  ```
- Call out the specific friction: curly-brace delimiters, `%50%` partial-credit weighting,
  `#` for feedback, `~` separating alternatives, `*` as a catch-all wrong answer — all
  hand-typed and easy to get subtly wrong.
- Land the honest point: the Moodle docs themselves note there was no graphical way to build
  these until partway through cloze's history — so **dedicated tools already exist** to avoid
  hand-coding this syntax, e.g. a Cloze Editor plugin (TinyMCE-based, graphical), an
  Excel-based Cloze/GIFT generator, and Hot Potatoes (build on desktop, import into Moodle).
  Mention these briefly and fairly — moodlequiz isn't the only answer to this problem, it's
  a literate-programming-flavoured one for people who are already writing R/Quarto.
- This slide sets up real anticipation for "surely there's a better way" — pays off at
  slide 8/9.

---

## 6. The Moodle XML format
**~1.5 min**
Moodle quizzes are ultimately backed by an XML import/export format.
(Source: <https://docs.moodle.org/405/en/Moodle_XML_format>)
- Show a short real XML snippet — enough to justify "nobody wants to write this by hand",
  not to be read line-by-line, e.g. a minimal `<quiz><question>` skeleton:
  ```xml
  <quiz>
    <question type="truefalse">
      <name><text>Sample Question</text></name>
      <questiontext format="html"><text>Is this statement true?</text></questiontext>
      <answer fraction="100"><text>true</text></answer>
      <answer fraction="0"><text>false</text></answer>
    </question>
  </quiz>
  ```
- Mention existing tools that generate this XML programmatically, drawing on Moodle's own
  "Useful utilities" list so `exams` sits visibly among peers rather than standing alone:
  - **Cross XML format** — plugin converting questions between different types.
  - **Online Moodle XML converter** — converts text files/glossaries/quizzes to Moodle XML.
  - An R script for spreadsheet → XML conversion (multichoice/shortanswer/true-false).
  - **R/exams** — one line only: "R/exams has been doing this for 15+ years across many LMS
    platforms." Purely a scale/maturity credit, not an ergonomics claim (see caveat on
    slide 8).
  - **getmarked** — quiz export tool, e.g. Google Forms ↔ Moodle conversion.
- Point of the slide: generating XML programmatically is already common practice — moodlequiz
  is one more option in a real, populated space, not a lone alternative to painful manual XML.

---

## 7. Literate programming: a primer
**~3 min**
This needs real expansion for this audience (previously assumed the audience already knew
R Markdown/Sweave/notebooks — can't assume that here).
- Explain literate programming from scratch: writing and code together in one document.
- Show what R Markdown/Quarto gives you for free: nice tables, figures with captions,
  cross-references — sell the *document authoring* benefits first since that's accessible
  to non-programmers in the room.
- Then narrow to the part that matters for quizzes: inline R/Python code (`` `r x` ``-style)
  and code chunks — de-emphasise general markdown syntax, spend the time on
  code-in-prose since that's the actual mechanism moodlequiz relies on.
- Land on: "statistics quizzes are naturally code-heavy — literate programming is a great
  match" (keep the callout from the original, it's a good line).

---

## 8. Introducing moodlequiz
**~1.5 min**
- What it is: an R Markdown/Quarto format for writing an entire quiz (multiple questions)
  in one literate document.
- Contrast briefly with R/exams (one-line callback to slide 6): moodlequiz keeps an entire
  quiz — multiple questions — in a single literate document, rather than one document per
  question, and question text/answers are written inline together (e.g. `` `r cloze(...)` ``
  sits right where the blank appears) rather than in separate Question/Answerlist/
  Meta-information sections.
  - **Caveat, say this out loud rather than skate past it**: at the time the companion paper
    was written, `exams`' cloze syntax required tracking answer order positionally across
    separate `Answerlist`/`exclozetype`/`exsolution` blocks — that was a genuine pain point.
    `exams` has since improved this (answers can now mostly be written in context), so don't
    lean on "exams cloze authoring is painful" as the differentiator anymore. Frame the
    comparison as "different philosophy" (whole-quiz single document, native
    R Markdown/Quarto integration — cross-refs, figures, multi-language chunks) rather than
    "exams is hard to use."
- Also a callback to slide 5: this is another point on the "tools that ease cloze authoring"
  spectrum (Cloze Editor, Excel generator, Hot Potatoes, ...) — moodlequiz's angle is doing it
  through literate programming for people already writing R/Quarto.
- Current status: outputs Moodle XML, early development, on CRAN.

---

## 9. moodlequiz: how it works
**~2.5 min**
Reuse the existing code-listing slides (`demo/completed.Rmd`), but given the audience is
less familiar with R Markdown, consider narrating the listing more slowly / annotating which
bits are "just markdown", which bits are "just R", and which bits are moodlequiz-specific
syntax for defining a cloze question.
- **State the pipeline explicitly before showing the listing**, since this audience can't be
  assumed to know it: write an `.Rmd` → `rmarkdown::render()` → Moodle XML → import into the
  question bank. One beat, so the code listing has somewhere to land.
- **State the `cloze()` rule explicitly** — it's the one piece of syntax doing all the work
  and deserves to be said in plain language, not just left implicit in the code:
  - `cloze(numeric_value, tolerance = ...)` → renders as a numeric-entry blank.
  - `cloze("correct", c("choice1", "choice2", ...))` → renders as a multiple-choice blank.
  - The answer is written *at the point in the sentence where the blank appears* — this is
    the payoff of the inline-code framing from slide 7, and the direct answer to the
    friction shown in slide 5 (no curly-brace/`%50%`/`~`/`#` syntax to hand-balance).

---

## 10. Question types
**~2 min**
New slide — content requested but not in original talk.
- Frame cloze correctly (per the paper's Background section and Moodle's own docs, echoing
  slide 4): Moodle's basic entry mechanisms are just multiple-choice, free text, and free
  numerical — **cloze isn't a fourth type alongside those, it's Moodle's mechanism for
  embedding several of those basic types inline within running text**. That framing is *why*
  it maps so cleanly onto inline R code (slides 7/9) — each `cloze()` call is just one of the
  basic types, placed inline.
- Cloze is the flagship/emphasis (matches the pain point from slides 4–5), precisely because
  of that inline mapping.
- Briefly list others supported: description, essay, etc.
- Mention third-party extension question types are supported too (extensibility point).

---

## 11. Reusable and reproducible
**~1.5 min**
New slide.
- Same quiz document can be re-run against new data/new year's cohort/new random seed.
- This is the "why authoring quizzes as code pays off over time" argument — ties back to
  the Monash example (slide 2) where quizzes get reused across teaching periods.

---

## 12. Randomisation
**~1.5 min**
New slide.
- YAML front-matter configuration options for randomising question variants/parameters.
- Keep concrete: show a short YAML snippet, tie back to "reduces incentive to share
  answers" from slide 2.

---

## 13. Summary
**~1.5 min**
Two-column split as requested. SETU quote folded in here rather than getting its own slide
(cut per feedback — student voice now lives inside the "for students" column instead of a
standalone proof-point slide):
- **For educators**: faster quiz development, easier reuse and randomisation, better
  integration with statistical workflows.
- **For students**: immediate feedback, more varied practice, improved conceptual
  understanding — anchored with the SETU quote *"Weekly quizzes were used very effectively
  to consolidate learning"* as a one-line, real-student proof point under this column (the
  other SETU quote about in-book materials/code is dropped, it made more sense as part of a
  dedicated slide than as a single supporting line here).
- Backing for the educator side isn't only that quote — the companion paper cites a formal
  interface-design usability study (Tanaka et al. 2025, "Examining Interface Design")
  supporting that the moodlequiz authoring workflow is more ergonomic. Worth one line here as
  the "not just our opinion" evidence point for educators, paired with the student quote for
  students — each column gets its own outside-voice backing.

---

## 14. Thanks / links
**~0.5 min**
Reuse existing closing slide, update conference/date/link.

---

**Running total: ~19–21.5 min**, back within the 20 min target after cutting the standalone
student-experience slide and the future-work slide. Slide 3's screenshots remain the main
open dependency before this can be built out in `index.qmd`.

---

## Background images

Following the original deck's style: one abstract/loosely-metaphorical unsplash image per
topic-cluster, portrait orientation, muted editorial photography — not literal illustrations.
Adjacent slides on the same sub-topic share an image, as in the original.

Two existing-but-unused assets in `backgrounds/` are strong matches and save re-sourcing:
- `kasia-gajek-UMne1WKuesY-unsplash.jpg` (arrow hitting an archery target) → slide 3.
- `henry-be-lc7xcWebECc-unsplash.jpg` (library shelves + ladder) → slide 7.

| Slides | Image concept | Keywords |
|---|---|---|
| 1. Title | keep existing (coloured pencils) or refresh | "coloured pencils flatlay", "school supplies desk" |
| 2. Application: Monash forecasting | real classroom use | "empty lecture hall", "university classroom desks rows", "winding road horizon" (forecasting angle) |
| 3. Quizzes for teaching stats | assessment hits the mark | **use existing** `kasia-gajek` archery target — "archery target arrow", "dart board bullseye" |
| 4–5. Creating quizzes in Moodle + Cloze deep-dive | fill-in-the-blank pain point | "jigsaw puzzle missing piece", "puzzle piece gap" (now shared across both — same friction theme, back-to-back) |
| 6. Moodle XML format (+ exams mention) | tools that generate the format | "mechanic tool drawer", "wrench set toolbox" (could reuse the existing wrench-drawer image, freed up now that exams doesn't need its own dedicated slides) |
| 7. Literate programming: a primer | writing + code together | **use existing** `henry-be` library ladder — "old library bookshelf ladder", "rows of books knowledge" |
| 8–9. Introducing moodlequiz + how it works | crafting/building the tool | reuse existing paint rollers, or "lego building blocks", "craft workbench tools" |
| 10. Question types | variety/assortment | "assorted stationery flatlay", "colourful buttons jar", "keyboard keys closeup" |
| 11–12. Reusable/reproducible + Randomisation | same structure, different each time | "kaleidoscope pattern colourful", "dice rolling table", "shuffled playing cards" |
| 13. Summary | two audiences, one benefit (now also carries the student quote) | "bridge connecting two sides", "wooden balance scale", "two paths converging" |
| 14. Thanks/links | calm close | keep existing notebook/pen/plants, or "coffee notebook window light" |

*(The "sticky notes/handwritten note" and "monstera leaf/growth" concepts are no longer
needed now that slides 13 (old) and 15 (old) are cut — noting in case either metaphor is
worth repurposing elsewhere.)*
