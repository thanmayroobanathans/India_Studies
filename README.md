# India Studies Final Exam Trainer

An adaptive practice quiz for **BAHUM101 India Studies (1-0-0-1)**: 692 multiple-choice questions in 39 topics, covering all six modules. The course is evaluated by Quiz and FAT.

**Live site:** https://thanmayroobanathans.github.io/India_Studies/

## Getting started

Use the live site, or open `index.html` in any modern browser. There is no build step and no dependency to install. Progress is saved in the browser's `localStorage`. Pushes to `main` are published to GitHub Pages by `.github/workflows/jekyll-gh-pages.yml`.

## Coverage

| Module | Hours | Questions |
|---|---|---|
| M1 Traditional Knowledge, Culture & Civilization | 3 | 117 |
| M2 Science, Technology & Knowledge Traditions (IKS, NEP 2020) | 3 | 135 |
| M3 Introduction to the Indian Constitution | 3 | 130 |
| M4 Rights, Duties & Governance Structure | 3 | 173 |
| M5 Constitutional Processes | 2 | 109 |
| M6 Contemporary Relevance | 1 | 28 |

## Study modes

| Mode | Purpose |
|---|---|
| Adaptive practice | Chooses the next question from what you know and what you are about to forget |
| Mock exam | 40 questions, split across modules |
| Fix my mistakes | Only questions you have answered wrongly |
| Trap drill | Look-alike Articles, Amendments and years |
| Unseen only | Questions you have not yet answered |
| Topic drill | Any single topic |

## How it works

The engine is the EVS trainer's: a Kalman filter per topic, Thompson sampling for topic choice, half-life regression for review timing and a Monte Carlo score prediction. Three changes suit this larger question bank:

- while unseen questions remain in a topic, about 65% of draws are new questions;
- missed questions return only about 60% of the time while new ones remain;
- about 20% of topic picks go to topics you have never been tested on.

## Sources and verification

- **Modules 3–5** were checked question by question against a high-resolution scan of D. D. Basu, *Introduction to the Constitution of India* (9th ed.). 265 of the 412 explanations cite a Basu page using the book's printed numbering; 85 more are marked as later than the 9th edition (amendments after 1980, recent cases, panchayats, GST and similar) or not covered by it.
- **Where Basu differs from current law or the record**, the explanation says so:
  - p. 275 places education and forests in the State List; the 42nd Amendment moved them to the Concurrent List.
  - The footnote on p. 28 dates the Objectives Resolution motion to 9 December 1946; the debates record 13 December 1946.
  - p. 18 ties the members' signing to 26 November 1949; standard sources give 24 January 1950.
  - p. 339 still gives 21 as the voting age.
  - List counts are 97 Union, 62 State and 52 Concurrent, as amended to 1978.
- **Points without a Basu page** are general history (freedom-struggle events, Constituent Assembly committee chairs), standard general knowledge (sources of borrowed features) or current affairs and welfare schemes, drawn from general and government sources.
- **Modules 1–2:** the IKS Division (October 2020), the WIPO treaty on genetic resources and traditional knowledge (24 May 2024), Axiom-4 (25 June 2025), the 11 classical languages (October 2024) and the VB-G RAM G Act (in force 1 July 2026) were checked against official pages. The Shikha Jain textbook was not available, so the rest of Modules 1–2 relies on general sources.
- **Engine:** a simulated student saw 167 distinct questions in 400 draws and covered every topic; the score prediction stayed close to the student's true level.

## Limitations

- The syllabus prescribes Basu's 23rd edition (2018); page numbers here are from the 9th edition, so use them to locate a topic rather than an exact page. Later material, such as the 61st to 106th Amendments, comes from current public sources.
- The 40-question mock length is inherited from the EVS trainer. If the Quiz or FAT pattern differs, change `40` in `index.html`.
- Questions were written without access to past papers. Where your faculty teaches an answer differently, follow the faculty.
