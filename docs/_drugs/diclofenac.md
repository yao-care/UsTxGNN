---
layout: default
title: Diclofenac
parent: Model Prediction Only (L5)
nav_order: 602
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
monitor_inn: "DICLOFENAC"
predicted_indications: ["hypotrichosis simplex of the scalp", "acromesomelic dysplasia, Hunter-Thompson type", "pseudoachondroplasia", "brachyolmia", "brachyolmia-amelogenesis imperfecta syndrome", "congenital hypotrichosis milia", "myosclerosis", "diffuse alopecia areata", "juvenile idiopathic arthritis", "WHIM syndrome"]
description: "Diclofenac: predicted new indication Hypotrichosis simplex of the scalp (evidence level L5). In the US: 98 FDA applications (65 active), plus 10 OTC monograph/unapproved NDC listings"
---

# Diclofenac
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

## Diclofenac: Hypotrichosis simplex of the scalp
{: .text-alpha }

## One-Sentence Summary

Diclofenac is a nonsteroidal anti-inflammatory drug (NSAID) originally used for skin conditions such as actinic keratosis and for joint diseases such as rheumatoid arthritis, ankylosing spondylitis and osteoarthritis.
The TxGNN model predicts it may be effective for **Juvenile Idiopathic Arthritis (JIA)**, the only one of the top 10 predictions with any supporting literature.
There are currently **0 clinical trials** and **14 publications** on this direction, mostly small, older, uncontrolled or comparative studies in children and reviews.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Hypotrichosis simplex of the scalp |
| TxGNN Prediction Score | 0.9969 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 65 of 98; OTC monograph / unapproved listings: 10) |
| Number of FDA Applications | 98 (active: 65) |
| Recommended Decision | Proceed with Guardrails |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for diclofenac: "Diclofenac has analgesic, anti-inflammatory, and antipyretic properties. The mechanism of action of diclofenac, like that of other NSAIDs, is not completely understood but involves inhibition of cyclooxygenase (COX-1 and COX-2)." ([DailyMed: Diclofenac Sodium Delayed Release (diclofenac sodium) prescribing information, Preferred Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=bc99e6af-7050-4653-a681-5b252305a970), label version 2026-09-24; accessed 2026-11-19.) Diclofenac is a well-known NSAID that inhibits cyclooxygenase (COX) enzymes, which reduces prostaglandin production and thereby joint inflammation, pain and stiffness.

JIA shares the same inflammatory joint pathology as diclofenac's established indications (rheumatoid arthritis, ankylosing spondylitis, osteoarthritis). COX inhibition addresses symptoms in JIA in the same way. This is symptomatic relief, not disease modification, and NSAIDs in JIA are typically used alongside disease-modifying drugs (DMARDs) and biologics.

By contrast, the other nine top predictions (e.g. hypotrichosis simplex, pseudoachondroplasia, brachyolmia, alopecia areata, WHIM syndrome) are mostly genetic or autoimmune disorders with no credible link to COX inhibition. Their high scores come from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence, and they have no trials or literature. They are not recommended for further work.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Of the 14 publications retrieved, the table lists those most relevant to diclofenac in juvenile arthritis. Several other retrieved papers concern other NSAIDs or unrelated topics and are not listed.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [3052965](https://pubmed.ncbi.nlm.nih.gov/3052965/) | 1988 | Single-blind crossover study | Clin Exp Rheumatol | Compared naproxen, tolmetin and diclofenac (2 mg/kg/day) in 28 children with seronegative juvenile chronic arthritis over 12 weeks |
| [6361986](https://pubmed.ncbi.nlm.nih.gov/6361986/) | 1983 | Open-label clinical study | Scand J Rheumatol | Diclofenac sodium in juvenile rheumatoid arthritis, including pharmacokinetics in children aged 2-7 |
| [2235663](https://pubmed.ncbi.nlm.nih.gov/2235663/) | 1990 | Open non-comparative study | Pediatr Med Chir | Diclofenac sodium in 26 patients aged 2-16 years with polyarticular juvenile chronic arthritis |
| [10756785](https://pubmed.ncbi.nlm.nih.gov/10756785/) | 1997 | Comparative study | Rev Med Chir Soc Med Nat Iasi | Compared diclofenac, another NSAID and aspirin in 100 children with juvenile chronic arthritis |
| [723822](https://pubmed.ncbi.nlm.nih.gov/723822/) | 1978 | Clinical report | Minerva Pediatr | Sodium diclofenac in infantile rheumatoid arthritis (no abstract available) |
| [8422565](https://pubmed.ncbi.nlm.nih.gov/8422565/) | 1993 | Review | Br J Rheumatol | Diclofenac, ibuprofen, tolmetin and naproxen are comparable in efficacy and tolerance for joint symptoms in children |
| [1884567](https://pubmed.ncbi.nlm.nih.gov/1884567/) | 1991 | Review | Clin Pharmacokinet | Pharmacokinetics of drugs used in juvenile arthritis, including NSAIDs |
| [11735667](https://pubmed.ncbi.nlm.nih.gov/11735667/) | 2001 | Review | Paediatr Drugs | Risks and benefits of NSAIDs in children, with JIA as a common indication |
| [17474954](https://pubmed.ncbi.nlm.nih.gov/17474954/) | 2007 | Survey | Paediatr Anaesth | Notes diclofenac is licensed for children over 1 year for juvenile rheumatoid arthritis (UK context) |

---

## US Market Information

The drug has been marketed in the US, and no approved-indication text is available (current status: see the Quick Overview and the table under US Market Information).

<!-- review:begin us-lic-20261106-diclofenac-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US with 16 valid licenses, and no approved-indication text is available. The table lists 5 of them." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-diclofenac-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA074514 | DICLOFENAC SODIUM | ACTAVIS ELIZABETH | Tablet, delayed release; oral | Valid |
| ANDA075185 | DICLOFENAC SODIUM | CARLSBAD | Tablet, delayed release; oral | Valid |
| ANDA075219 | DICLOFENAC POTASSIUM | TEVA | Tablet; oral | Valid |
| ANDA075229 | DICLOFENAC POTASSIUM | RUBICON RESEARCH | Tablet; oral | Valid |
| ANDA075281 | DICLOFENAC SODIUM | AUROBINDO PHARMA USA | Tablet, delayed release; oral | Valid |

Showing 5 of 108 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

---

## Safety Considerations

- **Contraindications / disease cautions (knowledge graph, not label text)**: The knowledge graph links diclofenac with caution or contraindication in:
  - Cardiovascular: hypertension, congestive heart failure, myocardial infarction, stroke and cerebrovascular disease
  - Gastrointestinal: active peptic ulcer disease, inflammatory bowel disease
  - Liver: liver failure, liver disease, drug-induced liver injury
  - Respiratory: asthma
  - Metabolic: diabetes mellitus, diabetic ketoacidosis
  - Blood: blood coagulation disease, anemia, hemoglobinopathy
  - Other: gallbladder disease, substance abuse/dependence, keratitis
- **Drug Interactions**: The interaction check returned 100 entries. The most notable are Moderate-level interactions with:
  - Corticosteroids: hydrocortisone, dexamethasone, betamethasone, budesonide, triamcinolone
  - Aspirin
  - Mesalazine and balsalazide
  - Metformin and sulfonylureas (glimepiride, glipizide, chlorpropamide, acetohexamide)
  - Aprepitant, exenatide, fenfluramine and dexfenfluramine
  - Minor-level interactions with famotidine, ranitidine and cimetidine
- Pediatric use needs monitoring of GI, renal, hepatic and cardiovascular effects.

Please refer to the package insert for official warnings, as label text was not available for this report.

---

## Conclusion and Next Steps

**Decision: Proceed with Guardrails** (for JIA only; the other nine predictions are Hold)

**Rationale:**
- The JIA prediction has a clear mechanistic fit and a body of older pediatric studies on diclofenac. However, these are small and mostly uncontrolled or comparative, with no registered trials and no modern randomized evidence. Evidence is therefore L3, not L1 or L2.
- The remaining predictions, including the highest-scoring one, rest on model scores alone (L5) and should be held.

<!-- review:begin us-lic-20261106-diclofenac-2 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US, with 16 valid licenses." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-diclofenac-2 -->

**To proceed, the following is needed:**
- The FDA package insert warnings and contraindications (a blocking gap for safety screening)
- Mechanism of action data from DrugBank
- Verification of current US availability and a pediatric formulation or dosing route
- A review of the original studies for efficacy and safety versus current standard JIA treatment (other NSAIDs, DMARDs, biologics)
- A pediatric safety monitoring plan covering GI, renal, hepatic and cardiovascular risks

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Removed: "with 16 valid licenses The table lists 5 of them" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 16 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not currently available for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Diclofenac Sodium Delayed Release (diclofenac sodium) prescribing information, Preferred Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=bc99e6af-7050-4653-a681-5b252305a970) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

