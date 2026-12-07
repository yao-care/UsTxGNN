---
layout: default
title: Leflunomide
parent: Model Prediction Only (L5)
nav_order: 842
evidence_level: L5
indication_count: 2
monitor_inn: "LEFLUNOMIDE"
predicted_indications: ["brachydactyly-syndactyly syndrome", "colobomatous microphthalmia-rhizomelic dysplasia syndrome"]
last_modified_at: 2026-12-08
description: "Leflunomide: predicted new indication Brachydactyly-Syndactyly Syndrome (evidence level L5). Approved use: Rheumatoid arthritis"
---

# Leflunomide
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **2** 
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

## Leflunomide: From Rheumatoid Arthritis to Brachydactyly-Syndactyly Syndrome
{: .text-alpha }

## One-Sentence Summary

Leflunomide was originally used to treat rheumatoid arthritis and psoriatic arthritis.
The TxGNN model predicts it may be effective for **Brachydactyly-Syndactyly Syndrome**,
but currently **0 clinical trials** and **0 publications** support this direction, so the prediction rests on the computational model alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Rheumatoid arthritis; psoriatic arthritis |
| Predicted New Indication | Brachydactyly-Syndactyly Syndrome |
| TxGNN Prediction Score | 0.9993 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 9 of 13) |
| Number of FDA Applications | 13 (active: 9) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for leflunomide: "Leflunomide is an isoxazole immunomodulatory agent that inhibits dihydroorotate dehydrogenase (a mitochondrial enzyme involved in de novo pyrimidine synthesis) and has antiproliferative activity. Several in vivo and in vitro experimental models have demonstrated an anti-inflammatory effect." ([DailyMed: Arava (leflunomide) prescribing information, sanofi-aventis U.S. LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=320f63f2-fac3-4aee-aff8-85724e00ef52), label version 2025-06-04; accessed 2026-11-19.) Leflunomide is an immunomodulatory antimetabolite whose efficacy in rheumatoid arthritis and psoriatic arthritis is established. As general background (not drawn from the compiled data), it acts through its active metabolite teriflunomide, which inhibits dihydroorotate dehydrogenase (DHODH) and pyrimidine synthesis.

No mechanistic link between leflunomide and the pathways underlying brachydactyly-syndactyly syndrome, a rare limb malformation disorder, has been established. The high TxGNN score (0.9993) is a computational prediction only and is not corroborated by any clinical or preclinical evidence. DHODH inhibition is also associated with teratogenic risk, which argues for particular caution in developmental disorders. This is general pharmacological background, not a finding from the compiled data.

A second prediction, colobomatous microphthalmia-rhizomelic dysplasia syndrome (score 0.9993), is likewise a rare congenital developmental syndrome with no supporting trials or literature, and the same concerns apply.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

<!-- review:begin us-lic-20261106-leflunomide-1 -->

> **Review correction (2026-11-06)**: Originally stated: "Four additional ANDA authorizations (Bryant Ranch Prepack, KVK-Tech, Alembic, Burel Pharmaceuticals) are also listed as cancelled." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-leflunomide-1 -->

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA077086 | LEFLUNOMIDE | HERITAGE | Tablet; oral | Valid |
| ANDA077087 | LEFLUNOMIDE | FOSUN WANBANG | Tablet; oral | Discontinued in Drugs@FDA |
| ANDA077090 | LEFLUNOMIDE | APOTEX | Tablet; oral | Valid |
| ANDA091369 | LEFLUNOMIDE | ALEMBIC PHARMS LTD | Tablet; oral | Valid |
| ANDA211863 | LEFLUNOMIDE | LUPIN | Tablet; oral | Valid |

Showing 5 of 13 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Contraindication-related conditions (knowledge graph, not label text)**: The knowledge graph links leflunomide to contraindications in the following groups:
  - Liver: liver failure, liver disease, gallbladder disease, chronic hepatitis B and C virus infection
  - Kidney: kidney disease, pyoureter
  - Blood: thrombocytopenia, neutropenia (including congenital forms), agranulocytosis, pancytopenia, anemia, macrocytic anemia
  - Nerve: peripheral neuropathy, peripheral nervous system disease
  - Lung and infection: interstitial lung disease, pneumocystosis, aspergillosis
- **Drug Interactions**: 100 interactions were identified. Major-level examples include:
  - Corticosteroids: hydrocortisone, dexamethasone, betamethasone, budesonide, triamcinolone
  - Antidiabetics: acarbose, pioglitazone
  - Antibiotics: clarithromycin, minocycline
  - Others: bupropion, acetylsalicylic acid, naltrexone, chenodeoxycholic acid, oxandrolone, oxymetholone

  Moderate-level examples include metronidazole, chlorpropamide, and acetohexamide. Minor-level examples include zinc sulfate and zinc acetate.
- **Developmental risk**: Teratogenicity is a general pharmacological concern for this drug class, which is especially relevant for congenital developmental disorders.

Please refer to the package insert for complete warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has only a computational basis (L5), with no clinical trials, literature, or established mechanistic link. Leflunomide's known teratogenic risk and the rare congenital nature of the predicted conditions further weaken the case.

<!-- review:begin us-lic-20261106-leflunomide-2 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US, with 9 valid licenses." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-leflunomide-2 -->

**To proceed, the following is needed:**
- Package insert warnings and contraindications (a blocking gap for safety screening)
- Detailed mechanism of action data
- Preclinical or mechanistic evidence connecting DHODH or pyrimidine synthesis inhibition to limb malformation pathways
- A developmental and teratogenicity risk assessment for the proposed indication
- Route compatibility and similarity-to-original-indication analyses (currently pending)

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "Four additional ANDA authorizations (Bryant Ranch Prepack, KVK-Tech, Alembic, Burel Pharmaceuticals) are also listed as cancelled" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 9 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Arava (leflunomide) prescribing information, sanofi-aventis U.S. LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=320f63f2-fac3-4aee-aff8-85724e00ef52) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

