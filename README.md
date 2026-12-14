# Nguyen Van Thuong (Nguyễn Văn Thương)

**Biomedical Research Scientist (Microbiology, Immunology & Vaccine Quality Control) · Pharmacist · Biomedical AI & Clinical Data Science**  
*Vietnam*

![Research Focus](https://img.shields.io/badge/Research_Focus-Biomedical_AI_%C2%B7_Immunology_%C2%B7_Clinical_ML-1F4E79?style=flat-square)
![Credentials](https://img.shields.io/badge/Credentials-Pharmacist_%C2%B7_IFBA_Certified_Biosafety_Professional-2E7D32?style=flat-square)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Nguyen_Van_Thuong-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/nguyen-van-thuong-04582360/)
[![Email](https://img.shields.io/badge/Email-thuongnguyenvn2020%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:thuongnguyenvn2020@gmail.com)

---

## Research Profile

I am a biomedical research scientist and licensed pharmacist with **19+ years of experience** in vaccine quality control, microbiology, immunology, laboratory quality assurance (**ISO 15189**, **ISO/IEC 17043**, **ISO 35001**), and biorisk management (**IFBA Professional Certification**, 2023). Since 2012, I have served as a **Training Staff Member for Biosafety & Laboratory Quality Improvement** at the **Pasteur Institute in Ho Chi Minh City (PIHCMC)**.

My current computational research bridges wet-lab, microbiological, and pharmaceutical domain rigor with reproducible machine learning—focusing on **sparse clinical time-series forecasting**, **calibrated tabular clinical prognostic modeling**, and **evidence-grounded medical retrieval-augmented generation (RAG)** with strict leakage controls, statistical validation, and transparent reporting.

---

## Featured Computational & Biomedical AI Research

> **Evidence Scope Notice:** All computational repositories below represent *in silico* / retrospective or educational research benchmarks and are **not validated clinical diagnostic or decision-support tools**.

| Repository | Research Problem & Methods | Key Verified Results | Evidence Scope & Governance |
| --- | --- | --- | --- |
| [**`aio2026-m4-nlinear-dlinear-physionet2012`**](https://github.com/AIVIETNAM-AIO-ThuongNguyen/aio2026-m4-nlinear-dlinear-physionet2012) | **Sparse ICU Clinical Time-Series Forecasting:** Investigates forecast anchoring (most recent observed measurement, Anchor B, vs. last-step Anchor A) and Huber loss for `NLinear` & `DLinear` on [PhysioNet Challenge 2012](https://physionet.org/content/challenge-2012/1.0.0/) ([doi:10.13026/C2301D](https://doi.org/10.13026/C2301D); `36h → 12h`, 37 channels, patient-level split, train-only normalization). Includes 31 reproducible notebooks, SHA-256 pre-registered hypotheses (Notebook 27), and Holm–Bonferroni multiple-testing correction (Notebook 31). | Evaluated on observed test measurements (`n = 1,585` records; `136,752` observed points; 5 seeds, normalized scale): **NLinear + Anchor B + Huber (`δ = 1`)** achieves **MSE `0.433972 ± 0.000291`**, **MAE `0.431270`** (**−25.0% MSE** and **−7.44% MAE** vs. Persistence MSE `0.578754`). DLinear + Anchor B + Huber achieves MSE `0.434091`. Confirmatory test K01 vs. K5 decay baseline: `ΔMSE = −0.042989` (95% CI `[−0.052008, −0.034116]`, **Holm-adjusted `p = 0.0012`**). Static affine branch (H2, +16 params) was not significant (`p = 0.5264` / `0.352`). | Retrospective *in silico* methodological benchmark (AIO 2026 Module 4; non-clinical; open PhysioNet data fetched at runtime). |
| [**`aio2026-hepatic-risk-prediction`**](https://github.com/AIVIETNAM-AIO-ThuongNguyen/aio2026-hepatic-risk-prediction) | **Calibrated 3-Class Cirrhosis Prognostic Modeling:** Multi-class probability estimation (`C` censored survival, `CL` censored post-transplant, `D` death; 12,000 train / 10,000 test rows) comparing XGBoost, LightGBM, CatBoost, and HistGradientBoosting with native `NaN` missing-value routing, CV-gated external cohort augmentation (original Mayo Clinic PBC trial, `n = 418`, training folds only), temperature scaling, and numerical-resolution adversarial validation (train vs. test AUC `0.9966`). | Primary submitted model (`v9_xgb_single`, Team `AIO2026-MedPharmBioNexus-ThNg`): **Out-of-Fold (OOF) multi-class log loss `0.36991`**, **Public Leaderboard `0.38195`** (generalization gap `0.01204`, narrowest across V1–V9; vs. constant class prior `0.7187` and Logistic Regression baseline `0.4460`). | Retrospective *in silico* competition study (AIO 2026 Kaggle Competition I; non-clinical; `Followup_Days` retained only for competition split parity). |
| [**`Disease-Diagnosis-RAG-System`**](https://github.com/AIVIETNAM-AIO-ThuongNguyen/Disease-Diagnosis-RAG-System) | **Evidence-Grounded Symptom Retrieval (DDXPlus):** Personal fork of collaborative team repository ([`AIVIETNAM-AIO-Lucyna/Disease-Diagnosis-RAG-System`](https://github.com/AIVIETNAM-AIO-Lucyna/Disease-Diagnosis-RAG-System), Team `Med_Pharm_Bio_Nexus`, Phase 1). Hybrid **BM25 + dense k-NN + RRF** retrieval with cross-encoder reranking (`bge-reranker-base`) over **OpenSearch** on **DDXPlus** (49 diseases, 223 evidences; Python 3.10+, `uv`; LLM generation and HTTP API remain planned). | **Individual CRediT Contributions (AI Engineer [Model] / Team Manager):** Led medical review of all **49 disease cards** and **ICD-10** normalization/audit (`scripts/build_icd10_reference.py`, `data/kb/icd10_audit.*`); built and ran the pure-Python offline evaluation harness (`EXP-01` / `EXP-02`, **`n = 132,448`**; PR #6, PR #8); served as **Report Integrator** for the modular XeLaTeX Phase 1 technical report. | Educational *in silico* retrieval benchmark (AIO 2026 Module 1; explicitly **not a clinical diagnostic tool**). |

---

## Selected Peer-Reviewed Publications

1. Manh, Dao Huy; Weiss, Lan Nguyen; **van Thuong, Nguyen**; Mizukami, Shusaku; Dumre, Shyam Prakash; Luong, Quang Chan *et al.* (2020). Kinetics of CD4+ T Helper and CD8+ Effector T Cell Responses in Acute Dengue Patients. *Front. Immunol.*, 11. DOI: [10.3389/fimmu.2020.01980](https://doi.org/10.3389/fimmu.2020.01980)
2. Diep, Tai The; Jensen, Owen; **van Thuong, Nguyen**; Nhi, Nguyen Thi Ngoc; Thu, Nguyen Ngoc Anh; Quang, Vo Ngoc *et al.* (2020). Sero-evaluation of immune responses to *Vibrio cholerae* in a postelimination setting. *Open Forum Infectious Diseases*. DOI: [10.1093/ofid/ofaa136](https://doi.org/10.1093/ofid/ofaa136)
3. Phuong, Nguyen Thi Ngoc; Manh, Dao Huy; Dumre, Shyam Prakash; Mizukami, Shusaku; Weiss, Lan Nguyen; **van Thuong, Nguyen** *et al.* (2019). Plasma cell-free DNA: a potential biomarker for early prediction of severe dengue. *Annals of Clinical Microbiology and Antimicrobials*, 18(1), p. 10. DOI: [10.1186/s12941-019-0309-x](https://doi.org/10.1186/s12941-019-0309-x)
4. Vuong, Nguyen Lam; Manh, Dao Huy; Mai, Nguyen Thi; Le Phuc, Hong; van Luong, Thuy; Quan, Vo Duy; **van Thuong, Nguyen** *et al.* (2016). Criteria of "persistent vomiting" in the WHO 2009 warning signs for dengue case classification. *Tropical Medicine and Health*, 44, p. 14. DOI: [10.1186/s41182-016-0014-9](https://doi.org/10.1186/s41182-016-0014-9)
5. Nhi, Dang My; Huy, Nguyen Tien; Ohyama, Kaname; Kimura, Daisuke; Lan, Nguyen Thi Phuong; Uchida, Leo; **van Thuong, Nguyen** *et al.* (2016). A Proteomic Approach Identifies Candidate Early Biomarkers to Predict Severe Dengue in Children. *PLoS Neglected Tropical Diseases*, 10(2), e0004435. DOI: [10.1371/journal.pntd.0004435](https://doi.org/10.1371/journal.pntd.0004435)

---

## Research Appointments & Prior Biomedical Projects

### Research Appointments & Institutional Roles
- **Member, Training Staff for Biosafety & Laboratory Quality Improvement** — Pasteur Institute in Ho Chi Minh City (PIHCMC), Vietnam *(2012 – present)*
- **Research Assistant** — Dr. Gijsbert Marnix Grotenbreg Laboratory (Microbiology and Immunology Affiliation), Yong Loo Lin School of Medicine, National University of Singapore *(December 2012 – March 2013)*
  - *Project:* Conditional ligands for class I MHC products; application to epitope discovery for Dengue and respiratory syncytial virus-specific CD8+ T-cells.
  - *Grant:* National Research Foundation Research Fellowship (`NRF2007NRF-RF001-226`).
  - *Contributions:* Synthesized CD8+ Dengue virus MHC class I tetramers for epitope screening, facilitating identification of CD8+ T-cell subpopulations derived from Dengue-infected patients in Vietnam.

### Selected Wet-Lab & Public Health Surveillance Projects (2011 – 2019)
- **Dried Blood Spots for Serosurveillance of *Vibrio cholerae* O1 in Southern Vietnam** *(2017 – 2019)* — Applied dried blood spots for serosurveillance of *Vibrio cholerae* O1.
- **Immune Predictors for Severe Dengue Virus Infection** *(2011 – 2015)* — Investigated T-cell immune marker predictors for early stages of severe Dengue infection.
- **Surveillance of Gram-negative Bacteria Carrying the *bla*NDM-1 Gene** *(2011 – 2012)* — Conducted surveillance of Gram-negative bacteria harboring the *bla*NDM-1 antimicrobial resistance gene.

---

## Education & Professional Certifications

- **M.Sc. in Data Science** *(Program)* — Liverpool John Moores University
- **Executive Post Graduate Programme in Data Science** — IIIT Bangalore & upGrad
- **AI Vietnam All-in-One Research & Engineering Program (AIO 2026)** — AI Vietnam
- **Pharmacist (Major: Pharmacy)** *(2018)* — Ho Chi Minh City Medicine and Pharmacy University
- **B.S. in Biosciences (Major: Biochemistry & Microbiology)** *(2003)* — University of Science Ho Chi Minh City
- **IFBA Professional Certification** *(2023)* — International Federation of Biosafety Associations

---

## Technical & Scientific Competencies

| Biomedical & Laboratory Quality Systems | Data Science, Machine Learning & Research Engineering |
| --- | --- |
| Microbiology, Immunology & Vaccine Development / Quality Control | Python, PyTorch, NumPy, SciPy, MySQL, Tableau, Advanced Excel |
| Laboratory Quality Assurance: **ISO 15189**, **ISO/IEC 17043**, **ISO 35001** | Tabular & Clinical ML: XGBoost, LightGBM, CatBoost, HistGradientBoosting, probability calibration (temperature scaling), adversarial validation |
| Biorisk Management & Biosafety Training (IFBA Certified; PIHCMC) | Sparse Clinical Time-Series & Statistical Rigor: `NLinear`, `DLinear`, Huber loss, SHA-256 pre-registration, Holm–Bonferroni correction |
| Clinical Terminology Review (ICD-10 normalization & audit), Scientific & Technical Writing | Evidence-Grounded RAG & Reproducible Tooling: OpenSearch (BM25 + dense k-NN + RRF), `bge-reranker-base`, `uv`, `pytest`, modular XeLaTeX |

---

<sub>*Profile note: Currently operating under the `AIVIETNAM-AIO-ThuongNguyen` handle during the AI Vietnam All-in-One (AIO 2026) research program.*</sub>
