---
layout: default
title: Lorazepam
parent: Model Prediction Only (L5)
nav_order: 870
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-24
monitor_inn: "LORAZEPAM"
predicted_indications: ["trigeminal nerve neoplasm"]
description: "Lorazepam: predicted new indication Trigeminal nerve neoplasm (evidence level L5). In the US: 73 FDA applications (21 active)"
---

# Lorazepam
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

## Lorazepam: Trigeminal nerve neoplasm
{: .text-alpha }

## One-Sentence Summary

Lorazepam is a benzodiazepine, originally used for anxiety disorders and seizure conditions such as status epilepticus.
The TxGNN model predicts it may be effective for **trigeminal nerve neoplasm** (top-ranked prediction), but there are **0 clinical trials** and **0 publications** supporting this direction, so it rests on the model score alone.
Among the other predictions, **insomnia** has the most supporting literature (17 publications, including older clinical studies of lorazepam as a hypnotic), though this is closer to an already-recognized use than a novel repurposing.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Trigeminal nerve neoplasm |
| TxGNN Prediction Score | 0.9987 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 21 of 73) |
| Number of FDA Applications | 73 (active: 21) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for lorazepam: "Lorazepam exerts its effect for the treatment of anxiety disorders through binding to the benzodiazepine site of the gamma-aminobutyric acid-A (GABA A ) receptors in the brain and enhances GABA-mediated synaptic inhibition." ([DailyMed: Loreev Xr (lorazepam) prescribing information, Almatica Pharma LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=227734c1-bf01-9607-73ea-5a1f38a89bd9), label version 2025-10-08; accessed 2026-11-19.) Lorazepam is generally known as a positive allosteric modulator of the GABA-A receptor, which gives it anxiolytic, sedative and anticonvulsant effects. These effects are established in anxiety and seizure emergencies.

For trigeminal nerve neoplasm, the data supports **no mechanistic link**. Lorazepam has no known antineoplastic activity. Any realistic use would be symptom control (for example anxiety or seizures in a patient with a tumor), not treating the tumor itself. The very high model score (0.9987) is not backed by any trial or publication. It comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

Several lower-ranked predictions are mostly extensions of lorazepam's known anticonvulsant role:

- **Insomnia (rank 2, L3):** GABA-A enhancement produces sedative-hypnotic effects, which is biologically plausible. However, benzodiazepine concerns (dependence, tolerance, cognitive effects, falls) argue against long-term use.
- **Reflex seizure types (ranks 3-9):** Reading, thinking, orgasm-induced, audiogenic, startle, eating and micturition-induced seizures. Support is indirect: general seizure reviews, animal withdrawal studies, and a few case-type reports. Most of this likely reflects a generic seizure-treatment association rather than a distinct repurposing signal.
- **Acute encephalopathy with biphasic seizures (rank 10):** Model score only.

---

## Clinical Trial Evidence

Currently no related clinical trials registered for trigeminal nerve neoplasm. No registered trials were found for any of the other top-10 predicted indications either.

---

## Literature Evidence

Currently no related literature available for trigeminal nerve neoplasm.

For reference, the most relevant literature for the next-ranked prediction, **insomnia**, is shown below. It supports a hypnotic use, not the top-ranked prediction.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [3280615](https://pubmed.ncbi.nlm.nih.gov/3280615/) | 1988 | Comparative clinical study | J Clin Pharmacol | Double-blind crossover in 8 chronic insomniacs: 2 mg lorazepam performed better than 30 mg flurazepam on most sleep parameters |
| [10220122](https://pubmed.ncbi.nlm.nih.gov/10220122/) | 1999 | Clinical study | Int Clin Psychopharmacol | Tested lorazepam 0.5 mg TID (24-hour) versus 1.5 mg at bedtime in primary insomnia |
| [36692463](https://pubmed.ncbi.nlm.nih.gov/36692463/) | 2023 | Meta-analysis | Acta Pharm | Reviewed tranquilizer use, doses and adverse effects in elderly patients with chronic non-communicable diseases |
| [30625122](https://pubmed.ncbi.nlm.nih.gov/30625122/) | 2018 | Review | Med Lett Drugs Ther | Overview of drugs for chronic insomnia |
| [25453732](https://pubmed.ncbi.nlm.nih.gov/25453732/) | 2014 | Observational | Clin Ther | Benzodiazepine and sedative-hypnotic use among older seriously ill veterans, in the context of Choosing Wisely cautions |

---

## US Market Information

The drug has been marketed in the US (current status: see the Quick Overview and the table under US Market Information). Approved-indication text is not available in the records.

<!-- review:begin us-lic-20261106-lorazepam-2 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US, with seven valid authorizations." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-lorazepam-2 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA071141 | LORAZEPAM | SANDOZ | Tablet; oral | Valid |
| ANDA071404 | LORAZEPAM | SANDOZ | Tablet; oral | Valid |
| ANDA072755 | LORAZEPAM INTENSOL | HIKMA | Concentrate; oral | Valid |
| ANDA072926 | LORAZEPAM | WATSON LABS | Tablet; oral | Valid |
| ANDA072927 | LORAZEPAM | WATSON LABS | Tablet; oral | Valid |

Showing 5 of 73 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

---

## Safety Considerations

No package-insert warnings or contraindications were available in the data compiled for this report. Please refer to the package insert for label safety information.

<!-- review:begin us-lic-20261106-lorazepam-1 -->

> **Review correction (2026-11-06)**: Originally stated: "Two further cancelled ANDAs (ANDA203572, Preferred Pharmaceuticals; ANDA076045, PD-Rx) are not shown." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-lorazepam-1 -->

The following comes from the knowledge graph and is not label text.

- **Disease contraindications (knowledge graph):** liver failure, liver disease, hepatic encephalopathy/coma, kidney disease, gallbladder disease, porphyria (inherited porphyria, porphyrin metabolism disease), angle-closure and open-angle glaucoma, respiratory failure, sleep apnea (obstructive sleep apnea, congenital central hypoventilation syndrome), substance-related disorder/substance abuse and dependence, and several psychiatric conditions (neurotic disorder, dysthymic disorder, anxiety disorder).
- **Drug interactions:** 100 interactions were found in total. Notable ones:
  - **Major:** Morphine, liposomal morphine (additive CNS and respiratory depression is the expected concern).
  - **Moderate:** Bupropion, dronabinol, nabilone, metoclopramide, opium, sibutramine, teduglutide.
  - **Minor:** Antacids (aluminum hydroxide, calcium carbonate, magaldrate, magnesium carbonate, magnesium hydroxide, magnesium oxide).
  - Only the first 20 entries were returned in detail.
- **Class concerns noted in the literature:** dependence, tolerance, cognitive effects and falls, especially in older adults; propylene glycol toxicity has been reported with intravenous lorazepam infusion.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The top prediction, trigeminal nerve neoplasm, has a very high model score but no trials, no literature and no plausible antitumor mechanism for lorazepam, so the evidence level is L5. Label safety data is missing.

<!-- review:begin us-lic-20261106-lorazepam-3 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US with seven valid authorizations, and label safety data is missing." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-lorazepam-3 -->

**To proceed, the following is needed:**
- Package-insert warnings and contraindications (a blocking gap for safety screening)
- Mechanism-of-action data from DrugBank
- Any preclinical or clinical evidence of a tumour-related effect (none exists in the current data); without it, the prediction should be de-prioritised
- If a different direction is of interest, treat insomnia (L3) as a separate research question. It is already a recognized sedative-hypnotic use, so it is better framed as an existing use than a novel repurposing, and it requires weighing dependence and fall risk.
- Clarification of which US authorizations are valid, and whether any route or formulation is available for a new indication

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "Two further cancelled ANDAs (ANDA203572, Preferred Pharmaceuticals; ANDA076045, PD-Rx) are not shown" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with seven valid authorizations" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with seven valid authorizations" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism-of-action data was not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Loreev Xr (lorazepam) prescribing information, Almatica Pharma LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=227734c1-bf01-9607-73ea-5a1f38a89bd9) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

