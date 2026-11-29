# Sulojan Rajkumar: portfolio and CV

This repo holds two deliverables. Keep both up to date and consistent with each other.

| | CV | Portfolio |
|---|---|---|
| Source | `resume/main.tex` (LaTeX) | `index.html`, `styles.css`, `main.js` |
| Published | PDF, linked from the site (Google Drive link in `index.html`) | GitHub Pages: https://sulojan2027.github.io/portfolio/ |
| Role | The complete record: every project, role, competition, award, certification, skill, referee | An overall view of me, like an academic homepage. Does **not** replicate the CV |

## The rule: CV vs portfolio

- **CV = everything.** All projects (including minor ones), full education (A/L and O/L), all competitions, certifications, awards, volunteering, referees.
- **Portfolio = the overall picture**, modelled on https://brjathu.github.io/ and https://tharindu-nirmal.github.io/:
  first-person intro with research interests, education, selected work and other projects, then experience last.
  No certifications, awards or skills sections (removed on purpose). Anything detailed lives in the CV.
- When a project, role or date changes, update **both** (where it appears on the portfolio) and check they agree.
- **Updating the CV means adding, not rewriting.** Add new entries; leave existing entries' wording, bullets, skills and certifications exactly as they are unless I ask for a specific change. Only fix an existing entry when I've given a correction, and say so.

## Audience and tone

- PhD admissions and research internships first (EPFL, Australian universities), industry second.
- Research interests: **computer vision, multimodal learning and embodied AI**: how models perceive, reason about and act in the physical world. Sub-themes: VLMs for spatial reasoning and planning; efficient, reliable perception for autonomous systems.
- First-person, plain voice. No marketing language.

## Honesty rules (important)

- Every number must be a real, defined result from the repo/README. Never invent results, dates or roles.
- State **my** contribution precisely on team projects; credit teammates' parts.
- Don't round or rephrase GPA, ranks, dates or results.
- If a fact is unknown (a role, a date, a result), ask instead of guessing.
- Images from other sources need a credit line or replacement before publishing.

## Facts to keep consistent

- Email: sulojan1204@gmail.com (site builds it from `data-user`/`data-domain` in `index.html`; CV header).
- B.Sc. Eng (Hons) Electronic & Telecommunication Engineering, University of Moratuwa, Feb 2023 – Dec 2027 (expected). GPA 3.89/4.0, Dean's List all six semesters.
- G.C.E. A/L: 3 A's, Z-score 2.6030, District Rank 1, Island Rank 75 (top 0.2%). O/L: 9 A's (CV only).
- AI Engineer Intern, Dec 2025 – Jun 2026: **TeaAI** is the company's web name (https://www.teaai.ai/), **Pekoe Pvt Ltd** the registered name. Both are correct; write "TeaAI (Pekoe Pvt Ltd)" or similar.
- Research Assistant (part-time), UAV mission planning & VLMs, Jan – Apr 2026, supporting a graduate student. **Not an author** of MissionBench.
- No Google Scholar profile yet. No News section yet (to be added later).

## Projects

Status as of Nov 2026. "Portfolio" says where it appears on the site.

| Project | Links | Status | My role / key facts | Portfolio |
|---|---|---|---|---|
| AutoLayout: PCB layouts from schematics with a VLM | (repo not public yet) | Final-year project, Jun 2026 – present | VLM pipeline, schematic images + netlists → JSON layout for EDA | Selected #1 |
| FaceVitals (IEEE Signal Processing Cup 2027) | (none yet) | Team competition, in progress | HR, SpO₂, BP from RGB face video only (rPPG). **Mine:** face detection and ROI detection. | Selected #3 |
| Reproducing research papers | see three rows below | | Grouped as one entry on the site; separate entries in the CV | Selected #2 |
| ↳ RT-DETR from scratch | https://github.com/Sulojan2027/rt-detr-from-scratch | Completed, team of 2 | **Mine:** backbone, hybrid encoder (AIFI+CCFF), post-processing, data pipeline, COCO eval, TensorRT export, benchmarks. **Teammate:** query selection, decoder, matcher, losses. 46.4/53.1 AP vs paper 46.5/53.1, using the authors' weights (not retrained); R50 1.67× faster than YOLOv8-L (TensorRT FP16, RTX 3090) | |
| ↳ ViT from scratch | https://github.com/Sulojan2027/Vision_Transformer_from_paper | Completed, 2025 | CIFAR-10: 60.99% scratch, 95.67% fine-tuned, 88.71% ResNet | |
| ↳ PaliGemma from scratch | https://github.com/Sulojan2027/paligemma-pytorch-scratch | In progress | SigLIP encoder, Gemma LM, projector, preprocessing. No results yet; repo README is empty | |
| EKF joint-angle estimation | https://github.com/Sulojan2027/ekf-pose | Completed, 2026 | 4× lower knee-angle jitter (mean angular acceleration, 5.41 → 1.30 deg/frame²) on 37 Penn Action clips; ground truth = Penn Action human annotations; 0.52 ms/frame | Selected #4 |
| PCB defect detection (YOLOv8) | https://github.com/Sulojan2027/PCB_Defect_Detect · demo https://pcb-defectdetect.streamlit.app/ | Completed, 2025 | 0.941 mAP50, 18.4 ms/image | Other #1 |
| Open-vocabulary object navigation in ROS 2 | https://github.com/Sulojan2027/ros2-vision-autonomy | In progress, Sep 2026 – | DINOv2 matcher (Python) → 2D box → C++ node with RGB-D + intrinsics → 3D goal → Nav2/own control. Done: ROS 2/Gazebo foundation, YOLO baseline (8.7 ms/frame), driveable robot. Now: first C++ controller | Selected #5 |
| MissionBench | https://gomtae.github.io/publications/missionbench · https://arxiv.org/abs/2607.22014 | RA work | **Mine:** (1) Python pipeline that parses AirSim trajectory data into TPV visualizations; (2) HSV road-mask + centre-of-gravity direction arrow drawn on the next frame sent to the VLM (path following); (3) ran simulation experiments and evaluations across environments | Selected #6 |
| Tea leaf disease classification | https://github.com/Sulojan2027/Tea-leaves-defect-detection-ResNet-EfficientNet-and-ViT- | 2025 | 91.5% val acc, macro F1 0.917 | Other |
| EloQ (Meta Aria Gen 2) | https://github.com/designthinking-lk/team-d-website · https://eloq.designthinking.lk/ | ICE 2026 bootcamp, team | Gaze heatmap and attention timeline; co-designed portal | Other |
| NFC attendance logger | https://github.com/rajinthanr/attendance-management-system | Team of 3, 2026 | NFC front end (antenna, matching) and power analysis: 1.8 µA off, 108 µA scanning, ~17 months on 1000 mAh | Other |
| Capacitive torque sensor | https://github.com/Sulojan2027/Capacitive-Torque-Sensor | Group, 2025 | Altium PCB, signal processing, MATLAB | Other |
| Analog wall-following robot | https://github.com/Sulojan2027/Analog-Wall-Following-Robot | Group, 2024 | No microcontroller | Other |
| Smart MediBox | (no link) | | IoT pillbox, MQTT, Node-RED | CV only |
| IntelliHack 5.0, Data Storm 7.0, SLRC 2024 finalist, IoT Challenge 2026 finalist | IntelliHack: https://github.com/Sulojan2027/IntelliHack-Customer_Segmentation | | | CV only |

## Other links

- GitHub https://github.com/Sulojan2027 · LinkedIn https://www.linkedin.com/in/sulojan-rajkumar-b69498297/ · Hugging Face https://huggingface.co/Sulojan
- CV PDF (Drive): https://drive.google.com/file/d/1bCWLywMF7AknFmNwC5kJ0KiaZcgKQe3m/view?usp=sharing (re-upload after rebuilding the CV)
- Coursera profile: https://www.coursera.org/user/c56661a55bafc0acf9ac8646a8ecc19b
- Certificates (CV only): Agentic AI, VLM Bootcamp, Improving Deep Neural Networks, Advanced JAX, PyTorch Bootcamp, ML Specialization, Neural Networks and Deep Learning, Advanced Learning Algorithms. Links are in `resume/main.tex`.

## Working in this repo

- **Portfolio:** static site, no build step. Each project holds a `<template class="work-detail">` (gallery + write-up) that `main.js` opens in a dialog; any `.work-card__open` button inside a `.work-card` opens it.
  Project images go in `images/projects/<folder>/` as WebP; EKF demo videos are in `videos/ekf_pose/`.
  After a change, check desktop and mobile, light and dark (headless Chrome screenshots work: `google-chrome --headless=new --screenshot=… --window-size=1440,3000 file://$PWD/index.html`).
- **CV:** `resume/main.tex`, built to `resume/main.pdf` (PDFs are git-ignored). Needs the `fontawesome5` package, which is not installed system-wide.
  Local build without installing it: download https://mirrors.ctan.org/fonts/fontawesome5.zip, unzip to a temp dir `$F` (gives `$F/fontawesome5/{tex,tfm,type1,enc,map}`), then from `resume/`:
  `FA=$F/fontawesome5; TEXINPUTS=".:$FA/tex//:" TFMFONTS=".:$FA/tfm:" T1FONTS=".:$FA/type1:" ENCFONTS=".:$FA/enc:" TEXFONTMAPS=".:$FA/map:" pdflatex -interaction=nonstopmode '\pdfmapfile{+fontawesome5.map}\input{main.tex}'` (run twice).
  One harmless error comes from the template header (`\vspace{2 pt} \\` after a blank line); the PDF is still produced.
  Update "Last updated in …" in the preamble when editing.
- Edit HTML with exact, unique matches; a non-greedy regex across `<li>`/`</li>` once broke a nested template.
- Commit only when asked, in small commits. Work happens on the `simplify` branch until merged.

## Open items

- Image credits for `images/projects/facevitals/face.webp` and `images/projects/papers/paper.webp` (sources unknown).
- News items and Google Scholar link (later).
- The Drive CV PDF must be re-uploaded after the CV is rebuilt.
