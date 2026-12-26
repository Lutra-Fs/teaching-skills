# Slides: authoring and review

Read when making, revising or reviewing a slide deck. The deck is how the teacher runs the lesson: speaker notes carry what the teacher says and asks, expected answers, misconceptions and feedback prompts; timings, Extension triggers, fallbacks, sources and design reasons stay in the blueprint (`workflow-lesson.md`). Follow the cohort's Stage language rules in `workflow-lesson.md` section 4, [NESA HSC Glossary](https://www.nsw.gov.au/education-and-training/nesa/hsc/student-guide/glossary) for Stage 6 directive verbs, and [CESE: Managing cognitive load through effective presentations](https://education.nsw.gov.au/about-us/educational-data/cese/publications/practical-guides-for-educators-/managing-cognitive-load-through-effective-presentations).

## 1. Authoring and layout

- **One purpose per slide:** pick a layout from title/opening, explain, worked example, annotated diagram, comparison, student task, check for understanding, recap, or closure (styled per `_brand/theme.md` when present). Cut any slide whose purpose you cannot name; similar purposes look alike, different purposes look different.
- **Word and code budgets (working heuristics, checked by `scripts/lint_slides.py`):** keep teacher-talk slides (title, explain, recap) to about 40 words; student-read working slides (case, task, worked example) up to about 80 words; code to about 15 lines. When a slide overflows, move detail to the student document or notes or split the slide—keep full sentences, the directive verb and every fact the question depends on.
- **Visual design:** use diagrams revealed one step per click whenever teaching a process, mechanism or system comparison; show relationships by layout position rather than prose; put labels on or beside the part they name; keep body text at least 24 pt and task instructions visible while students work.
- **Function before name:** for easily confused terms (e.g. OAuth vs OIDC), show what each does on the diagram first, one part per click, and name them last.
- **Style:** use `_brand/theme.json` colour role names (without `_brand/`, use a neutral style and logo placeholder). Use the body font everywhere except `code` blocks; place phrases on separate lines; use a colon only where a label introduces content; repeat a small logo consistently when the tool has no master slide.
- **Targeted revisions:** edit only the slides that change rather than rewriting the whole deck; re-read the live file immediately before publishing because the teacher may be editing it; keep the teacher's idea (move excess lines to notes rather than deleting); confirm slide identity when the teacher refers to a slide by position.

**Done when** the deck runs from opening to closure, every teaching slide has speaker notes, blueprint timings add up to the period, `scripts/lint_slides.py` passes (or remaining warnings have stated reasons), and every review heading below holds.

## 2. Review checklist

Run `scripts/lint_slides.py <deck folder or file> --period <minutes>` first, then apply every heading below to every slide and its speaker notes. Items marked `(lint)` are also checked by the script. When reporting a review, give each finding as slide, problem, fix, grouped by these headings, most consequential first.

### Every word helps students now

- Labels name the content for students ("We do"); teacher design notes stay in the plan.
- On a task or question slide, the question or task line carries the instruction; cut any second line restating it.
- Keep on screen only what the whole class needs now; leave student-document/Classroom details and platform auto-behaviours (e.g. Google Docs saving) off the slide.
- Use a short topic title as the heading ("Threads") and put the claim sentence in the body ("A web server serves many people at once"). Inside a lesson section, use `"Part: This slide"` with one colon; Do Now, learning intention, task and exit slides use plain titles.
- Drop kickers and secondary labels ("From Lesson 5:", repeated card labels, "If you finish early"). Keep only two labels: the muted formal-term label and, on a separate post-core slide reached on its trigger, `"Extension"` (or the heading in `_teacher_profile.md` §2). Define unfamiliar terms on the slide.
- Write natural prose: keep `"that"` in object clauses; avoid stacked noun compounds, nouns as verbs, inanimate actors, long subject-verb gaps and paired slogans; keep the mentor's own phrasing and genre forms ("The app must …").
- Link back to earlier lessons by lighting up the same boxes on the familiar diagram; vary opening and closure formats across consecutive lessons unless the blueprint gives a learning reason.

### Questions leave the thinking to students

- Keep questions neutral—remove presupposing words (`still`, `fully`, `only`, `really`, `even`, `just`, `already`) `(lint)`.
- Open questions and task lines start with a cohort-appropriate directive verb (Stage 6: NESA glossary verbs beyond recall; Stage 4: everyday verbs, plain sentences, no bold key words or abstract verbs like Assess/Justify).
- Every question is concrete and answerable from what is on screen in words students already have; the teacher names the formal term after students answer.
- Success-criteria slides match the blueprint's `"I can …"` statements word for word and check the core only. Continuation steps sit as the final numbered step of the main task; fast-finisher prompts appear only on a post-core `"Extension"` slide.
- Progressive disclosure: show only the step reached so far (agenda and later steps stay in the plan, title slide included); check every click-reveal so no answer appears while a question is being asked.

### Students can do it

- Match reading level to the cohort (regulator pages, company statements, plain summaries); teach every required concept on its own slide first; model on a different case from the one students analyse; use only school-permitted apps.

### Standard practice and teacher operability

- Follow `_teacher_profile.md` for citations, online posts and grouping, and `_course_context.md` for class context; write evidence status into the sentence ("The OAIC alleges …"); reuse taught acronyms ("MFA"); discuss orally what can be discussed; name chunks by content (`"Part 1: …"`).
- Every teaching slide has speakable notes; timings live in the blueprint and sum to the period `(lint)`. Put formal/legal terms in a small muted label and explain them plainly in the notes.

### Format and accessibility

- Phrases on separate lines, few colons, body font everywhere except code `(lint)`.
- WCAG 2.2 AA: text contrast ≥ 4.5:1, graphics/UI ≥ 3:1; never rely on colour alone; decorative glyphs `aria-hidden`.
- If the slide tool supports click-to-reveal, test one reveal in present mode.

### Cross-file sync (applies to plans and worksheets without slides too)

- Change once, change everywhere: update notes, lesson plan, teacher guide, student task, Classroom post, quiz, marking guidelines, previous lesson's "next" slide and every `"Slide N"` pointer in the same round.
- Keep slide order, examples and terms aligned across all files of a lesson; map every worksheet question to a teaching slide (marking slides without questions teach-only). Slides may show less than handouts, never something different; paper/no-device adaptations keep a way to answer each task.
- **Done when** a search finds the old wording in no file.
