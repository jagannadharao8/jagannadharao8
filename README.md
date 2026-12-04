<p align="center">
  <img src="assets/recruiter-banner.svg" alt="Jalla Jagannadharao — Applied AI, Machine Learning and Python; open to opportunities" width="960">
</p>

<h1 align="center">Hi, I'm Jalla Jagannadharao</h1>
<p align="center"><strong>AI/ML Engineer (early career) · Python Developer · M.Tech AI & ML student</strong></p>
<p align="center">Visakhapatnam, India · Open to full-time roles and paid internships · Willing to relocate</p>

<p align="center">
  <a href="https://jagannadharao8.github.io"><strong>🌐 Portfolio</strong></a> &nbsp;·&nbsp;
  <a href="https://jagannadharao8.github.io/resume.pdf"><strong>📄 Résumé</strong></a> &nbsp;·&nbsp;
  <a href="https://linkedin.com/in/jallajagannadharao"><strong>LinkedIn</strong></a> &nbsp;·&nbsp;
  <a href="mailto:jallajagannadharao@gmail.com"><strong>✉️ Email me</strong></a>
</p>

---

<p align="center">
  <a href="#featured-engineering-projects">Projects</a> · <a href="#technical-toolkit">Skills</a> · <a href="#education">Education</a> · <a href="#lets-connect">Contact</a>
</p>

### What I build

I turn machine-learning and generative-AI concepts into Python applications with practical interfaces, reproducible evaluation and clear limitations. My interests include retrieval-augmented generation (RAG), model integration, explainable AI and backend engineering.

**Recruiters:** Start with the projects below. Each links to the source, setup instructions and evidence rather than just screenshots.

## Featured engineering projects

<p align="center">
<a href="https://github.com/jagannadharao8/ai-research-agent"><img src="assets/project-research.svg" width="48%" alt="AI Research Assistant — explore source"></a>
<a href="https://github.com/jagannadharao8/Fake-news-detection-using-GENAI-ML-DL-XAI"><img src="assets/project-evidence.svg" width="48%" alt="Misinformation Evidence Assistant — explore source"></a>
<a href="https://github.com/jagannadharao8/Employee-Salary-Prediction"><img src="assets/project-income.svg" width="48%" alt="Income Classification Explorer — explore source"></a>
<a href="https://jagannadharao8.github.io"><img src="assets/project-portfolio.svg" width="48%" alt="Developer Portfolio — visit website"></a>
</p>

### Recruiter quick guide

| If you're hiring for... | Start here |
| --- | --- |
| Generative AI / RAG | [AI Research Assistant](#01--ai-research-assistant) |
| Python / backend engineering | [Misinformation Evidence Assistant](#02--misinformation-evidence-assistant) |
| Machine learning / data science | [Income Classification Explorer](#03--income-classification-explorer) |
| General technical screening | [Résumé](https://jagannadharao8.github.io/resume.pdf) · [Portfolio](https://jagannadharao8.github.io) |


### 01 · [AI Research Assistant](https://github.com/jagannadharao8/ai-research-agent)
**Generative AI · RAG · Python · Streamlit**

Document-based Q&A and web-assisted research with source retrieval, citation review and downloadable reports.

- Implemented PDF/DOCX extraction, TF-IDF retrieval and optional FAISS semantic retrieval.
- Built session-private caching and Markdown, Word and PDF exports.
- Recorded 26 Python/UI tests and a separate real-provider routing-and-answer check.

[Explore source and setup](https://github.com/jagannadharao8/ai-research-agent#readme) · [Hosted demo](https://jagannadharao-ai-research-agent.streamlit.app) · [Provider test evidence](https://github.com/jagannadharao8/ai-research-agent/actions/runs/40712070700)

<details><summary><b>See engineering workflow</b></summary>

Document or query → extraction / routing → retrieval → answer generation → citation review → report export.

The project documents retrieval limitations and provider configuration. Citation review is not proof of factual truth.
</details>

### 02 · [Misinformation Evidence Assistant](https://github.com/jagannadharao8/Fake-news-detection-using-GENAI-ML-DL-XAI)
**FastAPI · NLP · GenAI · Explainable AI**

An evidence-oriented prototype integrating text classification, retrieved evidence and cloud vision models.

- Designed a shared decision policy for the API and evidence card, including an explicit Uncertain outcome.
- Added provider validation, bounded retries and safe abstention for unavailable vision services.
- Recorded 27 offline policy/API/configuration/SDK tests and live text/image checks in November 2026.

[Explore source](https://github.com/jagannadharao8/Fake-news-detection-using-GENAI-ML-DL-XAI#readme) · [Open demo](https://jagannadharao8-fake-news-detection.hf.space/) · [Vision verification](docs/vision-restoration-2026-11-23.md)

<details><summary><b>See engineering workflow</b></summary>

Input validation → text/model analysis → evidence retrieval → decision policy → verdict and explanation.

This is an educational decision-support prototype; it does not establish factual truth or image authenticity.
</details>

### 03 · [Income Classification Explorer](https://github.com/jagannadharao8/Employee-Salary-Prediction)
**scikit-learn · XGBoost · SHAP · Model evaluation**

A reproducible classification pipeline for historical UCI Adult census income categories.

| Held-out ROC-AUC | Held-out accuracy | Test records |
| :---: | :---: | :---: |
| **0.9207** | **85.29%** | **9,758** |

- Compared Logistic Regression and XGBoost using training-only cross-validation.
- Preserved the fitted model, evaluation artifacts and dataset provenance.
- Added model explanations and a Streamlit exploration interface.

[Explore source](https://github.com/jagannadharao8/Employee-Salary-Prediction#readme) · [Evaluation record](https://github.com/jagannadharao8/Employee-Salary-Prediction/blob/main/docs/evaluation-2026-10-28.json) · [Dataset attribution](https://github.com/jagannadharao8/Employee-Salary-Prediction/blob/main/DATASET_ATTRIBUTION.md)

<details><summary><b>See engineering workflow</b></summary>

Data preparation → stratified split → training-only cross-validation → model selection → held-out evaluation → SHAP explanations.

Metrics apply to the documented historical census split, not real-world hiring or individual salary predictions.
</details>

### 04 · [Developer Portfolio](https://jagannadharao8.github.io)
Responsive portfolio and downloadable résumé featuring project evidence and technical experience.

[Visit portfolio](https://jagannadharao8.github.io) · [Source code](https://github.com/jagannadharao8/jagannadharao8.github.io)

---

## Technical toolkit

| Area | Technologies |
| --- | --- |
| Programming | Python · SQL · C |
| Machine learning | scikit-learn · XGBoost · TensorFlow · Pandas · NumPy |
| Generative AI | RAG · FAISS · sentence embeddings · model API integration |
| Applications | FastAPI · Streamlit |
| Engineering | Git · GitHub Actions · Docker · regression testing |

## Engineering approach

- **Evaluate:** hold out test data and document reproducible model results.
- **Build:** connect models to practical Python interfaces and APIs.
- **Test:** add regression tests for failure paths, input validation and provider boundaries.
- **Communicate:** make limitations explicit and link directly to implementation evidence.

## Education

- **M.Tech — Artificial Intelligence & Machine Learning**, currently pursuing.
- **B.Tech — CSE (AI & ML)**, Raghu Engineering College, 2023–2026 · CGPA **8.6**.
- **Diploma — Mechanical Engineering**, Sanketika Polytechnic College, 2020–2023 · CGPA **8.5**.

<details><summary><b>Internships and training</b></summary>

- AI/ML virtual programme — Edunet Foundation, AICTE / IBM SkillsBuild, June–July 2025.
- Machine Learning Internship — Talent Lad, February–May 2025.
- AI/ML virtual programme — EduSkills, April–June 2024.

Training-provider credentials do not imply employment at sponsoring companies.
</details>

<details><summary><b>Technical verification and audit history</b></summary>

- [Vision restoration — 23 November 2026](docs/vision-restoration-2026-11-23.md)
- [Dataset and integration follow-up — 23 November 2026](docs/verification-2026-11-23.md)
- [Full project audit — 28 October 2026](docs/verification-2026-10-28.md)

These are dated checks, not a guarantee of current hosted-service availability.
</details>

## Let's connect

I'm interested in **AI/ML Engineer, Generative AI Engineer, Python Developer and junior backend roles**. I welcome remote and on-site opportunities across India.

[Email me](mailto:jallajagannadharao@gmail.com) · [LinkedIn](https://linkedin.com/in/jallajagannadharao) · [Download résumé](https://jagannadharao8.github.io/resume.pdf)
