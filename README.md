# DT-INFODATVO
**Konzept zur Charakterisierung und Bewertung des Schutzbedarfs von Daten und Informationen**

A research project on enabling trustworthy inter-organizational data sharing through structured characterization and protection-needs assessment of data assets.

- **Duration:** 15 October 2023 – 31 December 2025
- **Consortium:** Ferdinand-Steinbeis-Institut (FSTI) · Lehrstuhl für Wirtschaftsinformatik II, Universität Stuttgart
- **Principal Investigators:** Dr. Dimitri Petrik, Prof. Dr. Georg Herzwurm
- **Funding context:** Stärkung der Datentreuhänderschaft in Deutschland (Data Governance Act / Data Act)
- **Funded by:** German Federal Ministry of Education and Research (BMBF) via the European Union — NextGenerationEU
- **Project page:** [ferdinand-steinbeis-institut.de/case_study/infodatvo](https://ferdinand-steinbeis-institut.de/case_study/infodatvo/)

---

## Motivation

Cross-organizational data sharing is widely seen as a lever for innovation, but in practice it is hampered by uncertainty: data providers struggle to describe what they hold and how sensitive it is, data consumers cannot articulate their needs precisely, and data trustees lack methodical tools to match offer and demand. DT-INFODATVO addresses this gap by treating data sharing as a **socio-technical challenge** between:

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
| **AP1** | Identification of characteristics (literature & practice initiatives) | Oct 2023 – Mar 2024 | M1: Literature-based concept v0.1 |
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

## Publications

### Peer-reviewed international conferences

- Werling, M., Stuber, K., Petrik, D., Lachenmaier, J. F., & Herzwurm, G. (2024).
  *Enabling Inter-Organizational Data Sharing: Towards a Method for Assessing Data Assets.*
  In: Proceedings of the 15th International Conference on Software Business (**ICSOB 2024**), Utrecht, The Netherlands — Short Paper.
  DOI: [10.1007/978-3-031-85849-9_8](https://doi.org/10.1007/978-3-031-85849-9_8)

- Werling, M., Stuber, K., Merz, S., Petrik, D., & Lachenmaier, J. F. (2025).
  *Bridging Boundaries: A Process Model for Assessing Data Assets and Products in Broker-Based Data Sharing Environments.*
  In: **AMCIS 2025** Proceedings — Full Paper.
  Available at: [aisel.aisnet.org/amcis2025/data_eco/data_eco/7](https://aisel.aisnet.org/amcis2025/data_eco/data_eco/7/)

### Peer-reviewed practitioner journal

- Petrik, D., Stuber, K., Merz, S., Lachenmaier, J., & Werling, M. (2026).
  *Teilen statt zögern: Wie strukturierte Datenbewertung Unternehmen den Weg in Datenräume erleichtert.*
  In: **Wirtschaftsinformatik & Management** (Springer Fachmedien Wiesbaden).
  DOI: [10.1365/s35764-026-00589-2](https://doi.org/10.1365/s35764-026-00589-2)

### Practice-oriented outlets and transfer formats

- Article in **BI-Spektrum** (TDWI e.V.) on structured data assessment for data sharing
- Article in the **Steinbeis Transfer-Magazin** on the DT-INFODATVO concept and its practical application
- Presentation and paper at the **Pre-ICIS 2025 SIG Workshop** (Nashville, USA) introducing the Data Share Advisor
- Professional explainer film for a broader audience: [youtube.com/watch?v=tO4dikeJwDk](https://www.youtube.com/watch?v=tO4dikeJwDk)

---

## Partners and Network

- **International research partner:** VTT Technical Research Centre of Finland
- **Transfer base:** approx. 30 Micro-Testbed projects at FSTI with SMEs across multiple industries

---

## Outlook

The concept feeds directly into FSTI's ongoing data-cooperation projects and into research and teaching at the Chair of Information Systems II at the University of Stuttgart. Follow-up directions include:

- Translating the taxonomy into machine-readable formats for integration with data-space architectures such as **Gaia-X** and **IDSA**.
- Operationalizing the protection-needs method through AI-assisted decision support.
- Algorithmic implementation of the matching approach and evaluation in real data-trustee environments.
- Development of a software-based Data Sharing Advisor as a follow-up project.

---

## Limitations

- Meaningful analysis requires actual dataset excerpts or detailed use-case descriptions.
- Designed for iterative dialogue with providers, consumers, and trustees — not one-shot queries.
- Does **not** replace legal or regulatory review of data-sharing agreements.

---

## Contact

Ferdinand-Steinbeis-Institut (FSTI)
Lehrstuhl für Wirtschaftsinformatik II, Universität Stuttgart
Principal Investigators: Dr. Dimitri Petrik · Prof. Dr. Georg Herzwurm
