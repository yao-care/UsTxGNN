---
layout: default
title: Melphalan
parent: Model Prediction Only (L5)
nav_order: 896
evidence_level: L5
indication_count: 6
last_modified_at: 2026-12-08
monitor_inn: "MELPHALAN"
predicted_indications: ["female breast carcinoma", "rectum mucinous adenocarcinoma", "colon mucinous adenocarcinoma", "gallbladder mucinous adenocarcinoma", "cervical mucinous adenocarcinoma", "endometrial mucinous adenocarcinoma"]
description: "Melphalan: predicted new indication Female breast carcinoma (evidence level L5). In the US: 24 FDA applications (14 active)"
---

# Melphalan
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **6** 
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

## Melphalan: Female breast carcinoma
{: .text-alpha }

## One-Sentence Summary

Melphalan is an alkylating chemotherapy agent, originally used for ovarian cancer.
with **7 clinical trials** (4 of them completed Phase 1/2 or Phase 2 studies that include melphalan or a melphalan-containing regimen) and **1 publication** currently supporting this direction. The literature support is very thin.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Female breast carcinoma |
| TxGNN Prediction Score | 0.9967 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 14 of 24) |
| Number of FDA Applications | 24 (active: 14) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for melphalan: "Melphalan is an alkylating agent of the bischloroethylamine type. As a result, its cytotoxicity appears to be related to the extent of its interstrand cross-linking with DNA, probably by binding at the N 7 position of guanine." ([DailyMed: Evomela (melphalan) prescribing information, Acrotech Biopharma Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=69f55869-dc11-408e-8fc7-47634269a52c), label version 2026-09-15; accessed 2026-11-19.) Based on known pharmacology, melphalan is a bifunctional alkylating agent that cross-links DNA and so kills rapidly dividing cells. Its efficacy in ovarian cancer has been established, and mechanistically it may be applicable to gonadal germ cell tumors.

Germ cell tumors are generally highly sensitive to DNA-damaging chemotherapy. This is the rationale for high-dose regimens that include melphalan, followed by autologous stem cell rescue, in relapsed or poor-prognosis disease. This overlap likely explains the high prediction score.

The evidence has important limits. In the supporting trials, melphalan is almost always one part of a multi-drug high-dose regimen, so its individual contribution cannot be separated out. The one Phase 2 study that directly targets germ cell tumors (NCT00936936) was a single-arm study of 64 patients, and the data compiled for this report do not include its efficacy results.

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT00936936](https://clinicaltrials.gov/study/NCT00936936) | Phase 2 | Completed | 64 | Two cycles of high-dose chemotherapy (first cycle: gemcitabine, docetaxel, melphalan, carboplatin; second cycle: ifosfamide, carboplatin, etoposide) in poor-prognosis relapsed germ cell tumors. Safety also assessed. |
| [NCT00003425](https://clinicaltrials.gov/study/NCT00003425) | Phase 1/2 | Completed | 25 | Escalating-dose melphalan with autologous stem cell support and amifostine cytoprotection in cancer patients. Germ cell tumors are among the eligible tumors. |
| [NCT00060255](https://clinicaltrials.gov/study/NCT00060255) | Phase 2 | Completed | 451 | Eight high-dose chemotherapy regimens, with or without radiation, plus autologous transplant in hematologic malignancies and selected solid tumors. The germ cell subset is likely small. |
| [NCT00638898](https://clinicaltrials.gov/study/NCT00638898) | Phase 1 | Completed | 25 | Pilot of busulfan, melphalan and topotecan followed by autologous stem cell transplant in advanced and recurrent tumors. |
| [NCT00536601](https://clinicaltrials.gov/study/NCT00536601) | N/A | Completed | 174 | Different high-dose chemotherapy regimens, with or without total-body irradiation, before autologous transplant in hematologic cancers and solid tumors. Low specificity for germ cell tumors. |
| [NCT00002750](https://clinicaltrials.gov/study/NCT00002750) | Phase 1 | Completed | 6 | Intrathecal melphalan in recurrent neoplastic meningitis. Different route and setting, so only indirectly relevant. |
| [NCT00003926](https://clinicaltrials.gov/study/NCT00003926) | Phase 1 | Terminated | 13 | Amifostine as a chemoprotectant with autologous transplant in pediatric solid and brain tumors. Focus is supportive care, not melphalan efficacy. |

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [14151951](https://pubmed.ncbi.nlm.nih.gov/14151951/) | 1964 | Preclinical/Other | Acta - Unio Internationalis Contra Cancrum | Early report on the influence of hormonal and alkylating drugs on pituitary follicle-stimulating function. No abstract is available, and it does not provide clinical efficacy evidence for germ cell tumors. |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA090270 | MELPHALAN HYDROCHLORIDE | MYLAN INSTITUTIONAL | Injectable; injection | Valid |
| ANDA090303 | MELPHALAN HYDROCHLORIDE | HIKMA | Injectable; injection | Valid |
| ANDA201379 | MELPHALAN HYDROCHLORIDE | SAGENT PHARMS INC | Injectable; injection | Valid |
| ANDA203393 | MELPHALAN HYDROCHLORIDE | FRESENIUS KABI USA | Injectable; injection | Discontinued in Drugs@FDA |
| ANDA203655 | MELPHALAN HYDROCHLORIDE | DR REDDYS | Injectable; injection | Valid |

Showing 5 of 24 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Conventional cytotoxic (alkylating agent, nitrogen mustard class) |
| Emetogenicity Classification | Please refer to the package insert warnings and precautions |
| Handling Protection | Must follow cytotoxic drug handling regulations |

## Safety Considerations

- **Disease-level cautions (from the knowledge graph, not label text)**: Melphalan is linked to hematologic conditions (thrombocytopenia, anemia, leukopenia, neutropenia, agranulocytosis, hemolytic anemia, and congenital neutropenia syndromes). It is also linked to kidney disease, interstitial lung disease, pulmonary fibrosis, drug-induced liver injury and vasculitis. These links should be confirmed against the official label.
- **Drug Interactions**: 100 interactions were recorded. Moderate-level interactions include amphotericin B and its lipid, cholesteryl sulfate and liposomal formulations. Minor-level interactions include cimetidine, levofloxacin, zinc sulfate and zinc gluconate. Several others are of unknown severity (for example, PPIs, famotidine, metformin, prednisone, simvastatin and vancomycin).

Official package insert warnings and contraindications were not available, so please refer to the package insert for complete safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
Melphalan has plausible biology in chemosensitive germ cell tumors, and a completed Phase 2 trial exists in relapsed germ cell tumors. However, melphalan is only one component of a combination regimen, the supporting literature is minimal, and efficacy results are not in the compiled data. The label safety data are missing. A hold fits until these gaps are closed.

<!-- review:begin us-lic-20261106-melphalan-1 -->

> **Review correction (2026-11-06)**: Originally stated: "Both US NDAs are cancelled, and the label safety data are missing." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-melphalan-1 -->

**To proceed, the following is needed:**
- Efficacy and safety results from NCT00936936, with the specific contribution of melphalan assessed
- Detailed mechanism of action data (MOA) and the FDA package insert warnings and contraindications
- Clarification of the current US regulatory and supply status
- A focused literature review of high-dose melphalan regimens in germ cell tumors
- A safety monitoring plan for myelosuppression, and for renal and pulmonary risk

<!-- review:begin us-lic-20261106-melphalan-2 -->

> **Review correction (2026-11-06)**: Originally stated: "Clarification of the current US regulatory and supply status, since both NDAs are cancelled" Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-melphalan-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "Both US NDAs are cancelled, and t" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-06 | Removed: "since both NDAs are cancelled" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Evomela (melphalan) prescribing information, Acrotech Biopharma Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=69f55869-dc11-408e-8fc7-47634269a52c) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

