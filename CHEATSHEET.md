# IAPP AIGP — Governance & Regulatory Cheatsheet

Quick reference for the **EU AI Act**, **NIST AI RMF**, **ISO/IEC 42001**, and operational AI governance controls tested on the **AIGP** exam.

## 1. EU AI Act Risk Tiers

| Tier | Examples | Key Obligations | Max Administrative Fine |
| :--- | :--- | :--- | :--- |
| **Unacceptable (Prohibited)** | Social scoring by public authorities, subliminal manipulation causing harm, untargeted facial scraping, emotion recognition in workplace/schools (narrow medical/safety exceptions), real-time remote biometric ID in public spaces (narrow law-enforcement exceptions) | Banned outright | Up to **EUR 35M** or **7%** global annual turnover |
| **High-Risk** (Annex I safety components & Annex III use cases) | Biometrics, critical infrastructure, education admissions/scoring, hiring/HR evaluation, credit scoring, law enforcement, migration/asylum, justice | Risk management system, data governance, technical docs, logging, transparency, human oversight, accuracy/robustness/cybersecurity, QMS, conformity assessment, CE marking, EU database registration | Up to **EUR 15M** or **3%** global annual turnover |
| **Limited / Transparency Risk** | Chatbots, deepfakes, synthetic audio/video/text, emotion/biometric categorization systems | Clear disclosure to users that they interact with AI or synthetic content; machine-readable watermarking where applicable | Up to **EUR 15M** or **3%** (supplying wrong info to authorities: EUR 7.5M or 1%) |
| **GPAI (General-Purpose AI)** | Foundation models / LLMs; extra duties if **systemic risk** (`> 10^25` FLOPs training compute or designated by Commission) | Technical documentation, downstream integrator info, copyright compliance policy, training data summary; systemic-risk models add adversarial testing, incident reporting, cybersecurity | Up to **EUR 15M** or **3%** |
| **Minimal Risk** | Spam filters, video game AI, basic inventory forecasting | Voluntary codes of conduct | N/A |

## 2. NIST AI RMF vs ISO/IEC 42001 vs OECD

| Framework | Nature | Structure | Best Use |
| :--- | :--- | :--- | :--- |
| **NIST AI RMF 1.0** (+ GenAI Profile) | Voluntary US risk framework | 4 functions: **Govern, Map, Measure, Manage** | Structuring practical AI risk lifecycle and trustworthiness characteristics |
| **ISO/IEC 42001** | Certifiable international management system standard (AIMS) | PDCA management system (Clauses 4–10 + Annex A controls) | Third-party auditable AI management system integrated with ISO 27001 / ISO 27701 |
| **ISO/IEC 23894** | Guidance standard | Extends ISO 31000 to AI risk management | Detailed AI risk assessment methodology |
| **OECD AI Principles** | Intergovernmental principles (adopted globally) | Inclusive growth, human-centered values, transparency, robustness/safety, accountability | Baseline policy alignment across jurisdictions |

## 3. GDPR Intersections Tested on AIGP

- **Lawful basis (Art. 6)** & special categories (Art. 9): Scraping public web data does not automatically exempt training pipelines from GDPR legal basis requirements.
- **Automated Individual Decision-Making (Art. 22)**: Right not to be subject to solely automated decisions producing legal or similarly significant effects, unless contract, Union/Member State law, or explicit consent applies (with right to human intervention and contestation).
- **DPIA (Art. 35)**: Mandatory before high-risk processing using new technologies; pairs with EU AI Act FRIA where applicable.
- **Data minimization & retention**: Challenges with immutable weights in trained models, unlearning requests, and memorizing PII in generative outputs.

## 4. AI Security & Failure Modes

- **Data poisoning**: Corrupting training/fine-tuning data to skew behavior or plant backdoors.
- **Prompt injection (direct & indirect)**: Overriding system instructions via user input or hidden text inside retrieved documents.
- **Model inversion / membership inference**: Reconstructing training samples or determining whether an individual's record was in the training set.
- **Model extraction**: Stealing model functionality via repeated API queries.
- **Data drift vs Concept drift**:
  - *Data (covariate) drift*: Input feature distributions shift over time.
  - *Concept drift*: The underlying relationship between inputs and target outcome changes.

## 5. Operational Governance Artifacts

- **AI Registry / Inventory**: Owner, purpose, model source, data types, risk tier, deployment status.
- **Model Card / System Card**: Intended use, out-of-scope uses, benchmark performance across subgroups, known limitations.
- **Dataset Datasheet**: Provenance, collection method, consent/licensing, preprocessing, known biases.
- **Third-Party Vendor Review**: Training opt-out guarantees, sub-processors, IP indemnity, incident SLA, audit rights.

---

Practice these concepts with **[20 free AIGP questions on PassIT](https://passitstudy.com/en/demo/?cert=iapp_aigp&tab=exam#demo)**.
