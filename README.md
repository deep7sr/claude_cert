# claude_cert

Study material for the Anthropic Claude certification exams.

## `index.html` — CCDV-F Warroom

A self-contained study page for **Claude Certified Developer – Foundations (CCDV-F)**.
Open it in any browser; no build step, no network access required.

- All 8 blueprint domains taught inline, ordered by exam weight
- 10-day roadmap with progress tracking (saved in browser localStorage)
- Closed-book quick reference for the memorization-heavy facts
- Interactive 53-question practice exam with per-domain scoring against the 75% target

Built from the CCDV-F blueprint (Exam Guide v1.0, July 2026), Anthropic's current API
reference, and Matthew Purcell's practice set and exam review.

### Source PDFs

The uploaded PDFs in this repo are the source material:

| File | Contents |
|---|---|
| `1784425507434.pdf` | CCDV-F practice set — 53 questions + answer key |
| `1786162352698.pdf` | CCAR-F practice set v2 — 60 questions + answer key |
| `instructor_...Architect+–+Foundations+Exam+Guide.pdf` | Official Anthropic CCAR-F exam guide |
| `The Claude certification exams_ an honest review.pdf` | Purcell's review of all four exams |

### Known correction

The CCDV-F answer key prints **A, D** for question 5.9, but its own rationale describes
option **C** (fast mode) and lists A, B and D under "why not the others". The correct
answer is C. The page reflects this and flags the discrepancy.
