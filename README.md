<div align="center">

<img src="docs/icon.svg" width="84" alt="CheqMate icon — a white chess piece with a sparkle on an orange tile">

# CheqMate

**Grades a whole batch before the coffee gets cold.**

CheqMate is a plagiarism checker, AI-plagiarism checker and grader for Moodle assignments. Every submission is checked in one pass — copied text against classmates and your reference material, AI-generated content, and rubric-based marks — and the professor gets a highlighted report to review before anything is final.

![Moodle 4.0+](https://img.shields.io/badge/Moodle-4.0%2B-f98012?logo=moodle&logoColor=white)
![Python 3.8+](https://img.shields.io/badge/Python-3.8%2B-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/engine-FastAPI-009688?logo=fastapi&logoColor=white)
![SQLite](https://img.shields.io/badge/store-SQLite-003B57?logo=sqlite&logoColor=white)
![Tesseract OCR](https://img.shields.io/badge/OCR-Tesseract-5b5b5b)
![Status: campus use](https://img.shields.io/badge/status-deployed%20for%20campus%20labs-f59e0b)

<table>
  <tr>
    <td width="33%"><img src="docs/screenshots/card-01-upload-and-parse.webp" alt="01 Upload and Parse — Moodle submissions in, handwritten reports read with Tesseract OCR" width="100%"></td>
    <td width="33%"><img src="docs/screenshots/card-02-grade-and-check.webp" alt="02 Grade and Check — configurable rubric scoring, plagiarism and AI-plagiarism detection" width="100%"></td>
    <td width="33%"><img src="docs/screenshots/card-03-review-and-report.webp" alt="03 Review and Report — professor-in-the-loop review, analytics dashboard, REST API" width="100%"></td>
  </tr>
</table>

<sub><b>01</b> Upload &amp; parse &nbsp;·&nbsp; <b>02</b> Grade &amp; check &nbsp;·&nbsp; <b>03</b> Review &amp; report</sub>

</div>

---

## What is CheqMate?

CheqMate is two pieces that work as one:

- **A Moodle assignment plugin** (`assignsubmission_cheqmate`) that sits beside Moodle's File submissions. When a student submits, it sends the file to the engine, stores the scores, blocks or flags the submission according to your threshold, and gives teachers report and cleanup pages.
- **A Python engine** (FastAPI, with SQLite for fingerprints and cached results) that does the actual work: read the document, fingerprint its text, compare it with the rest of the batch and your reference documents, and score how AI-like it reads.

It was built for campus assignments and lab reports, where submissions are a mix of typed PDFs, `.docx` files and photographed handwritten pages — and where the professor still wants the last word.

```mermaid
flowchart TD
    Student["Student submits in Moodle"] --> Plugin["cheqmate_plugin<br/>assignment submission plugin"]
    Plugin -->|"POST /analyze"| Engine["CheqMate engine (FastAPI)<br/>processor · detector · ai_detector"]
    Engine --> Det["detector.py<br/>5-word shingles · similarity"]
    Engine --> AI["ai_detector.py<br/>heuristics + TF-IDF model"]
    Engine --> DB[("cheqmate.db<br/>fingerprints · cache")]
    Engine -->|"scores · matches · grading"| Plugin
    Plugin --> Teacher["Teacher review<br/>highlighted PDF report"]
```

## What it is not

| It is… | It is not… |
| --- | --- |
| A self-hosted evaluation add-on for Moodle assignments | A Turnitin-style cloud service. Files stay on your Moodle server and your engine machine. |
| One pass that returns plagiarism, AI-plagiarism and rubric signals together | A replacement for Moodle's assignment, grading or rubric system. It plugs into them. |
| A professor-in-the-loop tool: scores are evidence for review | Proof of misconduct. Every score is a signal a human should check. |
| A readable Python engine plus a standard Moodle plugin | A polished product with accounts, a web dashboard or multi-tenant hosting. |

## Features

**One submission, everything checked.**

- **Peer plagiarism** — compares the submission against fingerprints of other students' submissions in the same assignment.
- **Reference material** — compares against "global sources" the teacher uploads per course (past papers, textbook chapters, a solution manual).
- **AI-plagiarism score** — hybrid of writing-style heuristics and a small trained classifier, returned as a 0–100 probability.
- **Grading mode** — against a teacher's grading manual, split into sections, at the strictness you choose.

**Reads the files students actually submit.**

- PDF (typed text, plus OCR of every embedded image and every flat scanned page), `.docx` / `.doc`, images (`.png`, `.jpg`, `.jpeg`, `.tiff`, `.bmp`) and `.txt`.
- Images are pre-processed (grayscale, Otsu thresholding) before Tesseract OCR.
- Every non-empty file in a submission is analysed in turn; the stored result is the last one that completed.

**Plagiarism detection.**

- Text is lowercased and stripped to words, then turned into 5-word shingle fingerprints.
- Similarity is a weighted blend — 70% containment (catches one document copied into another) and 30% Jaccard (dampens tiny coincidental matches).
- Code blocks and the code-like lines are dropped before fingerprinting, so shared boilerplate does not count.
- Sections are skipped per course as comma-separated headings (for example `aim, introduction, code, references`). Once any are set, the engine also skips *aim*, *introduction*, *objective* and *abstract* style headings and resumes at the next section.
- The reported plagiarism score is the **highest** similarity found against any peer or reference document. Matches over 5% are listed in `details`, sorted by score.
- Fingerprints are cached per submission in SQLite so each new submission only compares against what is already there.

**AI-plagiarism detection.**

- `ai_detector.py` looks for machine-written work: three heuristics — burstiness (sentence-length variation), entropy and lexical diversity — combined with a TF-IDF + Logistic Regression classifier (`model/ai_detector_model.pkl`).
- Final score: **70% heuristics + 30% model**. Texts under 100 characters return 0.
- `GET /ai-analysis?text=…` returns the detailed breakdown for inspection.

**Rubric-based grading.**

- Upload a grading manual as a course global source; the engine splits it into sections (tag + page range) you can review in course settings.
- Auto-grading modes per assignment: **disabled**, **full** (compare against the whole manual) or **specific section / experiment only**.
- Strictness (coverage threshold %) decides how much of the reference section must be covered to count as matched; the result reports topic knowledge and lab performance (steps, code and screenshot coverage minus a plagiarism penalty).
- **Punctuality auto-grading** for the rubric: criteria name, deduction amount, deduction interval (days), grace days before deductions start, and a minimum mark floor. Grades can be released immediately on final submission (`auto_submit_grade`) or kept for the professor.

**Teacher tools inside Moodle.**

- **Summary and scores** on the submission, with an option to let students see their own report (`student_view`).
- **Blocking threshold** per assignment — submissions above it are held back and an alert is sent to the course's graders; set 100 to never block.
- **Advanced report** — a PDF with colour-coded highlights of copied passages against up to four best matches (classmates or reference documents), a cover page with legend and real names.
- **Global Sources** — upload, list, download, re-section, mark as the grading manual, or delete reference documents per course.
- **Skip patterns, clear cache** per assignment, **revert** a student's submissions (clears the result and the engine fingerprint so they can resubmit), **clear assignment** (wipes every submission), **download a student's files**, and **recheck / reset rubric grades**.
- A `plagiarism_alert` message provider for notifying graders.

## How it works in one minute

1. **A student submits** a file in a Moodle assignment that has CheqMate enabled.
2. **The plugin** copies the file and posts it to the engine at `POST /analyze` with the submission, assignment, course and context IDs plus the assignment's CheqMate settings.
3. **The engine extracts text** — typed text directly, images and scans through Tesseract OCR.
4. **Plagiarism** — the text is fingerprinted and compared with other submissions in the same assignment and with the course's global sources.
5. **AI detection** — the hybrid scorer returns a probability for the same text.
6. **Grading** — if the course has a grading manual and the assignment uses auto-grading, the matching section is scored for topic coverage and lab performance.
7. **The engine answers** with `plagiarism_score`, `ai_probability`, `details` (each match and its score), `topic_knowledge_score`, `lab_performance_score` and a `grading_details` breakdown, and records the fingerprint in `cheqmate.db`.
8. **The plugin stores the result**, applies the blocking threshold and the punctuality rubric rules, and shows the summary. The teacher can open the advanced report or adjust grades.

## Requirements

| Part | Needs |
| --- | --- |
| Moodle | 4.0 or newer (`$plugin->requires = 2022041900`), with the standard Assignment module and File submissions enabled |
| Python | 3.8+ with pip |
| OCR | Tesseract OCR installed on the engine machine (Windows installer from UB-Mannheim, or `tesseract-ocr` on Linux) |
| OS | Windows or Linux. On Windows, the engine looks for Tesseract in the default install folders; on Linux it uses the one on `PATH` |

Python packages (from `cheqmate_engine/requirements.txt`): FastAPI, Uvicorn, python-multipart, PyMuPDF, python-docx, pytesseract, Pillow, OpenCV (headless), NumPy, scikit-learn, NLTK, langchain-text-splitters, joblib, pandas, SciPy.

## Quick start

### 1. Start the engine

```bash
cd cheqmate_engine
python -m venv .venv
# Windows: .venv\Scripts\activate      Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
uvicorn app:app --host 127.0.0.1 --port 8000
```

Open <http://127.0.0.1:8000/> — you should see the health response for CheqMate Engine. The bundled model (`model/ai_detector_model.pkl`) loads at startup; the engine refuses to start without it.

> Keep the engine on `127.0.0.1` or a private network. It has no authentication and accepts cross-origin requests, so do not expose port 8000 to the public internet as-is.

### 2. Install the Moodle plugin

1. Copy the `cheqmate_plugin` folder into your Moodle install at `mod/assign/submission/`, and **rename the folder to `cheqmate`** — the path must be `moodle/mod/assign/submission/cheqmate`.
2. Log in as an administrator and go to **Site administration → Notifications** to run the plugin installation.
3. Go to **Site administration → Plugins → Assignment submissions → CheqMate** and set the **CheqMate API URL** (default `http://127.0.0.1:8000`). If Moodle runs in Docker and the engine on the host, set it to the address Moodle can reach, and point the engine at the same `moodledata` (the engine translates the Moodle dataroot to `/moodledata` when that directory exists).

### 3. Turn it on for a course

1. Open a course and go to **CheqMate Settings** in the course administration menu.
2. Upload your **reference documents** (Global Sources) and, if you want automatic rubric help, the **grading manual**. Review the detected sections.
3. Add or edit an assignment, open **Submission types → Online text / File submissions → CheqMate**, and enable it. Choose the plagiarism threshold, peer comparison, global-source comparison, AI check, student view and the rubric auto-grading options.

## Configuration reference

| Where | Setting | What it does |
| --- | --- | --- |
| Site admin → plugins | `api_url` | Address of the CheqMate engine (default `http://127.0.0.1:8000`) |
| Assignment → CheqMate | Enabled | Turns checking on for this assignment |
| Assignment → CheqMate | Plagiarism blocking threshold (%) | Submissions scoring above this are held back and graders get a `plagiarism_alert` message; 100 disables blocking |
| Assignment → CheqMate | Peer-to-peer comparison | Compare against other submissions in the same assignment |
| Assignment → CheqMate | Compare with global source | Compare against teacher-uploaded reference documents |
| Assignment → CheqMate | Check for AI content | Adds the AI-plagiarism probability |
| Assignment → CheqMate | Allow students to view report | Students can open their own result |
| Assignment → CheqMate | Auto-grading mode | `disabled`, `full` (whole manual) or `specific` (one section / experiment) |
| Assignment → CheqMate | Grading strictness (%) | Coverage of the reference section needed for a match |
| Assignment → CheqMate | Punctuality auto-grading | Criteria name, deduction amount, deduction interval (days), grace days, minimum mark, immediate release |
| Course → CheqMate Settings | Global Sources | Upload, view, download, delete reference documents; mark one as the grading manual |
| Course → CheqMate Settings | Skip sections | Comma-separated headings excluded from comparison (e.g. `aim, introduction, code, references`) |

## Engine API

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/` | Basic health check |
| `GET` | `/health` | Health plus fingerprint count |
| `POST` | `/analyze` | Analyse one submission (plagiarism, AI probability, grading) |
| `GET` | `/ai-analysis?text=…` | Detailed AI-score breakdown (text must be at least 100 characters) |
| `POST` | `/advanced_report` | Build the highlighted PDF report from the source file and peer matches |
| `POST` | `/global-source/upload` | Store a reference document for a course |
| `POST` | `/global-source/update-sections` | Save the section split of a reference document |
| `POST` | `/global-source/set-grading` | Mark a reference document as the grading manual |
| `GET` | `/global-source/{course_id}` | List a course's reference documents |
| `GET` | `/global-source/download/{course_id}/{filename}` | Download a stored reference document |
| `GET` | `/global-source/exists/{course_id}/{filename}` | Check whether a document is already stored |
| `DELETE` | `/global-source/{course_id}` | Delete a reference document (or all of a course's) |
| `POST` | `/cache/clear` | Clear cached fingerprints and results for an assignment |
| `GET` | `/cache/stats/{assignment_id}` | Cached item counts for an assignment |
| `DELETE` | `/fingerprint/{submission_id}` | Remove one submission's fingerprint (used when reverting) |

### `POST /analyze`

The plugin sends JSON with `file_path` and/or base64 `file_content`, `submission_id`, `context_id`, and optionally `assignment_id`, `course_id`, `check_global_source`, `enable_peer_comparison`, `skip_patterns`, `section_tag` and `grading_strictness`.

It returns:

```json
{
  "status": "processed",
  "plagiarism_score": 41.5,
  "ai_probability": 23.4,
  "details": [
    { "submission_id": 12, "score": 41.5, "source_type": "peer" },
    { "filename": "unit3-manual.pdf", "score": 18.2, "source_type": "global" }
  ],
  "peer_comparison_enabled": true,
  "global_source_checked": true,
  "topic_knowledge_score": 1.8,
  "lab_performance_score": 2.1,
  "grading_details": {
    "topic_knowledge": { "containment": 0.62, "coverage_threshold": 0.5, "strictness": 50, "missing_sections": [] },
    "lab_performance": { "screenshot_score": 0.7, "code_score": 0.8, "steps_score": 0.9, "plag_penalty": 0.1 }
  },
  "message": "Analysis successful"
}
```

## Project structure

```text
CheqMate/
├─ cheqmate_engine/                  Python engine (FastAPI + SQLite)
│  ├─ app.py                         REST API: /analyze, global sources, cache, reports
│  ├─ processor.py                   PDF / DOCX / image / TXT extraction + Tesseract OCR
│  ├─ detector.py                    5-word shingle fingerprints and weighted similarity
│  ├─ ai_detector.py                 AI-plagiarism score: heuristics 70% + model 30%
│  ├─ storage.py                     SQLite store: fingerprints, global sources, cache
│  ├─ reporter.py                    Appends the score summary to PDF/DOCX copies
│  ├─ model/ai_detector_model.pkl    Trained TF-IDF + Logistic Regression model
│  ├─ training/train_ai_model.py     Retraining script (expects dataset/AI_Human.csv)
│  ├─ stop_words_english.txt         Stop-word list
│  ├─ requirements.txt
│  └─ version.php                    Dummy component file for Moodle's plugin manager
├─ cheqmate_plugin/                  Moodle assign submission plugin → mod/assign/submission/cheqmate
│  ├─ lib.php                        Moodle callbacks, file serving, clear-cache fragment
│  ├─ locallib.php                   assign_submission_cheqmate: settings, analysis, grading, revert
│  ├─ db/install.xml                 Tables: settings, results, global sources, course settings
│  ├─ db/messages.php                plagiarism_alert message provider
│  ├─ lang/en/assignsubmission_cheqmate.php   Language strings
│  ├─ settings.php                   Site-wide engine URL
│  ├─ course_settings.php            Global sources, grading manual, sections, skip patterns
│  ├─ advanced_report.php            Hand-off page for the highlighted PDF report
│  ├─ recheck_grade.php              Recalculate rubric deductions
│  ├─ reset_grade.php                Reset a student's rubric grades
│  ├─ revert_submission.php          Revert a student's submissions so they can resubmit
│  ├─ clear_assignment.php           Wipe every submission in an assignment
│  ├─ download_user_assignments.php  Prepare a student's files for download
│  ├─ select_user_download.php       Student picker for the download page
│  └─ submit_assignment.php          Marks a CheqMate submission as final
├─ docs/
│  ├─ icon.svg / icon.png            CheqMate icon
│  └─ screenshots/                   Flow cards: upload & parse, grade & check, review & report
└─ README.md
```

## Retraining the AI-content model

`training/train_ai_model.py` reads `cheqmate_engine/dataset/AI_Human.csv` (columns `text` and `generated`), fits a TF-IDF (5,000 features) + Logistic Regression pipeline, prints the held-out accuracy, and overwrites `model/ai_detector_model.pkl`.

The dataset is **not** included in this repository. Bring your own labelled essays, keep the same two columns, and re-run from `cheqmate_engine/`:

```bash
python training/train_ai_model.py
```

## Status and known limits

CheqMate is in use for campus assignments and labs. Things worth knowing before you rely on it:

- **Plagiarism detection is lexical, not semantic.** It finds shared word sequences after normalisation. Heavy paraphrasing, translation, or renaming variables in code will get past it.
- **AI-plagiarism detection is a hint.** The score is 70% writing-style heuristics and 30% a small classifier trained on a dataset kept outside this repo. Short texts return 0. Use it to decide what to read closely, never as a verdict.
- **OCR quality sets the ceiling.** Typed PDFs and DOCX files are read directly; handwritten or photographed pages depend on scan quality and Tesseract, and poor handwriting will lose marks or matches.
- **The engine has no authentication** and CORS is open to any origin. Keep it on `localhost` or a private network.
- **The repo ships a live database.** `cheqmate_engine/cheqmate.db` (with `-shm` and `-wal`) contains the author's fingerprints and cached results. Delete those three files before a fresh deployment so previous submissions and sources do not carry over. The engine also writes `temp/` and `global_sources/` next to its code at runtime.
- **Retraining needs the dataset**, and the bundled `.pkl` was saved with a particular scikit-learn version (the engine patches a common version mismatch on load, but re-training is the reliable fix).
- **One result per submission.** Every file is analysed, but the stored result is the last one that completes — not a combined score across files.
- **In Docker, paths must line up.** The engine only translates Moodle dataroot paths when `/moodledata` exists in its container.

## Contributors

- [Arshdeep Singh (BibaPutt)](https://github.com/BibaPutt) — author and maintainer
- [Vansh Jindam (Vansh940)](https://github.com/Vansh940) — contributor

## Credits

Built by [Arshdeep Singh (BibaPutt)](https://github.com/BibaPutt), with contributions from [Vansh (Vansh940)](https://github.com/Vansh940).

CheqMate stands on Moodle's assignment subplugin API, FastAPI, PyMuPDF, python-docx, Tesseract OCR, OpenCV and scikit-learn. Moodle is a trademark of Moodle Pty Ltd; CheqMate is an independent plugin and is not affiliated with or endorsed by Moodle.

---

<p align="center">
  <sub><b>#Moodle</b> · <b>#Python</b> · <b>#FastAPI</b> · <b>#SQLite</b> · <b>#TesseractOCR</b> · <b>#scikitLearn</b> · <b>#PlagiarismDetection</b> · <b>#AIDetection</b> · <b>#Grading</b> · <b>#EdTech</b> · <b>#CheqMate</b></sub>
</p>