# 美甲筆試模擬題

An interactive multiple-choice mock exam web app for nail technician written exams, built as a single HTML file.

## Features

- **64 questions** across 9 topic sections
- **Progress bar** tracking answered questions in real time
- **Show Answer toggle** — flip on to reveal the correct answer (highlighted in yellow) beside each question at any time
- **Submit & grade** — after submitting, every option is highlighted green (correct) or red (wrong), with a final score and pass/fail result
- **Reset** to retake the exam from scratch
- **Reference diagrams** embedded alongside relevant questions:
  - Nail anatomy diagrams (side view + top view) sticky beside Q1–25
  - Individual nail shape images (A–E) inside Q55–59
  - Step diagram inside Q63
- **Passage/cloze blocks** displayed above fill-in-the-blank question groups (Q26–39)
- **Flowcharts** rendered above procedure questions (Q48–52, Q53–54)
- Responsive — works on desktop and mobile

## Structure

```
.
├── 美甲筆試模擬題.html   # Main app (single file)
└── img/                  # Reference images used by the app
    ├── nail_structure_side.png
    ├── nail_structure_top.png
    ├── nail_shape_a.png
    ├── nail_shape_b.png
    ├── nail_shape_c.png
    ├── nail_shape_d.png
    ├── nail_shape_e.png
    └── q63.png
```

## Usage

Open `美甲筆試模擬題.html` directly in any modern browser — no server or build step needed.
