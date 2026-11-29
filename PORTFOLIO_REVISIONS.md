# PORTFOLIO_REVISIONS.md — Make the site simple, crisp and research-first

> **For the AI agent in VS Code:** this brief describes changes to my portfolio at https://sulojan2027.github.io/portfolio/ (this repo). Read it fully, then work through Section 6 in order. **Ask me before** anything in Section 5. Show me a summary of each change (or a local preview) before committing. Don't rewrite the whole site in one go: make the changes in small commits so I can review them.

---

## 1. Goal

The site should read like a **clean academic homepage** that also works for industry recruiters:
- A professor should understand my research direction and best evidence **within 60 seconds**.
- Less decoration, fewer cards, fewer chips; more white space and clear hierarchy.
- Nothing should look template-generated. Every number shown must be a real, meaningful result.

**Audience priority:** PhD admissions and research internships first (EPFL, Australian universities), industry second.

---

## 2. Current state (from screenshots)

- Visual style: "scrapbook / neo-brutalist": tape stickers on every card, a tilted polaroid photo, thick offset drop shadows on every card, numbered section headings (`02 Education`, `04 Selected Work`), yellow highlight tags, many stat chips and tag pills.
- Sections: About → Research Interests → Education → Experience → Selected Work (10 large cards) → Skills → Achievements & Activities (timeline cards) → Certifications → Scholarships → Leadership → Contact.
- Light/dark toggle exists and works; keep it.

---

## 3. Design changes (visual)

### 3.1 Remove decoration
- [ ] **Remove the tape stickers from all cards.** Keep at most one on the profile photo, or remove it there too.
- [ ] **Remove the thick offset drop shadows** from cards. Use a thin 1px border or a very soft shadow instead. Many sections (Education, Skills, Experience) don't need card boxes at all: use plain text with spacing.
- [ ] **Remove the section numbers** (`02`, `03`, `04`...). Keep plain headings.
- [ ] **Profile photo:** straighten it (no tilt), remove the polaroid frame, use a simple rounded or square crop, slightly smaller.
- [ ] **Hero:** reduce the name font size moderately; keep the yellow tag only if it stays subtle, or replace with plain small text.
- [ ] Keep the current colour palette (navy, teal, cream) but use the accent colours sparingly: links and one or two highlights only.

### 3.2 Typography and layout
- [ ] One content column, max width ~720–760px for text; consistent vertical spacing between sections.
- [ ] Body text 16–17px, line-height ~1.6. Headings with clear but modest size steps.
- [ ] Project list: replace the large 2-column image cards with a **compact list layout**: small thumbnail on the left (~160–200px wide), title, one- or two-line description, links on the right/bottom. (Like typical academic pages: image + title + authors/venue + links.)
- [ ] Remove the timeline-card style in Achievements; use a simple list with the year aligned left.
- [ ] Check mobile layout and dark mode after every change.

### 3.3 Stat chips and tags
- [ ] **Remove stat chips that aren't real results.** Delete: "VLM / schematic → layout", "JSON / EDA-importable output", "4 sensor streams", "3-day bootcamp build", "0 microcontrollers", "Only analog components", "8 engineers", "PCAP04 capacitance-to-digital".
- [ ] For projects that keep metrics, show **at most one or two key numbers inline in the description**, not as chip boxes. E.g. "reaches 0.941 mAP50 at 18.4 ms per image".
- [ ] Reduce tech tag pills to 3–4 per project, plain small text (e.g. `PyTorch · YOLO · OpenCV`), not coloured pills.

---

## 4. Content changes

### 4.1 New page order
1. **Header/hero**: photo, name, one-line title, 3–4 sentence bio, links (CV, email, GitHub, Scholar when available, LinkedIn, Hugging Face).
2. **News** (new, short): 3–6 dated one-line items, newest first.
3. **Publications** (new) — only if I confirm authorship (Section 5).
4. **Research / Selected projects**: 5 projects (Section 4.4).
5. **Other projects**: compact one-line list (Section 4.5).
6. **Experience**: two entries, plain text.
7. **Education**: compact.
8. **Awards & honours**: short list.
9. **Skills**: one compact block (optional; could merge into CV).
10. **Footer**: email, last updated date.

Update the nav to match: `About · Publications · Projects · Experience · CV` (drop "Activities"; "Contact" can be the footer).

### 4.2 Hero / bio
- [ ] Keep it to 3–4 sentences. Suggested direction (adapt the wording, keep my voice):
  > I'm a final-year Electronic & Telecommunication Engineering student at the University of Moratuwa, Sri Lanka. I work on computer vision and vision-language models, especially how models perceive, reason about and act in the physical world. Currently I'm building AutoLayout, a VLM pipeline that turns circuit schematics into PCB layouts. Previously I was a research assistant on UAV mission planning with multimodal LLMs (MissionBench) and an AI engineer intern.
- [ ] Keep the "Open to PhD positions…" line, but as one plain sentence, not a boxed callout.
- [ ] Remove "I enjoy building systems end to end, from sensors and circuits to trained models and deployed interfaces" OR shorten it to fit naturally; it currently reads generic.

### 4.3 Research interests
- [ ] Replace the broad list (Computer Vision, Multimodal Learning, World Models, Applied AI, Autonomous Systems) with **one or two specific sentences backed by my work**, e.g.:
  > Vision-language models for spatial reasoning and planning (MissionBench, AutoLayout), and efficient, reliable perception for autonomous systems (EKF pose estimation, ROS 2 vision).
- [ ] Remove "World models" and "Applied AI" unless I tell you I have work to back them.

### 4.4 Selected projects (keep 5, in this order)
1. **MissionBench** (move to Publications if confirmed; otherwise first project). State my exact contribution.
2. **AutoLayout** (in progress). Use a real figure when available (schematic input + generated layout) instead of the concept SVG; until then, a smaller version of the current graphic is fine.
3. **EKF joint-angle estimation**. Fix the precision of claims:
   - Say where "truth 120°" comes from (simulated ground truth or manual annotation).
   - Define "4× smoother" (e.g. "4× lower mean angular acceleration (jitter)").
   - Keep the figure; it's strong.
4. **Vision Transformer from scratch**: one line with the key result (61% from scratch vs 95.7% fine-tuned vs 88.7% ResNet) and one line on the lesson learned.
5. **PCB defect detection** *or* **ROS 2 Vision Autonomy** — ask me which (or keep both = 6).

For each: thumbnail, title, 1–2 sentence description (what + key result), one sentence of personal insight where natural ("what was hard / what I learned"), links (Code · Paper · Demo · Details).

### 4.5 Other projects (compact list, one line each, no cards)
- Tea leaf disease classification (CNNs vs ViT)
- EloQ: multimodal public-speaking assistant (Meta Aria Gen 2)
- NFC attendance logger (STM32, custom PCB)
- Capacitive torque sensor
- Analog wall-following robot

Format: `**Title** — one-line description. [Code]`

### 4.6 Experience
- [ ] Plain entries: role, organisation, dates, 1–2 bullets each. No cards.
- [ ] Research assistant and internship dates overlap (Jan–Apr 2026 vs Dec 2025–Jun 2026). Add "(part-time)" to whichever applies — ask me.

### 4.7 Education
- [ ] B.Sc.: one line + "GPA 3.89/4.0 · Dean's List all six semesters" + expected graduation date (ask me the exact month).
- [ ] School: collapse to one line: "G.C.E. A/L: 3 A's, Island Rank 75 (top 0.2%), District Rank 1". Remove O/L, the 2008–2022 range and "Relevant coursework: Combined Mathematics, Physics and Chemistry".
- [ ] B.Sc. coursework line: keep it short (CV, ML, Pattern Recognition, Autonomous Systems).

### 4.8 Awards & activities (trim)
- [ ] **Keep:** Dean's List (all six semesters); Mahapola Scholarship; Dialog Merit Scholarship; Finalist, Sri Lankan IoT Challenge 2026; Finalist, SLRC 2024; ICE 2026 bootcamp (with Prof. Suranga Nanayakkara, NUS).
- [ ] **Remove:** Best Student of the Year 2013–2021; Senior Vice Head Prefect; Data Storm 7.0 (no result); IntelliHack 5.0 (unless I give a placing).
- [ ] **Leadership:** keep one line for AUSDAV Treasurer (community education work); drop the Electronic Club membership line or merge it.
- [ ] **Certifications:** keep at most 3 (e.g. Machine Learning Specialization, VLM Bootcamp, Agentic AI) plus the "All Coursera certificates" link, or move them all to the CV and remove the section.

### 4.9 Skills
- [ ] One compact block, plain text:
  - **ML/CV:** PyTorch, JAX, TensorFlow, OpenCV, Ultralytics YOLO, Hugging Face
  - **Robotics/Sim:** ROS 2, Gazebo, Cosys-AirSim
  - **Languages:** Python, C++, MATLAB
  - **Hardware:** Altium, KiCad, embedded C
- [ ] Remove: Bitbucket, Kaggle, Colab, Multisim, LTspice, SolidWorks, Streamlit (they don't add signal), and "YOLOv8"/"ViTs/CNNs" (models, not skills).

### 4.10 News (new)
Example entries — **ask me for the real ones** before publishing:
- `Nov 2026` — Applied to Summer@EPFL 2027.
- `2026` — MissionBench released on arXiv.
- `2026` — Started final-year project AutoLayout.

---

## 5. Ask me before doing these

1. **MissionBench authorship:** am I a listed co-author on the arXiv paper? If yes → create a Publications section with the full citation (authors, title, venue/arXiv, year, links) and bold my name. If no → keep it as a project with my contribution stated.
2. **Company name:** the site says TeaAI; my CV says Pekoe Pvt Ltd. Which is correct (or is it a rebrand)? Make the site and the CV PDF consistent.
3. **Project 5:** PCB defect detection, ROS 2 Vision Autonomy, or both?
4. **Part-time:** which role was part-time (RA or internship)?
5. **Expected graduation month** and the News items.
6. **Google Scholar** profile link, if I have one.

---

## 6. Work order (small commits)

1. Create a branch `simplify`. Take before-screenshots (desktop + mobile, light + dark).
2. Section 5 questions → wait for my answers.
3. Visual cleanup (Section 3.1–3.2): remove tape, shadows, section numbers, photo tilt. Commit.
4. Page order + nav (Section 4.1). Commit.
5. Hero and research interests (4.2–4.3). Commit.
6. Projects: selected list + compact layout + chip cleanup (3.3, 4.4–4.5). Commit.
7. Experience, education, awards, skills (4.6–4.9). Commit.
8. News + Publications (4.10, Section 5 answers). Commit.
9. QA (Section 7), after-screenshots, then I review and merge.

---

## 7. Quality checks before merging

- [ ] Whole page scroll length roughly **halved** compared to before.
- [ ] Every number on the page is a real, defined result; no decorative metrics.
- [ ] Every link works (code, demo, arXiv, CV PDF, certificates). No broken images.
- [ ] Light and dark mode both readable; contrast passes (WCAG AA).
- [ ] Mobile: no horizontal scrolling; thumbnails stack cleanly.
- [ ] Images compressed (WebP), lazy-loaded below the fold; page loads fast on mobile data.
- [ ] Meta description and Open Graph tags still correct after the bio rewrite.
- [ ] "Last updated" date updated.
- [ ] Site content matches my CV PDF (dates, titles, company name, GPA).

---

## 8. What NOT to change

- My GPA, ranks, dates and results — don't round or rephrase numbers.
- Working links and the existing domain/URL.
- The light/dark toggle.
- My first-person voice: edit for clarity, but don't make it sound like marketing copy.
