---
layout: default
title: Naphazoline
parent: Model Prediction Only (L5)
nav_order: 953
evidence_level: L5
indication_count: 10
monitor_inn: "NAPHAZOLINE"
predicted_indications: ["hypotrichosis simplex of the scalp", "congenital hypotrichosis milia", "diffuse alopecia areata", "alopecia", "primary hereditary glaucoma", "hypertrichosis (disease)", "Ambras type hypertrichosis universalis congenita", "open-angle glaucoma", "malformation syndrome with odontal and/or periodontal component", "syndrome with a Dandy-Walker malformation as major feature"]
last_modified_at: 2026-11-24
description: "Naphazoline: predicted new indication Hypotrichosis simplex of the scalp (evidence level L5). In the US: 13 FDA applications (5 active), plus 53 OTC monograph/unapproved NDC listings"
---

# Naphazoline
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

## Naphazoline: Hypotrichosis simplex of the scalp
{: .text-alpha }

## One-Sentence Summary

Naphazoline is a topical alpha-adrenergic vasoconstrictor, used to temporarily relieve eye redness and nasal congestion.
The TxGNN model predicts it may be effective for **hypotrichosis simplex of the scalp**,
but there are currently **0 clinical trials** and **0 publications** supporting this direction, so the score comes from the TxGNN model (deep learning) alone and may reflect similarities the model learned between related diseases, not biological evidence.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Hypotrichosis simplex of the scalp |
| TxGNN Prediction Score | 0.9983 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 5 of 13; OTC monograph / unapproved listings: 53) |
| Number of FDA Applications | 13 (active: 5) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of naphazoline as: Adrenergic receptor alpha agonist ([ChEMBL CHEMBL1706 (naphazoline hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1706), CC BY-SA 3.0; accessed 2026-12-01.) Based on pharmacology records, naphazoline binds alpha-1A, alpha-2A and alpha-2C adrenoceptors, and it is used as a vasoconstrictor that narrows swollen blood vessels, for example to reduce eye redness.

The prediction is difficult to justify mechanistically. No plausible link has been established between an alpha-adrenergic vasoconstrictor and hair follicle biology or the genetic basis of hypotrichosis simplex (for example CDSN, APCDD1 or RPL21 variants). Vasoconstriction is also the opposite of the vasodilator-based approach of hair growth agents such as minoxidil.

The high score comes from the TxGNN model (deep learning) only and may reflect similarities the model learned between related diseases, not biological evidence. The other top-ranked predictions (other hair disorders, including both hypotrichosis and hypertrichosis, as well as unrelated congenital malformation syndromes) suggest the model is reflecting learned similarities between related diseases rather than biology.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for the top prediction.

For context, the only publication retrieved across the top ten predictions concerns open-angle glaucoma (rank 8): [PMID 1295525](https://pubmed.ncbi.nlm.nih.gov/1295525/) (1992, Australian and New Zealand Journal of Ophthalmology) examined topical corticosteroids and laser-induced peripheral anterior synechiae after argon laser trabeculoplasty. It does not evaluate naphazoline and is not direct evidence.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA078208 | NAPHAZOLINE HYDROCHLORIDE AND PHENIRAMINE MALEATE | ALTAIRE PHARMS INC | Solution/drops; ophthalmic | Valid |
| ANDA202795 | NAPHAZOLINE HYDROCHLORIDE AND PHENIRAMINE MALEATE | RISING | Solution/drops; ophthalmic | Valid |
| NDA020065 | OPCON-A | BAUSCH AND LOMB | Solution/drops; ophthalmic | Valid |
| NDA020226 | NAPHCON-A | ALCON | Solution/drops; ophthalmic | Valid |
| NDA020485 | VISINE | KENVUE BRANDS | Solution/drops; ophthalmic | Valid |

Showing 5 of 66 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Target pharmacology**: Naphazoline acts on alpha-1A, alpha-2A and alpha-2C adrenoceptors (human). A mouse trace amine receptor (Taar4) is also listed. No drug-drug interaction levels were reported.
- **Knowledge-graph contraindication signals** (from the TxGNN knowledge graph, not from label text): hypertension and hypertensive disorder, hyperglycemia, diabetes mellitus, diabetic ketoacidosis, angle-closure (closed-angle) glaucoma, cardiovascular and heart disease, hyperthyroidism, Graves disease, thyrotoxicosis, eye infectious disease, and conjunctivitis.
- Relevant to the glaucoma predictions: as a nonselective alpha agonist, naphazoline may cause mydriasis, which could precipitate angle closure.

Please refer to the package insert for full safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
All ten predicted indications are supported only by model scores, with no clinical trials and no relevant publications. For the top prediction, there is no mechanistic basis, and the drug's vasoconstrictive action may even work against hair growth.

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (a blocking gap for safety screening)
- Mechanism of action data to allow mechanistic-link analysis
- A credible biological rationale linking alpha-adrenergic agonism to hair follicle or the other predicted conditions
- Any preclinical or clinical evidence for naphazoline in the predicted indication
- Route and formulation compatibility assessment (current forms are nasal spray and ophthalmic drops, not scalp-appropriate)
- Consideration of whether the glaucoma predictions (ranks 5 and 8) merit review, given the angle-closure risk

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL1706 (naphazoline hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1706) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

