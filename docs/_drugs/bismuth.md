---
layout: default
title: Bismuth
parent: Model Prediction Only (L5)
nav_order: 487
evidence_level: L5
indication_count: 10
drugbank_id: DB01294
monitor_inn: "Bismuth subsalicylate"
predicted_indications: ["paratyphoid fever", "diffuse scleroderma", "salmonellosis", "typhoid fever", "conjunctivitis", "relapsing fever", "acute contagious conjunctivitis", "gingivitis", "punctate epithelial keratoconjunctivitis", "otitis externa"]
last_modified_at: 2026-12-20
description: "Bismuth: predicted new indication Paratyphoid fever (evidence level L5). In the US: no FDA-approved application; 50 OTC monograph/unapproved NDC listings"
---

# Bismuth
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

## Bismuth: Paratyphoid fever
{: .text-alpha }

## One-Sentence Summary

Bismuth is a metal-based agent used in gastrointestinal and topical products. The TxGNN model predicts it may be effective for **paratyphoid fever**, with a score of 0.9998. **No clinical trials and no publications** directly support this prediction, so it remains a model output only.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Paratyphoid fever |
| TxGNN Prediction Score | 0.9998 |
| Evidence Level | L5 |
| US Market Status | Marketed (no FDA-approved application; OTC monograph / unapproved listings: 50) |
| Authorization Number | 0 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of bismuth as: Cyclooxygenase inhibitor ([ChEMBL CHEMBL1120 (bismuth subsalicylate): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1120), CC BY-SA 3.0; accessed 2026-12-20.) The only link that can be suggested is a plausible but unverified one: bismuth salts have antimicrobial and anti-secretory activity against enteric pathogens, which could in theory extend to *Salmonella* Paratyphi.

This link has not been shown. Paratyphoid fever is a systemic bacterial infection for which antibiotics are the standard of care. A luminal agent such as bismuth is unlikely to be adequate on its own. The prediction should therefore be treated as a hypothesis for investigation, not as a supported use.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for paratyphoid fever.

Indirect literature exists only for other conditions, such as salmonellosis and gingivitis, and it does not address this prediction. It is therefore not used to raise the evidence level.

## US Market Information

The local data show that bismuth-containing products are marketed in the United States, with 50 listed products in pellet, oral liquid-filled capsule and ointment forms. No individual licence records are available, so no authorization table is presented.

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDC 0220-0851 | Bismuthum metallicum | Boiron | Pellet | NDC listing, no FDA application (unapproved homeopathic) |
| NDC 0220-0856 | Bismuthum metallicum | Boiron | Pellet | NDC listing, no FDA application (unapproved homeopathic) |
| NDC 37662-0016 | Bismuthum Phosphoricum | Hahnemann Laboratories, INC. | Pellet | NDC listing, no FDA application (unapproved homeopathic) |
| NDC 37662-0017 | Bismuthum Phosphoricum | Hahnemann Laboratories, INC. | Pellet | NDC listing, no FDA application (unapproved homeopathic) |
| NDC 37662-0018 | Bismuthum Phosphoricum | Hahnemann Laboratories, INC. | Pellet | NDC listing, no FDA application (unapproved homeopathic) |

Showing 5 of 50 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information. No drug interaction records were found in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a high model score alone. There are no trials or publications on paratyphoid fever, the mechanism is unverified, and effective antibiotic treatment already exists. The evidence level is L5.

**To proceed, the following is needed:**
- Package insert warnings and contraindications (a blocking gap for safety screening)
- Mechanism of action data for bismuth
- Laboratory or clinical data on activity against *Salmonella* Paratyphi
- Evidence that a luminal agent could add value to antibiotic therapy in a systemic infection

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism of action data is not available for bismuth in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL1120 (bismuth subsalicylate): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1120) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

