# DT-INFODATVO
**Konzept zur Charakterisierung und Bewertung des Schutzbedarfs von Daten und Informationen**

A research project on enabling trustworthy inter-organizational data sharing through structured characterization and protection-needs assessment of data assets.

- **Duration:** 15 October 2023 – 31 December 2025
- **Funding:** Federal Ministry of Education and Research (BMBF), grant number **16DTM238A**
- **Consortium:** Ferdinand-Steinbeis-Institut (FSTI) · Lehrstuhl für Wirtschaftsinformatik II, Universität Stuttgart

---

## Motivation

Cross-organizational data sharing is widely seen as a lever for innovation, but in practice it is hampered by uncertainty: data providers struggle to describe what they hold and how sensitive it is, data consumers cannot articulate their needs precisely, and data trustees lack methodical tools to match offer and demand. DT-INFODATVO addresses this gap by treating data sharing as a **socio-technical challenge** between three roles:

- **Providers** — who need to protect their assets
- **Consumers** — who want to maximize value from external data
- **Trustees / Data Intermediaries** — who mediate between the two

The project delivers a methodological foundation that makes the criticality, protection needs, and exchange potential of data assets explicit and assessable.

---

## Project Outcome — The Three Artifacts

The central deliverable is a **concept for the characterization and protection-needs assessment of data and information**, consisting of three building blocks:

### 1. Taxonomy for Characterizing Data and Information
A literature- and interview-validated taxonomy that differentiates between data types — **personal data**, **object-related data**, and **transaction data** — and assigns each a set of characterization criteria. Developed in AP1, empirically validated through ten guideline-based expert interviews in AP2.

### 2. Method for Deriving Protection Needs
A methodological guide that allows data providers to systematically assess the protection needs of their data offerings. It accounts for context factors (industry, sensitivity, intended use) and derives protection categories: **low / medium / high**.

### 3. Matching Approach for Offer and Demand
A methodical approach designed for data trustees to bring offers and demands together in a structured way — the foundation for matching services in broker-based data-sharing environments.

The three artifacts were evaluated with companies and data trustees in AP3 and consolidated into **Version 2.0** of the concept. Methodologically, the project follows the design-oriented Information Systems research process (Österle et al. 2010).

---

## Work Packages

| WP | Focus | Period | Milestone |
|----|-------|--------|-----------|
| **AP1** | Identification of characteristics (literature & practice) | Oct 2023 – Mar 2024 | M1: Literature-based concept v0.1 |
| **AP2** | Concept development through expert interviews | Jan 2024 – Jun 2025 | M2: Practice-oriented concept v1.0 |
| **AP3** | Evaluation & recommendations for action | May 2025 – Dec 2025 | M3: Evaluated concept v2.0 |
| **AP4** | Project management & coordination | continuous | — |

---

## Operationalization — Data Share Advisor

To make the research artifacts usable in practice, the project produced the **Data Share Advisor**, a GPT-powered assistant that operationalizes the taxonomy, the protection-needs method, and the matching approach into an interactive workflow:

**Try it:** [Data Share Advisor on ChatGPT](https://chatgpt.com/g/g-683d9e425d8c81918e0d9b41a844b7a5-data-share-advisor)
**Explainer video:** [youtube.com/watch?v=tO4dikeJwDk](https://www.youtube.com/watch?v=tO4dikeJwDk)

### How it works

- **Provider track** — upload a dataset excerpt (CSV/JSON), receive a structured characterization and a protection-needs assessment.
- **Consumer track** — describe role and use case, receive a structured profile across the dimensions *Data Product*, *Value Creation*, and *Exchange*.
- **Matching** — alignment is evaluated on semantic and structural fit and reported as a traffic-light classification (**Green / Yellow / Red**) with an explicit rationale.
- **Trustee support** — structured negotiation workflows grounded in Boundary Object Theory.

---

## Publications (APA 7th)

### Peer-reviewed international conferences

Werling, M., Stuber, K., Petrik, D., Lachenmaier, J., & Herzwurm, G. (2025). Enabling inter-organizational data sharing: Towards a method for assessing data assets. In E. Papatheocharous, S. Farshidi, S. Jansen, & S. Hyrynsalmi (Eds.), *Software business* (Lecture Notes in Business Information Processing, Vol. 539, pp. 89–96). Springer. https://doi.org/10.1007/978-3-031-85849-9_8

Werling, M., Stuber, K., Merz, S., Petrik, D., & Lachenmaier, J. F. (2025). Bridging boundaries: A process model for assessing data assets and products in broker-based data sharing environments. In *AMCIS 2025 Proceedings* (Paper 7). Association for Information Systems. https://aisel.aisnet.org/amcis2025/data_eco/data_eco/7

### Workshop contributions

Lachenmaier, J. F., Werling, M., Stuber, K., Merz, S., & Petrik, D. (2025). *Data Share Advisor: Operationalizing the assessment of data assets through an LLM-based assistant* [Workshop paper]. Pre-ICIS SIGDSA Symposium 2025, Nashville, TN, USA.

### Practice-oriented outlets

Werling, M., Stuber, K., Merz, S., Petrik, D., Lachenmaier, J. F., & Herzwurm, G. (2026). *Strukturierte Bewertung von Datenangeboten und -nachfragen für treuhänderbasiertes Data Sharing* [Practitioner article]. BI-Spektrum, TDWI Germany. (in press)

Lachenmaier, J. F., Werling, M., Stuber, K., Petrik, D., & Herzwurm, G. (2025). *Charakterisierung und Schutzbedarfsbewertung von Daten — Ein Konzept für treuhänderbasiertes Data Sharing* [Practitioner article]. Wirtschaft und Management (WuM). (in press)

Lachenmaier, J. F., Werling, M., Stuber, K., Petrik, D., & Herzwurm, G. (2025). *Datenteilen mit Vertrauen — Wie eine systematische Schutzbedarfsbewertung kooperative Datennutzung ermöglicht* [Transfer article]. Steinbeis Transfer-Magazin. (in press)

### Project film

Ferdinand-Steinbeis-Institut. (2025). *DT-INFODATVO — Konzept zur Charakterisierung und Bewertung des Schutzbedarfs von Daten und Informationen* [Explainer film]. YouTube. https://www.youtube.com/watch?v=tO4dikeJwDk

---

## Outlook

The concept feeds directly into FSTI's ongoing data-cooperation projects (Micro Testbeds) and into research and teaching at the Chair of Information Systems II at the University of Stuttgart. Follow-up directions include:

- Translating the taxonomy into machine-readable formats for integration with data-space architectures such as **Gaia-X** and **IDSA**.
- Operationalizing the protection-needs method through AI-assisted decision support.
- Algorithmic implementation of the matching approach and evaluation in real data-trustee environments.
- Development of a software-based Data Sharing Advisor as a follow-up project.

---

## Acknowledgement

The project on which this report is based was funded by the Federal Ministry of Education and Research of the Federal Republic of Germany under grant number **16DTM238A**. The responsibility for the content of this publication lies with the authors.
