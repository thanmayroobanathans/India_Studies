# India Studies Final Exam Trainer

An adaptive practice quiz for **BAHUM101 India Studies (1-0-0-1)**. It has 692 multiple-choice questions in 39 topics across all six modules. The mode of evaluation is Quiz and FAT.

Open `index.html` in a browser, or use the GitHub Pages site. It has no build step and no dependencies, and your progress is saved in your browser. It uses the same engine as the EVS trainer.

## Modules covered
| Module | Hours | Questions |
|---|---|---|
| M1 Traditional Knowledge, Culture & Civilization | 3 | 117 |
| M2 Science, Technology & Knowledge Traditions (IKS, NEP 2020) | 3 | 135 |
| M3 Introduction to the Indian Constitution | 3 | 130 |
| M4 Rights, Duties & Governance Structure | 3 | 173 |
| M5 Constitutional Processes | 2 | 109 |
| M6 Contemporary Relevance | 1 | 28 |

## Modes
Adaptive practice, Mock exam (40 Q, split by module), Fix my mistakes, Trap drill (look-alike Articles, Amendments and years), Unseen only, and Topic drill. The engine is the EVS trainer's (a Kalman filter per topic, Thompson sampling, half-life review and a Monte Carlo score prediction), with three changes for this larger bank: about 65% of draws in a topic are new questions while any remain, missed questions come back only about 60% of the time while new ones remain, and about 20% of topic picks go to topics you have never been tested on.

## Sources and limits
- Questions follow the syllabus topics and the Basu book supplied (9th edition). The syllabus prescribes the 23rd edition (2018), so anything after the 9th edition, such as the 61st to 106th Amendments, comes from current public sources, not the book.
- The mock exam length (40 questions) is copied from the EVS trainer. Change `40` in `index.html` if the Quiz or FAT pattern differs.
- Questions were written without access to past papers. Check any answer your faculty teaches differently.


## Verification status
- **Engine:** tested with a simulated student. Over 400 draws it saw 167 distinct questions and covered every topic, and the score prediction stayed near the student's true level.
- **Modules 3-5 against D.D. Basu, *Introduction to the Constitution of India* (9th ed.):** every question was matched against a high-resolution scan of the book. 265 of the 412 explanations now cite a Basu page, using the book's printed page numbers. 85 more are marked as later than the 9th edition (amendments after 1980, recent cases, panchayats, GST and so on) or not covered by it.
- **Places where Basu differs, noted in the explanations:**
  - Basu p. 275 still puts education and forests in the State List, but the 42nd Amendment moved them to the Concurrent List.
  - Basu's footnote on p. 28 dates the Objectives Resolution motion to 9 Dec 1946. The debates record 13 Dec 1946.
  - Basu p. 18 ties the members' signing to 26 Nov 1949. Standard sources give 24 Jan 1950.
  - Basu p. 339 still gives 21 as the voting age.
  - Basu's list counts are 97 Union, 62 State and 52 Concurrent, as amended to 1978.
- **No Basu page:** these points are general history (freedom struggle events, Constituent Assembly committee chairs), standard GK (sources of borrowed features) or current affairs and welfare schemes. They rest on general and government sources.
- **Modules 1-2:** the IKS Division (Oct 2020), the WIPO GR and TK treaty (24 May 2024), Axiom-4 (25 Jun 2025), the 11 classical languages (Oct 2024) and the VB-G RAM G Act (in force 1 Jul 2026) were checked against official pages. The Shikha Jain textbook was not available, so the rest of Modules 1-2 rests on general sources.
- The syllabus prescribes Basu's 23rd edition. Page numbers here are for the 9th edition, so use them to find the topic, not the exact page.
