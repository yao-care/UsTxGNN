---
layout: default
title: Topotecan
parent: Model Prediction Only (L5)
nav_order: 1243
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-24
description: "Topotecan: predicted new indication Female breast carcinoma (evidence level L5). Approved use: Ovarian cancer (including ovarian germ cell tumours…"
monitor_inn: "TOPOTECAN"
predicted_indications: ["female breast carcinoma", "adult germ cell tumor"]
---

# Topotecan
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **2** 
{: .fs-6 .fw-300 }

---

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

<div id="pharmacist" markdown="1">

## Pharmacist Assessment Report

</div>

## Topotecan: From Ovarian Cancer to Female Breast Carcinoma
{: .text-alpha }

## One-Sentence Summary

Topotecan is a topoisomerase I inhibitor chemotherapy, originally used for ovarian cancer and related ovarian tumours.
The TxGNN model predicts it may be effective for **Female Breast Carcinoma**,
with **3 clinical trials** (all early-phase or combination studies) and **20 publications** currently linked to this direction. Most of this evidence is indirect, so the prediction is best treated as a research question.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Ovarian cancer (including ovarian germ cell tumours, yolk sac tumour and related subtypes) |
| Predicted New Indication | Female breast carcinoma |
| TxGNN Prediction Score | 0.9992 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 11 of 18) |
| Number of FDA Applications | 18 (active: 11) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for topotecan: "Topoisomerase I relieves torsional strain in DNA by inducing reversible single-strand breaks. Topotecan binds to the topoisomerase I-DNA complex and prevents re-ligation of these single-strand breaks. The cytotoxicity of topotecan is thought to be due to double-strand DNA damage produced during DNA synthesis, when replication enzymes interact with the ternary complex formed by topotecan, topoisomerase I, and DNA." ([DailyMed: Hycamtin (topotecan) prescribing information, Sandoz Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b23b46f5-c276-47f5-8bbd-940680b3f579), label version 2023-09-18; accessed 2026-11-19.) Based on the known drug class, topotecan inhibits topoisomerase I, causing DNA damage and replication-dependent cell death in rapidly dividing tumour cells. Its efficacy in ovarian cancer is established, and mechanistically it may be applicable to breast cancer.

Two lines of evidence support the link:
- A 2023 preclinical study (PMID 37987734) suggests that topoisomerase 1 inhibition causes aberrant R-loop accumulation and synthetic lethality in MYC-driven cancer. This may be relevant to MYC-high breast cancer subtypes such as triple-negative disease.
- Topotecan is a substrate of the BCRP/ABCG2 efflux transporter, which is expressed in breast cancer cells and may drive resistance. Several of the publications listed below address this.

This rationale rests on the class mechanism and preclinical data, not on direct clinical proof in breast cancer.

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT00006032](https://clinicaltrials.gov/study/NCT00006032) | Phase 2 | Terminated | Not reported | Intensive-dose topotecan, ifosfamide/mesna and etoposide (TIME) followed by autologous stem cell rescue in metastatic breast cancer. Topotecan's individual contribution cannot be isolated. |
| [NCT02419495](https://clinicaltrials.gov/study/NCT02419495) | Phase 1 | Terminated | 221 | Selinexor combined with several standard chemotherapies (topotecan among them) in advanced malignancies. Combination safety data only; no topotecan-specific breast cancer efficacy signal. |
| [NCT06840886](https://clinicaltrials.gov/study/NCT06840886) | Phase 1 | Recruiting | 426 | First-in-human dose escalation and expansion study of PHST001 in advanced solid tumours. Link to topotecan is indirect and no results are available. |

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [9413954](https://pubmed.ncbi.nlm.nih.gov/9413954/) | 1997 | Phase 2 | Br J Cancer | Continuous infusional topotecan in advanced breast cancer and NSCLC showed no evidence of increased efficacy |
| [11455218](https://pubmed.ncbi.nlm.nih.gov/11455218/) | 2001 | Pilot study | Onkologie | Topotecan as primary chemotherapy for breast cancer brain metastases |
| [9425961](https://pubmed.ncbi.nlm.nih.gov/9425961/) | 1997 | Review | Semin Oncol | Potential role of topotecan in advanced breast cancer |
| [37987734](https://pubmed.ncbi.nlm.nih.gov/37987734/) | 2023 | Preclinical | Cancer Res | Topoisomerase 1 inhibition promotes R-loop accumulation and synthetic lethality in MYC-driven breast cancer models |
| [10472342](https://pubmed.ncbi.nlm.nih.gov/10472342/) | 1999 | Preclinical | Anticancer Res | Xenograft comparison; irinotecan and doxorubicin regressed breast lines, and topotecan was also tested |
| [10930538](https://pubmed.ncbi.nlm.nih.gov/10930538/) | 2000 | Preclinical | Biochem Pharmacol | BCRP expression in topotecan-resistant MCF7 breast carcinoma cells |
| [15836850](https://pubmed.ncbi.nlm.nih.gov/15836850/) | 2005 | Preclinical | J Surg Res | Effect of quercetin on topotecan cytotoxicity in MCF-7 and MDA-MB-231 cells |
| [25236865](https://pubmed.ncbi.nlm.nih.gov/25236865/) | 2015 | Review | AAPS J | BCRP/ABCG2 drug transport; topotecan is a substrate |
| [21514634](https://pubmed.ncbi.nlm.nih.gov/21514634/) | 2011 | Phase 2 | Gynecol Oncol | Lapatinib plus topotecan in platinum-resistant ovarian cancer, testing BCRP efflux blockade (indirect) |
| [39013199](https://pubmed.ncbi.nlm.nih.gov/39013199/) | 2024 | Expert consensus | Rev Colomb Obstet Ginecol | Management of advanced epithelial ovarian cancer (indirect) |

## US Market Information

The approved indication text is not available in the data compiled for this report.

<!-- review:begin us-lic-20261105-topotecan-1 -->

> **Review correction (2026-11-05)**: Originally stated: "All 7 US authorizations are currently valid. The approved indication text is not available in the data compiled for this report." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-05). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261105-topotecan-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA090620 | TOPOTECAN HYDROCHLORIDE | ACTAVIS TOTOWA | Injectable; injection | Valid |
| ANDA091089 | TOPOTECAN HYDROCHLORIDE | FRESENIUS KABI USA | Injectable; injection | Valid |
| ANDA091199 | TOPOTECAN HYDROCHLORIDE | TEYRO LABS | Injectable; injection | Valid |
| ANDA091284 | TOPOTECAN HYDROCHLORIDE | SAGENT PHARMS | Injectable; injection | Valid |
| ANDA201191 | TOPOTECAN HYDROCHLORIDE | DR REDDYS LABS LTD | Injectable; injection | Valid |

Showing 5 of 18 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Conventional cytotoxic (topoisomerase I inhibitor, camptothecin derivative) |
| Myelosuppression Risk | High (myelosuppression is the main dose-limiting toxicity; the knowledge graph lists neutropenia, thrombocytopenia, anaemia and agranulocytosis as contraindication-related conditions) |
| Emetogenicity Classification | Please refer to the package insert warnings and precautions |
| Monitoring Items | CBC with differential, liver and renal function; monitor for diarrhoea and respiratory symptoms |
| Handling Protection | Must follow cytotoxic drug handling regulations |

## Safety Considerations

- **Contraindication-related conditions (from the drug-disease knowledge graph, not label text)**: thrombocytopenia, neutropenia, agranulocytosis, anaemia (including macrocytic anaemia), interstitial lung disease, pulmonary fibrosis (including post-inflammatory), diarrhoeal disease, and impaired renal function.
- **Drug Interactions**: 100 interactions were identified. Major-level interactions include:
  - Deferiprone
  - Samarium (153Sm) lexidronam

  Moderate-level interactions include:
  - Eliglustat
  - Rolapitant
  - Iobenguane (I-131)
  - Palifermin
  - Strontium chloride Sr-89
  - Ibritumomab tiuxetan

  Several are agents that also suppress bone marrow, so additive myelosuppression is a concern. Other listed interactions are minor or of unknown severity (for example levofloxacin, caffeine, ondansetron and proton pump inhibitors).

Please refer to the package insert for full warnings and precautions, as label text was not available in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The TxGNN score is very high (0.9992), but the supporting clinical data are weak: the only breast cancer trials are terminated, early-phase or combination studies, and the one relevant phase 2 publication found no evidence of increased efficacy. Evidence is mainly preclinical, review and indirect. With label safety data missing, the prediction is best treated as a research question.

<!-- review:begin us-lic-20261106-topotecan-2 -->

> **Review correction (2026-12-01)**: Originally stated: "With the drug marketed in the US (7 of 7 licenses valid) but label safety data missing, the prediction is best treated as a research question." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-topotecan-2 -->

**To proceed, the following is needed:**
- Dedicated, topotecan-specific clinical data in breast cancer, with attention to MYC-high and triple-negative subtypes
- Detailed mechanism of action data to strengthen the mechanistic link
- Full package insert warnings and contraindications
- Clarification of current US regulatory status
- Safety monitoring plan for myelosuppression, pulmonary toxicity and diarrhoea in breast cancer populations

**Other predictions:** The next-ranked prediction, adult germ cell tumor (score 0.9957, evidence level L2), is clinically closer to topotecan's existing ovarian germ cell indication, but its trial and literature evidence mostly concerns neuroblastoma, glioma and retinoblastoma.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-05 | Removed: "All 7 US authorizations are currently valid" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "(7 of 7 licenses valid)" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Hycamtin (topotecan) prescribing information, Sandoz Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b23b46f5-c276-47f5-8bbd-940680b3f579) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

