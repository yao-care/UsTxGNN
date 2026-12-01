---
layout: default
title: Mitomycin
parent: Model Prediction Only (L5)
nav_order: 936
evidence_level: L5
indication_count: 7
monitor_inn: "MITOMYCIN"
predicted_indications: ["solid pseudopapillary carcinoma of pancreas", "osteoclastic giant cell tumor of pancreas", "pancreatic carcinoma with mixed differentiation", "mixed ductal-endocrine carcinoma of pancreas", "undifferentiated pancreatic carcinoma", "pancreatic intraductal papillary-mucinous neoplasm", "pancreatic acinar cell cystadenocarcinoma"]
last_modified_at: 2026-11-24
description: "Mitomycin: predicted new indication Solid pseudopapillary carcinoma of pancreas (evidence level L5). In the US: 18 FDA applications (13 active)"
---

# Mitomycin
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **7** 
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

## Mitomycin: Solid pseudopapillary carcinoma of pancreas
{: .text-alpha }

## One-Sentence Summary

Mitomycin is an injectable cytotoxic anticancer drug that damages tumour cell DNA.
The TxGNN model predicts it may be useful for **solid pseudopapillary carcinoma of pancreas**, with a score of **0.9986**.
The data compiled for this report contain **no clinical trials and no publications** on this disease, so the prediction rests on the model alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Solid pseudopapillary carcinoma of pancreas |
| TxGNN Prediction Score | 0.9986 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 13 of 18) |
| Number of FDA Applications | 18 (active: 13) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the FDA-approved prescribing information for mitomycin: "Mitomycin selectively inhibits the synthesis of deoxyribonucleic acid (DNA). The guanine and cytosine content correlates with the degree of mitomycin-induced cross-linking. At high concentrations of the drug, cellular RNA and protein synthesis are also suppressed." ([DailyMed: Mutamycin (mitomycin) prescribing information, Accord BioPharma Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=cbf0f6ba-3a53-4791-9a85-5c6b271eeb8e), label version 2025-03-12; accessed 2026-11-19.) Mitomycin is generally known as a DNA cross-linking agent. It damages DNA in rapidly dividing cells, which gives it a broad cytotoxic rationale against solid tumours. The model appears to link this activity to the pancreatic tumour setting.

There are important caveats. Solid pseudopapillary carcinoma of the pancreas is a low-grade neoplasm that is typically treated by surgery. No trial or publication supplied here shows that mitomycin benefits patients with this tumour. The prediction is therefore a hypothesis rather than a supported finding. The high score alone cannot establish clinical usefulness.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

Mitomycin has been marketed in the US mainly as an injectable (lyophilised powder for solution); topical, pyelocalyceal and intravesical products are also on record (current status: see the Quick Overview and the table under US Market Information). The list may be partial. The approved indication text is not recorded in the local data.

<!-- review:begin us-lic-20261106-mitomycin-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Mitomycin is marketed in the US only as an injectable (lyophilised powder for solution). Of the 8 licences in the records reviewed, 7 are valid and 1 is cancelled." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-mitomycin-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA064117 | MITOMYCIN | HIKMA | Injectable; injection | Valid |
| ANDA064144 | MITOMYCIN | ACCORD HLTHCARE | Injectable; injection | Valid |
| ANDA064180 | MITOMYCIN | HIKMA | Injectable; injection | Valid |
| ANDA202670 | MITOMYCIN | ADAPTIS | Injectable; injection | Valid |
| ANDA203386 | MITOMYCIN | ADAPTIS | Injectable; injection | Valid |

Showing 5 of 18 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Conventional cytotoxic (antitumour antibiotic, DNA cross-linking) |
| Myelosuppression Risk | High (delayed and cumulative bone marrow suppression, including thrombocytopenia and leukopenia, is expected) |
| Emetogenicity Classification | Low to moderate |
| Monitoring Items | CBC with differential and platelets, renal function, signs of haemolytic-uremic syndrome |
| Handling Protection | Must follow cytotoxic drug handling regulations |

Please also refer to the package insert warnings and precautions.

## Safety Considerations

- **Conditions flagged as cautions** (from relation data, not label text): kidney disease, thrombocytopenia, blood coagulation disease, anaemia, leukopenia, haemolytic-uremic syndrome, congestive heart failure and heart failure, stomatitis, and pyoureter.
- **Drug Interactions**: 100 interactions are recorded. Those with a stated severity are:
  - Major: deferiprone, samarium (153Sm) lexidronam.
  - Moderate: palifermin, strontium chloride Sr-89, fostamatinib.
  - Minor: levofloxacin.
  - Many other entries, such as warfarin, prednisone, dexamethasone, ondansetron and omeprazole, have no severity grade recorded.

Please refer to the package insert for full warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction score is high (0.9986), but no trial or publication studies mitomycin in this disease, so the evidence level is L5. The tumour is low-grade and usually managed surgically, and mitomycin carries substantial myelosuppression and renal risks. These do not justify moving forward without supporting data.

**To proceed, the following is needed:**
- Disease-specific preclinical or clinical evidence for mitomycin in solid pseudopapillary carcinoma of pancreas
- Mechanism-of-action data to support the mechanistic link
- Package insert warnings and contraindications for a formal safety screen
- Assessment of whether a systemic cytotoxic agent has a realistic role beyond surgery for this tumour, including route and dosing considerations

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Removed: "Of the 8 licences in the records reviewed, 7 are valid and 1 is cancelled" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism-of-action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Mutamycin (mitomycin) prescribing information, Accord BioPharma Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=cbf0f6ba-3a53-4791-9a85-5c6b271eeb8e) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

