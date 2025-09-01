# Data-Sharing-Advisor
Data Share Advisor is a GPT-powered assistant that helps organizations, researchers, and data intermediaries assess and document data-sharing scenarios. It can be accessed through https://chatgpt.com/g/g-683d9e425d8c81918e0d9b41a844b7a5-data-share-advisor

---

## Overview
Data sharing is a **socio-technical challenge**:
We described data sharing by the following Video: https://www.youtube.com/watch?v=tO4dikeJwDk  
- **Providers** want to protect their assets.  
- **Consumers** want to maximize value.  
- **Trustees** mediate between the two.  

**Data Share Advisor** supports these interactions by structuring them around:  
- Empirically validated taxonomies  
- Iterative dialogue workflows  

---

## Key Capabilities
### Data Provider Support
- Dataset characterization  
- Protection needs analysis (privacy, competitive risk, structural exposure)  

### Data Consumer Support
- Use case profiling  
- Dimensions: **Data Product**, **Value Creation**, **Exchange**  

### Matching Process
- Traffic-light style classifications (**Green / Yellow / Red**)  
- Transparent rationale for alignment & risks  

### Trustee Facilitation
- Structured negotiation workflows  
- Based on **Boundary Object Theory** (AMCIS 2025)  

---

## Research Foundations
-  M. Werling, K. Stuber, D. Petrik, J. Lachenmaier & G. Herzwurm: Enabling Inter-
		Organizational Data Sharing: Towards a Method for Assessing Data Assets. IN:
		Proceedings of the 15th International Conference, ICSOB 2024, Utrecht, The
		Netherlands, Peer-Review, Proceeding, doi:10.1007/978-3-031-85849-9_8
- Werling, Maxmilian; Stuber, Kim; Merz, Sarah; Petrik, Dimitri; and Lachenmaier, Jens F., Bridging Boundaries: A Process Model for Assessing Data Assets and Products in Broker-Based Data Sharing Environments (2025). AMCIS 2025 Proceedings.

These insights are **operationalized** into **practical workflows**, making the tool useful for both **research** and **business pilots**.

---

## How It Was Built
Unlike black-box ML systems, **Data Share Advisor** was engineered with:  

- **Custom interaction logic**  
  - Providers must supply a dataset excerpt (CSV/JSON snippet).  
  - Consumers must articulate their use case before profiling.  

- **Embedded taxonomies**  
  - Provider: **Data Asset** meta-dimension (Werling et al. 2024, 2025)  
  - Consumer: **Data Product, Value Creation, Exchange**  

- **Explainable outputs**  
  - Matching via traffic-light classification with clear justification.  
  - Structured catalog entries for refinement & negotiation.  

- **Boundary-object interaction model**  
  - Creates **shared artifacts** (profiles, classifications, catalog entries).  
  - Ensures **transparency, reproducibility, adaptability**.  

---

## Workflow
### Provider
1. Upload a dataset excerpt  
2. Receive structured characterization  
3. Get a protection-needs assessment  

### Consumer
1. Describe your role & use case  
2. Receive structured profile of your needs  

### Matching
- Alignment evaluated on **semantic & structural fit**  
- **Result:** Green / Yellow / Red + explanation  

### Trustee
- Support negotiation & documentation  
- Enable governance & compliance  

---

## Example Usage
**Provider**  
> I am a logistics company considering sharing fleet tracking data.  
> Here’s an excerpt from our dataset (CSV):  

**Consumer**  
> I am a sustainability researcher studying CO₂ reduction strategies.  
> I’d like to use mobility data to model emission impacts.  

**Result**  
- **Provider characterization:** high-frequency spatiotemporal asset  
- **Consumer profile:** academic value creation, public-good orientation  
- **Match:** Amber (potential, requires privacy/aggregation safeguards)  

---

## Applications
- **Research** → Study data sharing readiness, risks, negotiation dynamics  
- **Business** → Structure agreements, build trust, ensure compliance  
- **Policy & Governance** → Support trustees & intermediaries in fair data exchange  

---

## Limitations
- Requires **dataset excerpts** for meaningful analysis  
- Works best in **iterative dialogue**, not one-shot queries  
- Does **not** replace legal/regulatory review of agreements  

---
