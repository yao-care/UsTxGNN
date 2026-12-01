---
layout: default
title: Irinotecan
parent: Model Prediction Only (L5)
nav_order: 810
evidence_level: L5
indication_count: 1
monitor_inn: "IRINOTECAN"
predicted_indications: ["female breast carcinoma"]
last_modified_at: 2026-11-24
description: "Irinotecan: predicted new indication Female breast carcinoma (evidence level L5). In the US: 29 FDA applications (19 active)"
---

# Irinotecan
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **1** 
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

## Irinotecan: Female breast carcinoma
{: .text-alpha }

## One-Sentence Summary

Irinotecan is a topoisomerase I inhibitor chemotherapy originally used for metastatic colorectal cancer and pancreatic adenocarcinoma.
The TxGNN model predicts it may be effective for **female breast carcinoma**, but direct evidence is thin: among **9 clinical trials** listed, only **1 small Phase 1 study (n=12)** tests irinotecan directly in breast cancer. The literature is dominated by studies of SN-38-based agents such as sacituzumab govitecan.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Female breast carcinoma |
| TxGNN Prediction Score | 0.9908 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 19 of 29) |
| Number of FDA Applications | 29 (active: 19) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for irinotecan: "Irinotecan is a derivative of camptothecin. Camptothecins interact specifically with the enzyme topoisomerase I, which relieves torsional strain in DNA by inducing reversible single-strand breaks. Irinotecan and its active metabolite SN-38 bind to the topoisomerase I-DNA complex and prevent religation of these single-strand breaks." ([DailyMed: Camptosar (irinotecan hydrochloride) prescribing information, Pharmacia & Upjohn Company LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e518dfc6-7e93-4fee-a66c-51e1ab71c056), label version 2026-05-12; accessed 2026-11-19.) Based on established pharmacology, irinotecan is a prodrug converted to SN-38, a topoisomerase I inhibitor. SN-38 causes DNA single-strand breaks and replication-associated cytotoxicity.

This mechanism is not specific to one tumor type, so activity in breast carcinoma is biologically plausible. The strongest supporting evidence is indirect. Sacituzumab govitecan, an anti-Trop-2 antibody conjugated to SN-38, showed benefit in HR+/HER2- metastatic breast cancer (the TROPiCS-02 Phase III study design is among the publications retrieved). That supports the activity of the SN-38 payload in breast cancer but does not validate free irinotecan. Older reviews describe irinotecan and mitomycin as having only "marginal activity" in breast cancer as single agents, with a sequential combination proposed on preclinical synergy.

The high TxGNN score is a computational prediction and does not replace clinical evidence.

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT00083148](https://clinicaltrials.gov/study/NCT00083148) | Phase 1 | Completed | 12 | Irinotecan followed by capecitabine in advanced breast carcinoma. The only trial testing irinotecan directly in the target disease; supports safety and feasibility only |
| [NCT00031681](https://clinicaltrials.gov/study/NCT00031681) | Phase 1 | Completed | 41 | UCN-01 plus irinotecan in resistant solid tumors, with a triple-negative breast cancer part; combination safety data |
| [NCT00004095](https://clinicaltrials.gov/study/NCT00004095) | Phase 1 | Completed | 38 | Irinotecan plus gemcitabine in unresectable or metastatic solid tumors; not breast-specific |
| [NCT05453825](https://clinicaltrials.gov/study/NCT05453825) | Phase 2 | Unknown | 180 | Navicixizumab alone or with paclitaxel or irinotecan in advanced solid tumors, including a TNBC cohort |
| [NCT03678883](https://clinicaltrials.gov/study/NCT03678883) | Phase 2 | Active, not recruiting | 350 | GSK-3β inhibitor 9-ING-41 with chemotherapy, including irinotecan, in refractory cancers; focus is the investigational agent |
| [NCT02419495](https://clinicaltrials.gov/study/NCT02419495) | Phase 1 | Terminated | 221 | Selinexor with multiple standard chemotherapy regimens; irinotecan is one backbone, so the breast cancer contribution is indirect |
| [NCT06840886](https://clinicaltrials.gov/study/NCT06840886) | Phase 1 | Recruiting | 426 | First-in-human PHST001 study in advanced solid tumors; indirect link to irinotecan |
| [NCT06769425](https://clinicaltrials.gov/study/NCT06769425) | Phase 1 | Recruiting | 157 | PARP1 inhibitor HS-10502 combination in advanced solid tumors; no efficacy data |
| [NCT05238831](https://clinicaltrials.gov/study/NCT05238831) | Early Phase 1 | Withdrawn | 0 | SMMART adaptive precision-medicine pilot; no participants enrolled, so no evidence |

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [32223649](https://pubmed.ncbi.nlm.nih.gov/32223649/) | 2020 | RCT (design paper) | Future Oncology | TROPiCS-02: Phase III of sacituzumab govitecan (anti-Trop-2 antibody with SN-38, irinotecan's active metabolite) in HR+/HER2- metastatic breast cancer |
| [41371050](https://pubmed.ncbi.nlm.nih.gov/41371050/) | 2026 | Phase 2 | Eur J Cancer | PHENOMENAL: liposomal irinotecan in HER2-negative breast cancer with brain metastases |
| [40877204](https://pubmed.ncbi.nlm.nih.gov/40877204/) | 2025 | Clinical study | Cancer Reports | Etirinotecan pegol (a PEGylated irinotecan-type agent) in active brain metastases from lung or breast cancer |
| [25944802](https://pubmed.ncbi.nlm.nih.gov/25944802/) | 2015 | Phase 1 | Clin Cancer Res | First-in-human trial of sacituzumab govitecan in diverse metastatic solid tumors |
| [28558150](https://pubmed.ncbi.nlm.nih.gov/28558150/) | 2017 | Review | Cancer | Safety and pharmacokinetics of sacituzumab govitecan across epithelial cancers |
| [9726101](https://pubmed.ncbi.nlm.nih.gov/9726101/) | 1998 | Review | Oncology (Williston Park) | Irinotecan activity across lymphoma, leukemia, and breast, pancreatic, ovarian and small-cell lung cancers |
| [12800602](https://pubmed.ncbi.nlm.nih.gov/12800602/) | 2003 | Review | Oncology (Williston Park) | Rationale for sequential mitomycin and irinotecan in advanced breast cancer; marginal single-agent activity, preclinical synergy |
| [26101915](https://pubmed.ncbi.nlm.nih.gov/26101915/) | 2015 | Preclinical | Oncotarget | Trop-2 as a target for sacituzumab govitecan (SN-38 conjugate) in solid cancers |
| [40749148](https://pubmed.ncbi.nlm.nih.gov/40749148/) | 2025 | Early-phase | J Clin Oncol | Dendrimer-nanoparticle SN38 (DEP-SN38) in advanced solid tumors: safety and preliminary efficacy |
| [19059062](https://pubmed.ncbi.nlm.nih.gov/19059062/) | 2008 | Review | Clin Lab Med | Pharmacogenomics of tamoxifen and irinotecan, including UGT1A1-linked toxicity |

## US Market Information

No approved-indication text is available in the records.

<!-- review:begin us-lic-20261106-irinotecan-2 -->

> **Review correction (2026-11-06)**: Originally stated: "The records list 9 valid US licenses, and no approved-indication text is available in the records." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-irinotecan-2 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA077260 | IRINOTECAN HYDROCHLORIDE | TEVA PARENTERAL | Injectable; injection | Valid |
| ANDA077776 | IRINOTECAN HYDROCHLORIDE | FRESENIUS KABI USA | Injectable; injection | Valid |
| ANDA077915 | IRINOTECAN HYDROCHLORIDE | HOSPIRA | Injectable; injection | Valid |
| ANDA078589 | IRINOTECAN HYDROCHLORIDE | ACTAVIS TOTOWA | Injectable; injection | Valid |
| ANDA078753 | IRINOTECAN HYDROCHLORIDE | HIKMA | Injectable; injection | Valid |

Showing 5 of 29 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Conventional cytotoxic (topoisomerase I inhibitor) |
| Myelosuppression Risk | High (neutropenia, thrombocytopenia and anemia appear among the knowledge-graph contraindicated conditions) |
| Emetogenicity Classification | Moderate |
| Monitoring Items | CBC with differential, liver function and bilirubin, renal function, electrolytes, diarrhea and hydration status |
| Handling Protection | Follow cytotoxic drug handling regulations. Please refer to the package insert warnings and precautions |

## Safety Considerations

- **Conditions flagged as contraindications in the knowledge graph (not label text):** kidney disease, liver disease, gallbladder disease, pancreatitis, pyoureter, thrombocytopenia, neutropenia, agranulocytosis, anemia (including macrocytic anemia), ileus, intestinal obstruction, hyperbilirubinemia (including hereditary forms and Gilbert syndrome), interstitial lung disease, and diarrheal disease.
- **Drug Interactions:** 100 interactions were found. The main one is **clarithromycin (Major)**. Many moderate interactions were identified, including aprepitant, dexamethasone, cimetidine, miconazole, eluxadoline, metreleptin, and numerous laxatives (bisacodyl, picosulfuric acid, magnesium salts, lactulose, lactitol, castor oil, mineral oil, glycerin, mannitol, phenolphthalein). Levofloxacin is minor.

Official label warnings and contraindications were not available for this report. Please refer to the package insert for full safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The TxGNN score is high, but the only trial testing irinotecan directly in breast cancer is a 12-patient Phase 1 study. Supportive data come mostly from SN-38 conjugates and liposomal or PEGylated formulations, which do not validate free irinotecan. Older reviews describe marginal single-agent activity. Official label safety data are also missing. At present this is a research question rather than a development candidate.

<!-- review:begin us-lic-20261106-irinotecan-3 -->

> **Review correction (2026-12-01)**: Originally stated: "Official label safety data are also missing, although the drug is marketed in the US with 9 valid licenses." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-irinotecan-3 -->

**To proceed, the following is needed:**
- Official FDA label warnings and contraindications, which block safety screening
- Mechanism of action data from DrugBank
- Review of the PHENOMENAL study (liposomal irinotecan in HER2-negative breast cancer with brain metastases) and related data to judge whether irinotecan formulations show breast cancer efficacy
- A defined breast cancer subtype and combination strategy, such as triple-negative disease or brain metastases
- Clarification of which formulation would be pursued

<!-- review:begin us-lic-20261106-irinotecan-1 -->

> **Review correction (2026-11-06)**: Originally stated: "Clarification of why US licenses are cancelled and which formulation would be pursued" Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-irinotecan-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "why US licenses are cancelled and" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-06 | Removed: "The records list 9 valid US licenses, and n" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 9 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data for irinotecan is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Camptosar (irinotecan hydrochloride) prescribing information, Pharmacia & Upjohn Company LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e518dfc6-7e93-4fee-a66c-51e1ab71c056) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

