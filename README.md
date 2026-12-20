# IAPP Artificial Intelligence Governance Professional (AIGP) — Study Guide

Structured exam notes, domain weights, regulatory comparison tables, and quick revision checklist for the **IAPP AIGP** certification.

> Want to test your readiness before exam day? Try **[20 free AIGP practice questions on PassIT](https://passitstudy.com/en/certifications/iapp_aigp/)** (no sign-up, instant explanations and domain score breakdown). Also available in [Spanish](https://passitstudy.com/certifications/iapp_aigp/) and [Portuguese](https://passitstudy.com/pt-br/certifications/iapp_aigp/).

## Exam Snapshot

| Field | Details |
| :--- | :--- |
| Exam | Artificial Intelligence Governance Professional (`AIGP`) |
| Questions | 100 multiple-choice (including scenario sets) |
| Time limit | 165 minutes (2h 45m) |
| Passing score | Scaled score (approx. 60%+) |
| Official certification page | [iapp.org/certify/aigp](https://iapp.org/certify/aigp) |

## Domain Weights

AIGP weights all five domains equally, so skipping operational controls or technical risk management can cost you the pass even if you know the EU AI Act well.

| Domain | Weight | Core Focus |
| :--- | :---: | :--- |
| AI Governance Foundations | 20% | AI lifecycle stages, ML/GenAI concepts, accountability roles (provider vs deployer), ethics & core principles |
| AI Governance Frameworks and Standards | 20% | NIST AI RMF, ISO/IEC 42001 (AIMS), OECD AI Principles, UNESCO, IEEE 7000 series |
| AI Risk Management | 20% | Bias/fairness, privacy/re-identification, security (poisoning, prompt injection, model extraction), impact assessments (FRIA/AIIA) |
| AI Governance Operations | 20% | AI inventory/registry, third-party vendor procurement, testing/red-teaming, human oversight, incident response, decommissioning |
| AI Governance and Compliance | 20% | EU AI Act risk tiers & obligations, GDPR intersection (Art. 22 automated decisions), US state/federal rules, global AI laws |

See [CHEATSHEET.md](./CHEATSHEET.md) for the EU AI Act risk tier matrix, NIST AI RMF vs ISO 42001 comparison, and lifecycle governance checklist.

## Key Distinctions That Show Up in Scenarios

1. **Provider vs Deployer (EU AI Act)**:
   - **Provider**: Develops an AI system (or has it developed) and places it on the market under its own name/trademark. Bears primary conformity assessment, technical documentation, and QMS duties.
   - **Deployer**: Uses an AI system under its authority in a professional activity. Bears human oversight, input data relevance, monitoring, log retention, and (for certain entities) Fundamental Rights Impact Assessment (FRIA) duties.
   - **Watch out**: A deployer becomes a **provider** if it puts its own trademark on a high-risk system, substantially modifies it, or changes its intended purpose into a high-risk use case.
2. **Governance vs Management**: Governance sets policies, risk appetite, roles, and accountability; operations/management executes testing, monitoring, procurement reviews, and incident response.
3. **Human-in-the-loop (HITL) vs Human-on-the-loop (HOTL) vs Human-over-the-loop (HOOTL)**: Know when active approval per decision is required (e.g., high-stakes legal/clinical decisions) versus supervisory monitoring with override capability.

## Quick Self-Check Questions

### 1. Deployer Becoming a Provider Under the EU AI Act
An EU retail bank buys a third-party customer-support chatbot (low risk) and substantially modifies its architecture and training data so it now automates consumer creditworthiness scoring. How does the EU AI Act classify the bank?

- A) Still a deployer with no extra conformity duties
- B) A provider of a high-risk AI system, inheriting full provider obligations
- C) Exempt because the original vendor completed a low-risk assessment
- D) Only a distributor

<details>
<summary>Show answer and explanation</summary>

**Correct answer: B — A provider of a high-risk AI system.**

Under Article 25 of the EU AI Act, any deployer or distributor that modifies the intended purpose of an AI system so that it becomes high-risk (such as creditworthiness evaluation under Annex III) assumes the full legal obligations of a provider.

</details>

### 2. NIST AI RMF Functions
During AI development, an organization tests a recruiting model across demographic subgroups to quantify disparate impact and evaluates hallucination rates before launch. Which NIST AI RMF core function does this activity primarily belong to?

- A) GOVERN
- B) MAP
- C) MEASURE
- D) MANAGE

<details>
<summary>Show answer and explanation</summary>

**Correct answer: C — MEASURE.**

In the NIST AI RMF: **GOVERN** establishes culture, policies, and accountability; **MAP** frames context and identifies risks; **MEASURE** analyzes, assesses, benchmarks, and tracks risks quantitatively and qualitatively; **MANAGE** prioritizes and responds to identified risks.

</details>

### 3. First Step in Building an AI Governance Program
A newly hired AI governance lead joins a mid-sized enterprise where engineering and marketing teams have already adopted multiple SaaS AI tools informally ("shadow AI"). What is the most practical first operational step?

- A) Immediately delete all cloud accounts used by engineering
- B) Build a centralized AI system inventory classifying use cases, vendors, data flows, and risk levels
- C) Wait until an external regulator opens an audit
- D) Rewrite every model from scratch in-house

<details>
<summary>Show answer and explanation</summary>

**Correct answer: B — Build a centralized AI system inventory.**

You cannot govern, assess risk, or ensure compliance for systems you cannot see. Discovering and cataloging existing internal and third-party AI systems (use case, owner, data sensitivity, risk tier) is the operational prerequisite for every downstream control.

</details>

## Suggested 3-Week Study Plan

- **Week 1**: AI lifecycle fundamentals, ML/GenAI failure modes, GDPR intersection (legal basis, purpose limitation, Art. 22, DPIAs), and global AI regulatory landscape.
- **Week 2**: Deep dive on EU AI Act (scope, prohibited practices, Annex III high-risk, GPAI models, penalties, timelines), NIST AI RMF, and ISO/IEC 42001.
- **Week 3**: Operational governance (AI inventory, vendor due diligence, model cards, red-teaming, drift monitoring, incident response) + full 100-question timed mocks.

## Practice More

- Explained sample questions (no sign-up): **[Read AIGP practice questions](https://passitstudy.com/en/certifications/iapp_aigp/practice/)** ([ES](https://passitstudy.com/certifications/iapp_aigp/practice/) | [PT-BR](https://passitstudy.com/pt-br/certifications/iapp_aigp/practice/))
- Free 20-question timed mock exam: **[Start free AIGP practice exam](https://passitstudy.com/en/demo/iapp_aigp/#demo)**
- Full AIGP blueprint and study pack (1,189 explained questions, flashcards, cheatsheet, and guide in EN/ES/PT, €2.99 one-time for this certification): **[PassIT AIGP page](https://passitstudy.com/en/certifications/iapp_aigp/)**

## Related Free Study Guides

[Microsoft AI-103](https://github.com/jsaproject/azure-ai-103-study-guide) · [AWS AIF-C01](https://github.com/jsaproject/aws-aif-c01-study-guide) · [AWS AIP-C01](https://github.com/jsaproject/aws-aip-c01-study-guide) · [Anthropic Claude Architect (CCAR-F)](https://github.com/jsaproject/anthropic-claude-architect-study-guide) · [Google Cloud Generative AI Leader](https://github.com/jsaproject/gcp-generative-ai-leader-study-guide) · [NVIDIA NCA-GENL](https://github.com/jsaproject/nvidia-nca-genl-study-guide) · [Zabbix 7.0 ZCP](https://github.com/jsaproject/zabbix-7-zcp-study-guide)
