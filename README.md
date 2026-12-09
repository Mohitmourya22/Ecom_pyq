# E-Commerce & Strategic IT PYQ Master Guide

A browser-based study resource for CSVTU E-Commerce and Strategic IT exam preparation. The repository contains an exam-question study guide and a separate CT-1 practice quiz, both implemented as standalone HTML pages.

## Contents

- **[PYQ Master Guide](index.html)** — organizes 59 official previous-year questions from 2023–2025 with topic-based study material and answers. Use the search and year filters to find questions, navigate individual answers, review exam analysis, and print an answer sheet.
- **[CT-1 Master Quiz](Quiz/index.html)** — an interactive quiz for testing your E-Commerce and Strategic IT knowledge. It supports question navigation, answer selection, quiz completion, and restarting.

## Use

No build step or package installation is required. Open either HTML file in a modern web browser. To serve the pages locally, run this from the repository root:

```sh
python3 -m http.server 8000
```

Then visit <http://localhost:8000> for the PYQ guide or <http://localhost:8000/Quiz/> for the quiz.

## Project structure

```text
.
├── index.html       # PYQ study guide
└── Quiz/
    └── index.html   # CT-1 interactive quiz
```
