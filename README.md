# Interactive Exam Simulators

A collection of **zero-dependency, single-file web applications** designed to simulate high-stakes standardized exams directly in the browser. Built with pure HTML5, CSS3, and Vanilla JavaScript—no frameworks, no build steps, and no backend required.

## Live Demos
- **CAT SKD CPNS 2026 Simulator:** [Launch Demo](https://dheairfan267.github.io/interactive-exam-simulator/cpns-skd-simulator/)
- **TOEFL ITP Practice Simulator:** [Launch Demo](https://dheairfan267.github.io/interactive-exam-simulator/toefl-itp-simulator/)

---

## Projects

### 1. CAT SKD CPNS 2026 Simulator
![CAT SKD CPNS Preview](./cpns-skd-simulator/preview.png)

An interactive Computer Assisted Test (CAT) simulation modeled after Indonesia's civil service selection exam.

**Key Features:**
- **110 Full-Length Questions:** 30 TWK, 35 TIU (including dynamically rendered inline SVG figural reasoning items), and 45 TKP questions with weighted scoring (1–5).
- **Realistic Exam Engine:** 100-minute countdown timer, answered/unanswered counters, and keyboard shortcuts (`A–E` to answer, arrow keys to navigate).
- **Data Integrity & UX:** Automatic Fisher-Yates option shuffling and `localStorage` auto-save to prevent progress loss.
- **Post-Exam Analytics:** Subtopic performance breakdown and review filters for incorrect or low-scoring answers.

### 2. TOEFL ITP Practice Simulator
![TOEFL ITP Preview](./toefl-itp-simulator/preview.png)

A realistic browser-based practice environment replicating the full 140-question ETS Level 1 structure.

**Key Features:**
- **Complete 3-Section Structure:** 50 Listening, 40 Structure & Written Expression, and 50 Reading questions across five academic passages.
- **Strict Exam Mode (Listening):** Uses the **Web Speech API** with prioritized natural TTS voices, adjustable speed, micro-pauses, one-time auto-play, and 12-second response intervals.
- **Reading & Timer Precision:** Numbered reading lines (`5, 10, 15...`) with synchronized horizontal scrolling, plus 5-minute and 1-minute audio/visual warnings via the **Web Audio API**.
- **Scoring & Reporting:** Automated raw-to-scaled score conversion (`310–677`) with `.txt` report export and print-ready PDF styling (`@media print`).

---

## Tech Stack & Core Concepts
- **Frontend:** HTML5, CSS3 (Responsive Grid/Flexbox, `@media print`), Vanilla JavaScript (ES6+)
- **Browser APIs:** Web Speech API (TTS), Web Audio API, `localStorage`
- **Graphics & Algorithms:** Inline SVG, Fisher-Yates Shuffle Algorithm
- **Deployment:** GitHub Pages (zero-build static hosting)

## Running Locally
1. Clone this repository:
   ```bash
   git clone [https://github.com/dheairfan267/interactive-exam-simulator.git](https://github.com/dheairfan267/interactive-exam-simulator.git)


