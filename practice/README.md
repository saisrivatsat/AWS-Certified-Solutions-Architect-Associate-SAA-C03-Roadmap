# Cloud Architect | Exam Studio

A dependency-free, independent practice simulator for SAA-C03. Designed with a midnight navy, champagne gold and ivory palette. Not affiliated with AWS or Pearson VUE.

## Run locally
Download or clone this repository, then open `practice/index.html` in a browser. No build or npm installation is required. Alternatively serve the repository root using `python3 -m http.server 8000` and open http://localhost:8000/practice/.

## Publish with GitHub Pages
In the repository Settings → Pages, select Deploy from a branch, main, /(root), then Save. Once Pages deployment succeeds, open the repository's Pages URL followed by /practice/. This app does not automatically enable hosting.

## Features
- 65 independently written questions: 20 security, 17 resilience, 15 performance, 13 cost.
- Full mock with 130 or 140 minute countdown, 20-question mixed practice and individual domain sets.
- Randomized question/option order, exact-count multi-select, clear answer, previous/next, navigator.
- Flagging, incomplete/answered filters, final submission confirmation and automatic expiry.
- Local progress and attempt history, score breakdown and answer explanations.
- No official questions, uploaded PDF, private bank, external analytics or login.
- All bundled original questions are visible to anyone who can inspect the browser files. A truly private authorized question bank would require a separate authenticated server; a static website cannot protect delivered content.

Scores are practice percentages, not scaled AWS scores. The question bank is a starter educational collection; it does not claim to represent actual exam questions or official difficulty. Standard exam duration is 130 minutes; 140 minutes is an optional extended simulation setting.

Resources: [SAA-C03 official guide](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03.html), [AWS certification page](https://aws.amazon.com/certification/certified-solutions-architect-associate/), [AWS certification prep](https://aws.amazon.com/certification/certification-prep/).
