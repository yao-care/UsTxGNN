---
layout: default
title: Midazolam
parent: Moderate Evidence (L3-L4)
nav_order: 926
evidence_level: L3
indication_count: 1
monitor_inn: "MIDAZOLAM"
predicted_indications: ["insomnia (disease)"]
last_modified_at: 2026-11-24
description: "Midazolam: predicted new indication Insomnia (disease) (evidence level L3). In the US: 46 FDA applications (23 active)"
---

# Midazolam
{: .fs-9 }

Evidence Level: **L3** | Predicted Indications: **1** 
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

## Midazolam: Insomnia (disease)
{: .text-alpha }

## One-Sentence Summary

Midazolam is a short-acting benzodiazepine, originally used for anxiety (and sedation).
The TxGNN model predicts it may be effective for **Insomnia**,
with **2 clinical trials** (both only indirectly related) and **10 publications** (including several older studies of oral midazolam as a hypnotic) currently supporting this direction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Insomnia (disease) |
| TxGNN Prediction Score | 0.9974 |
| Evidence Level | L3 |
| US Market Status | Marketed (active FDA-approved applications: 23 of 46) |
| Number of FDA Applications | 46 (active: 23) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for midazolam: "Midazolam is a short-acting benzodiazepine central nervous system (CNS) depressant." ([DailyMed: Midazolam In Sodium Chloride (midazolam) prescribing information, WG Critical Care, LLC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f051776f-94c5-4e34-80ed-f45b9c36881e), label version 2025-07-31; accessed 2026-11-19.) Based on general pharmacology, midazolam is a benzodiazepine that enhances GABA-A receptor signaling (positive allosteric modulation), producing sedative-hypnotic and anxiolytic effects. This mechanism is not drawn from the supplied data.

Anxiety and insomnia often co-occur and share a pathway: dampening central nervous system hyperarousal through GABA-A modulation. This makes the prediction mechanistically coherent. The very high TxGNN score supports biological plausibility, but it is a model prediction only.

The indication is not entirely new. Oral midazolam was studied as a hypnotic in the 1980s–1990s, including in chronic insomnia patients. However, that evidence is old and has not been revisited against current standards. Midazolam's very short half-life may also limit its usefulness for sleep maintenance.

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT02142595](https://clinicaltrials.gov/study/NCT02142595) | Phase 4 | Completed | 111 | Compared postoperative sleep quality after sedation with dexmedetomidine vs midazolam in prostate resection patients under spinal anesthesia. Midazolam was a comparator in surgical patients, not chronic insomnia, so this is indirect evidence. |
| [NCT00886314](https://clinicaltrials.gov/study/NCT00886314) | N/A | Unknown | 80 | Clown doctors vs sedative premedication for preoperative anxiety in children. Not relevant to insomnia. |

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [2121802](https://pubmed.ncbi.nlm.nih.gov/2121802/) | 1990 | RCT | J Clin Psychopharmacol | Randomized double-blind multicenter study of flurazepam vs midazolam over 14 days in chronic insomniacs, examining sleep, performance, mood and plasma levels. |
| [2229461](https://pubmed.ncbi.nlm.nih.gov/2229461/) | 1990 | RCT | J Clin Psychopharmacol | Executive summary of the same multicenter 14-day flurazepam vs midazolam study in chronic insomnia. |
| [6120704](https://pubmed.ncbi.nlm.nih.gov/6120704/) | 1981 | Dose-finding trial | Arzneimittel-Forschung | Oral midazolam 10–30 mg in 75 hospitalized patients with mild-to-moderate secondary insomnia; established an optimal dose range. |
| [6138072](https://pubmed.ncbi.nlm.nih.gov/6138072/) | 1983 | Clinical trial | Br J Clin Pharmacol | Double-blind comparison of midazolam 15 mg vs Vesparax in 30 women with insomnia secondary to neuromuscular disease. Both were effective hypnotics, and midazolam was better tolerated without hangover effects. |
| [2883820](https://pubmed.ncbi.nlm.nih.gov/2883820/) | 1986 | Review | Acta Psychiatr Scand Suppl | Review of hypnotic use and the need for a variety of benzodiazepine hypnotics with different pharmacokinetic profiles. |
| [17988972](https://pubmed.ncbi.nlm.nih.gov/17988972/) | 2007 | Review | Orvosi Hetilap | Review of insomnia and cerebral hypoperfusion; general background, not midazolam-specific. |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA075154 | MIDAZOLAM HYDROCHLORIDE | FRESENIUS KABI USA | Injectable; injection | Valid |
| ANDA075243 | MIDAZOLAM HYDROCHLORIDE | HIKMA | Injectable; injection | Valid |
| ANDA075247 | MIDAZOLAM HYDROCHLORIDE | HIKMA | Injectable; injection | Valid |
| ANDA075293 | MIDAZOLAM HYDROCHLORIDE | HOSPIRA | Injectable; injection | Valid |
| ANDA075324 | MIDAZOLAM HYDROCHLORIDE | HIKMA | Injectable; injection | Valid |

Showing 5 of 46 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Disease-related cautions (from knowledge graph, not label text)**: Contraindication links are recorded for chronic obstructive pulmonary disease, liver cirrhosis, angle-closure glaucoma, and chronic kidney disease / end-stage renal failure.
- **Drug Interactions**: 100 interactions were identified. Moderate-level examples include ranitidine, bupropion, aprepitant, morphine, omeprazole, cimetidine, clarithromycin, metoclopramide, miconazole, and clotrimazole. Minor-level examples include dexamethasone, betamethasone, magnesium oxide, aluminum hydroxide, and calcium carbonate. Midazolam is metabolized mainly via CYP3A4, so CYP3A4 inhibitors deserve particular attention.
- **General benzodiazepine risks**: Tolerance, dependence, and next-day impairment are important considerations for a hypnotic use.

Please refer to the package insert for full warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The only direct evidence for midazolam as a hypnotic consists of older studies (1981–1990), and the registered trials are only indirectly related. Label-based safety data are not available. This is best treated as a research question rather than a candidate ready to advance.

<!-- review:begin us-lic-20261106-midazolam-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Midazolam is marketed in the US with 12 valid licenses, and label-based safety data are not available." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-midazolam-1 -->

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (a blocking gap for safety screening)
- Detailed mechanism of action data
- Re-evaluation of the older hypnotic studies against current standards, and comparison with currently used hypnotics
- Assessment of whether midazolam's short half-life supports sleep maintenance
- Clarification of route and formulation compatibility (oral vs injectable) and of the regulatory path, given the cancelled US licenses
- A dependence, tolerance, and next-day impairment risk plan, with a CYP3A4 interaction management plan

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Removed: "with 12 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Midazolam In Sodium Chloride (midazolam) prescribing information, WG Critical Care, LLC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f051776f-94c5-4e34-80ed-f45b9c36881e) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

