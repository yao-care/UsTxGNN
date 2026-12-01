---
layout: default
title: Fluorouracil
parent: Model Prediction Only (L5)
nav_order: 723
evidence_level: L5
indication_count: 10
monitor_inn: "FLUOROURACIL"
predicted_indications: ["botryoid-type embryonal rhabdomyosarcoma of the vagina", "rhabdomyosarcoma (disease)", "parameningeal embryonal rhabdomyosarcoma", "embryonal extrahepatic bile duct rhabdomyosarcoma", "prostate embryonal rhabdomyosarcoma", "extrahepatic bile duct rhabdomyosarcoma", "liver sarcoma", "hereditary persistence of fetal hemoglobin-sickle cell disease syndrome", "sickle cell-hemoglobin E disease syndrome", "sickle cell-beta-thalassemia disease syndrome"]
last_modified_at: 2026-11-24
description: "Fluorouracil: predicted new indication Botryoid-type embryonal rhabdomyosarcoma of the vagina (evidence level L5). In the US: 52 FDA applications (24 active)"
---

# Fluorouracil
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **10** 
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

## Fluorouracil: Botryoid-type embryonal rhabdomyosarcoma of the vagina
{: .text-alpha }

## One-Sentence Summary

Fluorouracil is an antimetabolite chemotherapy drug, originally used for skin conditions (such as actinic keratosis and basal cell carcinoma) and gastrointestinal cancers (colon, pancreatic and gastric).
The TxGNN model predicts it may be effective for **botryoid-type embryonal rhabdomyosarcoma of the vagina** (the top-ranked prediction), but **no clinical trials** and **no relevant literature** currently support this specific prediction.
The broader rhabdomyosarcoma prediction is supported only by a few old reviews and a single case report.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Botryoid-type embryonal rhabdomyosarcoma of the vagina |
| TxGNN Prediction Score | 0.9975 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 24 of 52) |
| Number of FDA Applications | 52 (active: 24) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for fluorouracil: "Fluorouracil is a nucleoside metabolic inhibitor that interferes with the synthesis of deoxyribonucleic acid (DNA) and to a lesser extent inhibits the formation of ribonucleic acid (RNA); these affect rapidly growing cells and may lead to cell death. Fluorouracil is converted to three main active metabolites: 5-fluoro-2′-deoxyuridine-5′-monophosphate (FdUMP), 5-fluorouridine-5′triphosphate (FUTP) and 5-fluoro-2′-deoxyuridine-5′-triphosphate (FdUTP)." ([DailyMed: Favlyxa (fluorouracil) prescribing information, Avyxa Pharma, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=1daf714b-704c-4bcc-b6e0-6f0eb2bfe66b), label version 2026-10-23; accessed 2026-11-19.) Based on general pharmacological knowledge, fluorouracil inhibits thymidylate synthase and is incorporated into RNA and DNA, which makes it cytotoxic to rapidly dividing cells. Its efficacy in gastrointestinal cancers and in skin lesions is well established.

The link to rhabdomyosarcoma is weak. It rests on the general idea that an antimetabolite may act against proliferating sarcoma cells. Standard rhabdomyosarcoma regimens (such as VAC/VDC-based) do not include fluorouracil, so the prediction is not backed by current clinical practice. The score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, such as biliary tract carcinoma where fluorouracil is used, not biological evidence. That is a different histology.

The same pattern applies to the other top-ranked predictions. These are rhabdomyosarcoma subtypes (parameningeal, prostate and extrahepatic bile duct), liver sarcoma, and three sickle cell disease syndromes. The sickle cell predictions are speculative, since they would depend on fetal haemoglobin induction by cytotoxic agents, and fluorouracil's toxicity is unfavourable in a chronic non-malignant disease.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

No literature was retrieved for the top-ranked prediction (vaginal botryoid-type rhabdomyosarcoma). The closest available evidence is for the broader "rhabdomyosarcoma" prediction (rank 2):

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [3884137](https://pubmed.ncbi.nlm.nih.gov/3884137/) | 1985 | Review | Cancer | Adjuvant chemotherapy for childhood sarcomas, about half of which are rhabdomyosarcomas; no fluorouracil-specific evidence is evident in the excerpt |
| [6277228](https://pubmed.ncbi.nlm.nih.gov/6277228/) | 1981 | Review | Ann Acad Med Singapore | General overview of curable cancers with chemotherapy, including childhood rhabdomyosarcoma |
| [42483493](https://pubmed.ncbi.nlm.nih.gov/42483493/) | 2026 | Case report | Case Rep Oncol Med | Adult lingual rhabdomyosarcoma; cisplatin plus 5-fluorouracil was followed by disease progression, and a later vincristine/actinomycin D-based regimen was used |
| [3951398](https://pubmed.ncbi.nlm.nih.gov/3951398/) | 1986 | Cohort | Med Pediatr Oncol | Childhood nasopharyngeal carcinoma outcomes; not specific to rhabdomyosarcoma |

These sources are old, indirect or anecdotal. The only recent report (2026) describes progression on a fluorouracil-containing regimen, so it does not support efficacy.

## US Market Information

<!-- review:begin us-lic-20261124b-fluorouracil-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Seven further cancelled ANDAs exist (injection, solution, cream and topical solution forms)." Removed: this statement described the earlier model-written license table, which has been replaced by the program-generated table under US Market Information (Drugs@FDA and the NDC Directory). Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261124b-fluorouracil-1 -->

Fluorouracil has been marketed (current status: see the Quick Overview and the table under US Market Information). The approved indication text was not available in the data compiled for this report.

<!-- review:begin us-lic-20261106-fluorouracil-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Fluorouracil is marketed, with 12 valid licenses." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-fluorouracil-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA040278 | FLUOROURACIL | FRESENIUS KABI USA | Injectable; injection | Valid |
| ANDA040279 | FLUOROURACIL | FRESENIUS KABI USA | Injectable; injection | Valid |
| ANDA040743 | FLUOROURACIL | ACCORD HLTHCARE | Injectable; injection | Valid |
| ANDA040798 | FLUOROURACIL | ACCORD HLTHCARE | Injectable; injection | Valid |
| ANDA076526 | FLUOROURACIL | TARO | Solution; topical | Valid |

Showing 5 of 52 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

 Fluorouracil has both injectable and topical (cream) formulations.

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Conventional cytotoxic (fluoropyrimidine antimetabolite) |
| Myelosuppression Risk | Medium to high for systemic use. The knowledge graph lists neutropenia, leukopenia, thrombocytopenia and agranulocytosis as contraindication-linked conditions |
| Emetogenicity Classification | Low to moderate (by drug class) |
| Monitoring Items | CBC with differential, liver and renal function, and DPD deficiency considerations |
| Handling Protection | Follow cytotoxic drug handling regulations for injectable formulations |

Please refer to the package insert warnings and precautions for full details.

## Safety Considerations

No label-based warnings or contraindications were available in the data compiled for this report. The knowledge graph links fluorouracil to the following conditions as contraindications (these come from graph edges, not label text):

- **Haematological:** thrombocytopenia, neutropenia, agranulocytosis, leukopenia
- **Organ disease:** kidney disease, liver disease, gallbladder disease
- **Gastrointestinal and mucosal:** diarrhoeal disease, active peptic ulcer disease, stomatitis, pharyngitis, pyoureter
- **Genetic:** dihydropyrimidine dehydrogenase (DPD) deficiency

**Drug interactions:** 100 interactions were identified. The main ones with a stated severity are:
- **Moderate:** metronidazole, tinidazole
- **Minor:** cimetidine, levofloxacin

Many other interactions have an unknown severity level (for example calcitriol, doxycycline, pantoprazole, omeprazole, metformin, morphine and triamcinolone).

Please refer to the package insert for complete safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction score is high (0.9975), but the evidence is at the model-prediction-only level (L5). There are no clinical trials and no relevant literature for the top-ranked indication. Fluorouracil is not part of standard rhabdomyosarcoma regimens.

<!-- review:begin us-lic-20261106-fluorouracil-2 -->

> **Review correction (2026-12-01)**: Originally stated: "Fluorouracil is not part of standard rhabdomyosarcoma regimens, and the drug is marketed with 12 valid US licenses." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-fluorouracil-2 -->

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (currently a blocking gap for safety screening)
- Mechanism of action data from DrugBank
- A systematic search for fluorouracil use in rhabdomyosarcoma, including preclinical data and pediatric oncology protocols
- A comparison against current standard-of-care regimens, to show a plausible added benefit
- A route and formulation assessment (injectable versus topical), since this has not yet been evaluated
- A DPD deficiency screening plan and a haematological monitoring plan

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Removed: "with 12 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 12 valid US licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Favlyxa (fluorouracil) prescribing information, Avyxa Pharma, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=1daf714b-704c-4bcc-b6e0-6f0eb2bfe66b) |
| 2026-11-24 | Removed: "Seven further cancelled ANDAs exist (injection, solution, cream and topical solution forms)." | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

