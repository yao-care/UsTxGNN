---
layout: default
title: Potassium
parent: High Evidence (L1-L2)
nav_order: 1066
drugbank_id: DB14500
evidence_level: L1
indication_count: 5
monitor_inn: "POTASSIUM"
predicted_indications: ["hypertensive disorder", "pulmonary hypertension owing to lung disease and/or hypoxia", "pulmonary hypertension with unclear multifactorial mechanism", "malignant renovascular hypertension", "malignant hypertensive renal disease"]
last_modified_at: 2026-12-01
description: "Potassium: predicted new indication Hypertensive disorder (evidence level L1). In the US: no FDA-approved application; 5 OTC monograph/unapproved NDC listings"
---

# Potassium
{: .fs-9 }

Evidence Level: **L1** | Predicted Indications: **5** 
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

## Potassium: Hypertensive disorder
{: .text-alpha }

## One-Sentence Summary

Potassium is an essential mineral and electrolyte. The data compiled for this report list no approved original indication for it, and it is marketed in the US.
The TxGNN model predicts it may be effective for **hypertensive disorder**.
This direction is supported by **25 registered clinical trials** (only a few directly test potassium) and **20 publications**, including **2 meta-analyses of randomized trials**.

<!-- review:begin us-lic-20261106-potassium-1 -->

> **Review correction (2026-11-06)**: Originally stated: "The data compiled for this report list no approved original indication for it, and it is marketed in the US with 7 valid licenses." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-potassium-1 -->

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Hypertensive disorder |
| TxGNN Prediction Score | 0.9916 |
| Evidence Level | L1 (per the compiled scoring; see the note below) |
| US Market Status | Marketed (no FDA-approved application; OTC monograph / unapproved listings: 5) |
| Number of FDA Applications | 0 |
| Recommended Decision | Proceed with Guardrails |

**Note on the evidence level:** Most Phase 3 trials retrieved are losartan potassium or other potassium-salt drugs matched by name, so they are not evidence for potassium itself. The directly relevant support comes from meta-analyses of RCTs and a small number of potassium-specific trials. The L1 label should be read cautiously.

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for potassium: "The potassium ion (K + ) is the principal intracellular cation of most body tissues. Potassium ions participate in a number of essential physiological processes including the maintenance of intracellular tonicity; the transmission of nerve impulse; the contraction of cardiac, skeletal and smooth muscle; and the maintenance of normal renal function." ([DailyMed: Potassium Chloride Extended-Release (potassium chloride) prescribing information, Bryant Ranch Prepack](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=8bae6f0f-58ca-490f-a725-8ec4bc6ba514), label version 2026-11-03; accessed 2026-12-01.) Based on the published literature, however, increased potassium intake lowers blood pressure through several mechanisms:
- Natriuresis and reduced sodium retention
- Vasodilation through hyperpolarization of vascular smooth muscle (Kir channels, Na+/K+-ATPase)
- Reduced sympathetic activity
- Improved endothelial function

Two meta-analyses of randomized trials (a dose-response analysis, PMID 32500831, and a systematic review, PMID 23558164) show a consistent blood pressure reduction with higher potassium intake. This gives the prediction a plausible biological basis and human evidence.

Because no original indication is recorded, the link to an existing use cannot be assessed. The product form and dose must also be defined, either dietary or supplement.

<!-- review:begin us-lic-20261106-potassium-2 -->

> **Review correction (2026-11-06)**: Originally stated: "The product form and dose must also be defined, either dietary or supplement, because the US market records are cancelled and mix potassium citrate with unrelated products." Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-potassium-2 -->

**Other predicted indications** have much weaker support and are all rated Hold:
- *Pulmonary hypertension owing to lung disease and/or hypoxia* (0.9905, L4): the literature is basic science on oxygen-sensitive potassium channels, which does not show that potassium supplementation treats the disease.
- *Pulmonary hypertension with unclear multifactorial mechanism* (0.9905, L5): only the model score supports it.
- *Malignant renovascular hypertension* (0.9902, L4): potassium appears in the literature as a biomarker or a consequence (hypokalemia), not as a treatment.
- *Malignant hypertensive renal disease* (0.9902, L5): only the model score supports it, and hyperkalemia risk in renal disease is a safety concern.

---

## Clinical Trial Evidence

Only the trials judged most relevant to potassium itself are listed. Trials of losartan potassium or other potassium-salt drugs, where potassium is only a counter-ion, are excluded because they are not evidence for potassium.

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT00000509](https://clinicaltrials.gov/study/NCT00000509) | Phase 3 | Completed | Not reported | Dietary sodium reduction with and without potassium supplementation for blood pressure control in hypertensive men |
| [NCT03809884](https://clinicaltrials.gov/study/NCT03809884) | Phase 3 | Completed | 7 | Diet vs. supplement to increase potassium intake; very small sample, little efficacy information |
| [NCT02959931](https://clinicaltrials.gov/study/NCT02959931) | N/A | Completed | 33 | Acute vascular effects of a high-potassium meal in hypertensive patients |
| [NCT00949585](https://clinicaltrials.gov/study/NCT00949585) | N/A | Completed | 29 | Two levels of potassium intake in chronic kidney disease; informs blood pressure effect and safety in a high-risk group |
| [NCT00000501](https://clinicaltrials.gov/study/NCT00000501) | Phase 2 | Completed | Not reported | Feasibility of sodium reduction with or without increased potassium intake to prevent hypertension |
| [NCT02697708](https://clinicaltrials.gov/study/NCT02697708) | Phase 1/2 | Unknown | 40 | Potassium sources (supplement, potatoes, French fries) and effects on potassium retention, acid-base balance, and blood pressure |
| [NCT01074918](https://clinicaltrials.gov/study/NCT01074918) | Phase 1/2 | Withdrawn | 0 | Potassium magnesium citrate vs. potassium chloride on blood pressure; never enrolled |

The other registered trials are mostly losartan potassium or similar potassium-salt drugs matched by name, bioequivalence studies, or unrelated hypertension studies, so they are not listed.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [32500831](https://pubmed.ncbi.nlm.nih.gov/32500831/) | 2020 | Meta-analysis of RCTs | J Am Heart Assoc | Dose-response analysis of potassium supplementation and blood pressure in trials lasting 4 weeks or more |
| [23558164](https://pubmed.ncbi.nlm.nih.gov/23558164/) | 2013 | Systematic review and meta-analysis | BMJ | Effect of increased potassium intake on cardiovascular risk factors and disease |
| [28024910](https://pubmed.ncbi.nlm.nih.gov/28024910/) | 2017 | Systematic review and meta-analysis | Int J Cardiol | Effect of potassium supplementation on blood pressure in hypertensive subjects |
| [37772757](https://pubmed.ncbi.nlm.nih.gov/37772757/) | 2024 | Review | Am J Hypertens | State-of-the-art review of potassium and hypertension |
| [10979053](https://pubmed.ncbi.nlm.nih.gov/10979053/) | 2000 | Guideline review | Arch Intern Med | National Council guidelines on potassium replacement in clinical practice |
| [35045721](https://pubmed.ncbi.nlm.nih.gov/35045721/) | 2022 | Clinical study | Hypertension | Potassium-induced natriuresis in 19 hypertensive postmenopausal women, compared with hydrochlorothiazide |
| [41263071](https://pubmed.ncbi.nlm.nih.gov/41263071/) | 2026 | Trial analysis | Hypertension | Consistency of blood pressure response to potassium-enriched salt in the China Salt Substitute Study |
| [39543422](https://pubmed.ncbi.nlm.nih.gov/39543422/) | 2025 | Commentary | Hypertens Res | Potassium considerations when combining antihypertensive drugs |
| [24721891](https://pubmed.ncbi.nlm.nih.gov/24721891/) | 2015 | Review | Clin J Am Soc Nephrol | Regulation of potassium homeostasis |
| [27194424](https://pubmed.ncbi.nlm.nih.gov/27194424/) | 2017 | Review | Pediatr Nephrol | Risks of both low and high serum potassium |

---

## US Market Information

The drug is marketed, and no approved indication text is recorded.

<!-- review:begin us-lic-20261106-potassium-3 -->

> **Review correction (2026-11-06)**: Originally stated: "The drug is marketed, with 7 valid licenses, and no approved indication text is recorded. Some entries are unrelated products (for example, a homeopathic pellet and a clorazepate salt) that match the name only." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-potassium-3 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDC 13411-868 | JBA ATIV ELECTROLYTE ORS LAVENDER LEMONADE | Advanced Pharmaceutical Services, Inc. Dba Affordable… | Powder | NDC listing, no FDA application (unapproved drug other) |
| NDC 13411-848 | JBA Collagen-Electrolyte Mocktail | Advanced Pharmaceutical Services, Inc. Dba Affordable… | Powder | NDC listing, no FDA application (unapproved drug other) |
| NDC 44911-0263 | Trace Mineral Cord | Energique, Inc. | Liquid | NDC listing, no FDA application (unapproved homeopathic) |
| NDC 61657-0526 | Met-Tox | wHITE mANUFACTURING INC DBA MICRO-WEST | Liquid | NDC listing, no FDA application (unapproved homeopathic) |
| NDC 44911-0266 | Pituistat | Energique, Inc. | Liquid | NDC listing, no FDA application (unapproved homeopathic) |

<!-- licenses:end -->

---

## Safety Considerations

Safety data from the package insert are not available in the data compiled for this report, and no drug-interaction or knowledge-graph contraindication records were found. Please refer to the package insert for safety information.

Based on the literature and trial review, the main risk is **hyperkalemia**, with particular caution for:
- Renal impairment
- Concurrent RAAS inhibitors (ACE inhibitors, ARBs) or potassium-sparing diuretics

---

## Conclusion and Next Steps

**Decision: Proceed with Guardrails**

**Rationale:**
For hypertension, two meta-analyses of randomized trials show a consistent blood pressure reduction with higher potassium intake, and the mechanism is plausible. Direct potassium-specific trials are small or old, and safety label data are missing, so progress should be conditional. The other four predicted indications are not supported and should remain on Hold.

<!-- review:begin us-lic-20261106-potassium-4 -->

> **Review correction (2026-11-06)**: Originally stated: "Direct potassium-specific trials are small or old, the market records are cancelled with no recorded indication, and safety label data are missing, so progress should be conditional." Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-potassium-4 -->

**To proceed, the following is needed:**
- Define the product form and dose (dietary vs. supplement)
- Obtain the package insert warnings and contraindications (a blocking data gap)
- Obtain mechanism of action data from DrugBank
- Develop a hyperkalemia monitoring plan, with exclusion or close monitoring of patients with renal impairment or on RAAS inhibitors or potassium-sparing diuretics
- Review the potassium-specific trials for efficacy at defined doses, since many of the registered trials are name matches to potassium-salt drugs

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "with 7 valid licenses" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-06 | Removed: "because the US market records are cancelled and mix potassium citrate with unrelated products" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-06 | Removed: "with 7 valid licenses Some entries are unrelated products (for example, a homeopathic pellet and a clorazepate salt) that match the name onl" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-06 | Removed: "the market records are cancelled with no recorded indication" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | "Currently, detailed mechanism of action data is not available in the drug record" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Potassium Chloride Extended-Release (potassium chloride) prescribing information, Bryant Ranch Prepack](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=8bae6f0f-58ca-490f-a725-8ec4bc6ba514) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

