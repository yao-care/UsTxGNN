---
layout: default
title: Dacarbazine
parent: Model Prediction Only (L5)
nav_order: 563
evidence_level: L5
indication_count: 1
monitor_inn: "DACARBAZINE"
predicted_indications: ["upper aerodigestive tract neoplasm"]
last_modified_at: 2026-11-24
description: "Dacarbazine: predicted new indication Upper aerodigestive tract neoplasm (evidence level L5). In the US: 10 FDA applications (3 active)"
---

# Dacarbazine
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

## Dacarbazine: Upper aerodigestive tract neoplasm
{: .text-alpha }

## One-Sentence Summary

Dacarbazine is an alkylating chemotherapy drug originally used for Hodgkin lymphoma and metastatic melanoma.
The TxGNN model predicts it may be effective for **upper aerodigestive tract neoplasm**,
but there are **0 registered clinical trials** and only indirect literature (**20 publications**, none showing direct efficacy in this indication) supporting this direction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Upper aerodigestive tract neoplasm |
| TxGNN Prediction Score | 0.9926 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 3 of 10) |
| Number of FDA Applications | 10 (active: 3) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of dacarbazine as: DNA inhibitor ([ChEMBL CHEMBL476 (dacarbazine): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL476), CC BY-SA 3.0; accessed 2026-11-19.) Based on general knowledge of the drug class, dacarbazine is an alkylating agent. Its active metabolite (MTIC) methylates DNA and is cytotoxic to rapidly dividing tumour cells. This gives a plausible but generic link to head and neck and upper aerodigestive tract malignancies.

The retrieved literature does not show direct evidence in squamous cell carcinoma of the upper aerodigestive tract. It instead covers tumour types where dacarbazine has been used: melanoma (including mucosal disease), Hodgkin lymphoma involving head and neck sites, medullary thyroid carcinoma (dacarbazine plus 5-FU), and head and neck paragangliomas. The very high TxGNN score most likely reflects these related-tumour associations and not validated efficacy in this indication. The prediction should therefore be treated as a hypothesis.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

No randomised trial directly tests dacarbazine in this indication. The most relevant publications are below.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [41481311](https://pubmed.ncbi.nlm.nih.gov/41481311/) | 2026 | RCT (Phase 3) | JAMA Oncol | Toripalimab vs dacarbazine as first-line therapy in advanced acral melanoma; dacarbazine was the comparator, so the evidence is indirect |
| [7826911](https://pubmed.ncbi.nlm.nih.gov/7826911/) | 1994 | Clinical study | Ann Oncol | Small series of dacarbazine plus 5-FU in advanced medullary thyroid cancer |
| [20564093](https://pubmed.ncbi.nlm.nih.gov/20564093/) | 2010 | Cohort | Cancer | Characteristics and outcomes of Hodgkin lymphoma involving head and neck sites |
| [34654328](https://pubmed.ncbi.nlm.nih.gov/34654328/) | 2024 | Cohort | Ear Nose Throat J | Single-institution experience with six head and neck malignant paragangliomas |
| [31621203](https://pubmed.ncbi.nlm.nih.gov/31621203/) | 2019 | Prospective observational | Cancer Med | Carbon-ion radiotherapy plus DAV chemotherapy (dacarbazine, nimustine, vincristine) in 21 patients with head and neck mucosal melanoma |
| [11815960](https://pubmed.ncbi.nlm.nih.gov/11815960/) | 2002 | Preclinical | Cancer | Dacarbazine combined with radioimmunotherapy in medullary thyroid carcinoma xenografts in mice |
| [12845209](https://pubmed.ncbi.nlm.nih.gov/12845209/) | 2003 | Case report | Onkologie | Mucosal metastases of malignant melanoma in the oesophagus, stomach, bladder and tonsil |
| [12113649](https://pubmed.ncbi.nlm.nih.gov/12113649/) | 2002 | Review | Am J Clin Dermatol | Current concepts in melanoma management |
| [20138008](https://pubmed.ncbi.nlm.nih.gov/20138008/) | 2010 | Review | Transfus Apher Sci | Hodgkin lymphoma in HIV-infected patients |
| [20627492](https://pubmed.ncbi.nlm.nih.gov/20627492/) | 2010 | Review | Clin Oncol | Medullary thyroid carcinoma overview |

## US Market Information

Approved indication text is not available in the records.

<!-- review:begin us-lic-20261106-dacarbazine-1 -->

> **Review correction (2026-11-06)**: Originally stated: "All three US authorisations for single-agent dacarbazine are cancelled. Approved indication text is not available in the records." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-dacarbazine-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA075259 | DACARBAZINE | MEITHEAL | Injectable; injection | Valid |
| ANDA075371 | DACARBAZINE | FRESENIUS KABI USA | Injectable; injection | Valid |
| ANDA075812 | DACARBAZINE | HIKMA | Injectable; injection | Valid |
| ANDA070821 | DACARBAZINE | QUAD PHARMS | Injectable; injection | Discontinued in Drugs@FDA |
| ANDA070822 | DACARBAZINE | QUAD PHARMS | Injectable; injection | Discontinued in Drugs@FDA |

Showing 5 of 10 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Conventional cytotoxic (alkylating agent) |
| Myelosuppression Risk | Please refer to the package insert warnings and precautions. The knowledge graph links the drug to leukopenia, thrombocytopenia and anaemia as contraindicated conditions, which suggests haematological toxicity is a concern |
| Emetogenicity Classification | Please refer to the package insert warnings and precautions |
| Handling Protection | Must follow cytotoxic drug handling regulations |

## Safety Considerations

- **Contraindicated conditions (from the knowledge graph, not label text)**: kidney disease, pyoureter, liver disease, gallbladder disease, thrombocytopenia, anaemia, macrocytic anaemia, leukopenia, hepatic vein thrombosis, Budd-Chiari syndrome.
- **Drug Interactions**: 100 interactions were found. Of those shown, naltrexone is rated Moderate and levofloxacin Minor. The remainder, including pantoprazole, morphine, metformin, omeprazole, palonosetron, prednisone, simvastatin, aprepitant and ondansetron, have no severity rating.

Please refer to the package insert for label warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a high model score and indirect literature from other tumour types. Evidence is at L4.

**To proceed, the following is needed:**
- Review of the current FDA package insert for warnings and contraindications, since this safety data is missing
- Detailed mechanism of action data
- Direct preclinical or clinical evidence in upper aerodigestive tract tumours, in particular squamous cell carcinoma
- Clarification of the regulatory pathway
- Comparison with current standard therapies for this indication

<!-- review:begin us-lic-20261106-dacarbazine-2 -->

> **Review correction (2026-12-01)**: Originally stated: "Clarification of the regulatory pathway; the drug is marketed in the US, with 3 of 3 licenses valid" Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-dacarbazine-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "All three US authorisations for single-agent dacarbazine are cancelled" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 3 of 3 licenses valid" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL476 (dacarbazine): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL476) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

