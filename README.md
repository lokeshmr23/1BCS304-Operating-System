# 1BCS304 · Operating Systems — static website

A single, self-contained study page for **VTU 1BCS304 Operating Systems**
(Semester III, Scheme 2025). Every course fact on it — credits, hours, CIE/SEE
split, COs, module topics, the practical activity — is quoted from the official
2025-scheme syllabus, and the one document mismatch is flagged on the page
instead of being smoothed over.

What is on it: the **course roadmap** and the **two Module 1 lectures**, January
2027 exam-preparation walkthroughs for **all five modules**, the **50-question
practice set with written answers**, the syllabus' five-module table with the
Silberschatz chapters, the CO table, the **25-mark CCA activity** with all ten
printed problems, and a study-time planner.

Same design system as the BCS515B / BCS304 / BCS502 sites — same tokens, same
components, same interactions. No build step, no framework, no dependencies
beyond Google Fonts.

**The page deliberately has no Resources & Community section** (the four
syllabus e-resources sit under Course Outcomes), and no separate "lab" section:
under the 2025 scheme the practical work is a 25-mark **CCA**, so it is
presented that way.

---

## Files

| File | What it is |
| --- | --- |
| `index.html` | The entire site — HTML, CSS and JS in one file (~146 KB) |
| `dr_lokesh_professor_new.png` | Profile photo used in the teacher section |
| `render.yaml` | Render Blueprint for a static deploy |
| `robots.txt` | Allows all crawlers |
| `.gitignore` | Local notes / OS files |

Nothing else is required. Open `index.html` in a browser and it works offline
(only the YouTube players and the Drive PDFs need a network).

---

## Labels — read this once

The course is **1BCS304, VTU 2025 scheme** — exactly how the videos, the
practice set and the official syllabus label it. The syllabus PDF supplied
alongside the videos is the **older BCS303 (2022 scheme)** document, which
describes the same subject as an IPCC with a separate practical: **4 credits,
3:0:2, 40 theory + 20 practical hours, ten lab experiments**.

The page keeps both facts visible:

* course facts, the module table, the COs, the assessment split, the CCA problem
  list and the five-criterion rubric are quoted **exactly** from the
  **2025-scheme 1BCS304 syllabus** — linked twice (the VTU copy and the
  five-page PDF supplied for this build);
* the older BCS303 numbers appear **only** inside one amber flag box and in the
  FAQ, as the explanation for the June/July 2026 paper behind some practice
  questions — it is not linked as this course's syllabus;
* the January 2027 question set is described as independent practice material —
  **not** an official paper and not a prediction.

Confirm with your department which scheme your batch is registered for.

---

## Content rules

* **Nothing is invented.** No June/July 2026 paper is claimed for this course —
  the 2026 paper was BCS303's, and it is only named as the source of some
  practice questions. No lectures beyond Module 1 L1–L2 exist, and the page says
  so.
* **All five walkthroughs are live and embedded.** The eighth supplied link
  (`youtu.be/GQhLkpcX0uY`) went public as *Module 5 | File Systems & Disk
  Scheduling* and now sits fifth in the playlist — no "coming soon" anywhere in
  that section.
* **No CO-to-module mapping** is claimed, because the syllabus prints none.
* **The CCA is not called a lab.** The 2025 syllabus prints ten problems and a
  four-part rubric; the page lists all ten in the syllabus' own order.
* The second PDF on the page is **not** the prescribed textbook — it is
  Dr. Lokesh's own *Operating Systems 1BCS304 — Course & Activity Notes* (95 pp:
  five modules, the ten activities run on Linux with GCC, checkpoint questions,
  viva bank, report format). The prescribed text is Silberschatz **9e**, and the
  page says so rather than implying the notes are the textbook.

---

## Sections

1. **Hero** — the course roadmap player, the facts, and module chips that open
   the matching accordion item.
2. **Why** — what the page is built around.
3. **The series** — a five-module accordion (syllabus topics, chapters,
   walkthrough, lectures, progress), the course-facts panel, the BCS303 flag
   box, and the five-module syllabus table.
4. **January 2027** — the 50-question set with its module ranges, and the five
   in-page walkthrough players with an M1–M5 playlist.
5. **Practical work (CCA)** — the 25-mark activity, its ten problems, 30 h of
   term work, the 18 h Springboard self-learning component and the syllabus'
   five-criterion rubric (Superior 5 → Marginal 1).
6. **Study time planner** — days, hours per day, module selection, day-by-day
   schedule.
7. **Course outcomes** — CO1–CO6 verbatim, the CO→module mapping attributed to
   the notes, plus the four e-resources.
8. **Exam guide** — the printed assessment structure, what the syllabus does not
   print, a four-step routine and a final-week plan.
9. **Teacher**, **FAQ**, **start CTA**, **footer**.

---

## Editing

Everything lives in `os304_data.py`; `build_os304.py` turns it into
`os-site/index.html`.

```bash
python3 build_os304.py                                     # rebuild
python3 -m http.server 8211 --bind 0.0.0.0 --directory os-site
python3 verify_os304.py http://127.0.0.1:8211/index.html   # 269 checks
```

| You want to… | Change |
| --- | --- |
| Publish a new lecture | add `{code, topic, title, url}` to that module's `lectures` |
| Publish a new module walkthrough | set that module's `walkthrough`, add its tuple to `JAN2027["videos"]`, rebuild |
| Swap a walkthrough | edit the `JAN2027["videos"]` tuple — player, playlist and YouTube link follow |
| Replace the practice PDF | `JAN2027["pdf"]` |
| Replace the syllabus PDF | `SYLLABUS_PDF` |
| Replace the course notes PDF | `NOTES_PDF` |
| Change a rubric row | `LAB["rubric"]` (five criteria, 1–5 scale) |
| Update the question ranges | `JAN2027["ranges"]` |
| Change a CO | `OUTCOMES` |
| Change module topics / chapters | that module in `MODULES` |
| Fill the institution | search `[Add institution]` — two places |

---

## Licence / reuse

Teaching material for students. The videos are the channel's own; the syllabus,
the course notes and the practice PDF open from Google Drive; the 2025-scheme
document is also linked at `vtu.ac.in`.
