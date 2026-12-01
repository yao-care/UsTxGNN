---
layout: default
title: Flurbiprofen
parent: Model Prediction Only (L5)
nav_order: 728
evidence_level: L5
indication_count: 8
last_modified_at: 2026-11-24
monitor_inn: "FLURBIPROFEN"
predicted_indications: ["acromesomelic dysplasia, Hunter-Thompson type", "brachydactyly-syndactyly syndrome", "colobomatous microphthalmia-rhizomelic dysplasia syndrome", "brachyolmia-amelogenesis imperfecta syndrome", "myosclerosis", "brachyolmia", "pseudoachondroplasia", "hypermobility of coccyx"]
description: "Flurbiprofen: predicted new indication Acromesomelic dysplasia, Hunter-Thompson type (evidence level L5). In the US: 11 FDA applications (2 active), plus 1 OTC monograph/unapproved NDC listing"
---

# Flurbiprofen
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **8** 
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

## Flurbiprofen: Acromesomelic dysplasia, Hunter-Thompson type
{: .text-alpha }

## One-Sentence Summary

Flurbiprofen is a nonsteroidal anti-inflammatory drug (NSAID) that has been on the US market in several forms (current status: see the Quick Overview and the table under US Market Information).
The TxGNN model predicts it may be relevant to **acromesomelic dysplasia, Hunter-Thompson type**, with a score of 0.9999.
There are currently **no clinical trials and no publications** supporting this prediction, so it rests on model output alone.

<!-- review:begin us-lic-20261201m-flurbiprofen-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Flurbiprofen is a nonsteroidal anti-inflammatory drug (NSAID) that is on the US market in several forms." Changed the present-tense statement that the drug is marketed in the US (review 2026-12-01): FDA application status changes with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201m-flurbiprofen-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Acromesomelic dysplasia, Hunter-Thompson type |
| TxGNN Prediction Score | 0.9999 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 2 of 11; OTC monograph / unapproved listings: 1) |
| Number of FDA Applications | 11 (active: 2) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for flurbiprofen: "Flurbiprofen has analgesic, anti-inflammatory, and antipyretic properties. The mechanism of action of flurbiprofen, like that of other NSAIDs, is not completely understood but involves inhibition of cyclooxygenase (COX-1 and COX-2)." ([DailyMed: Lurbiro (flurbiprofen) prescribing information, IPG Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=7ebf7427-eaae-4035-a6b2-0ea6381e8763), label version 2026-10-05; accessed 2026-11-19.) Flurbiprofen belongs to the NSAID class, which generally acts by inhibiting cyclooxygenase (COX) enzymes and reducing prostaglandin-mediated inflammation and pain.

Acromesomelic dysplasia, Hunter-Thompson type is a rare genetic skeletal disorder linked to the CDMP1/GDF5 growth-factor pathway. It is a developmental defect of bone growth, not a COX-driven inflammatory condition. No plausible pharmacological link between COX inhibition and this pathway was identified. The very high score probably reflects the model's association of the drug with skeletal and joint-related features, not a demonstrated mechanism. At most, an NSAID might relieve secondary joint pain, and no data support even that.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

<!-- review:begin us-lic-20261105-flurbiprofen-1 -->

> **Review correction (2026-11-05)**: Originally stated: "All 3 licences listed are currently valid." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-05). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261105-flurbiprofen-1 -->

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA074431 | FLURBIPROFEN | GENUS | Tablet; oral | Valid |
| ANDA074447 | FLURBIPROFEN SODIUM | BAUSCH AND LOMB | Solution/drops; ophthalmic | Valid |
| ANDA074358 | FLURBIPROFEN | NATCO PHARMA | Tablet; oral | Discontinued in Drugs@FDA |
| ANDA074405 | FLURBIPROFEN | TEVA | Tablet; oral | Discontinued in Drugs@FDA |
| ANDA074411 | FLURBIPROFEN | IVAX SUB TEVA PHARMS | Tablet; oral | Discontinued in Drugs@FDA |

Showing 5 of 12 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Drug Interactions**: Moderate-level interactions were reported with acetylsalicylic acid, corticosteroids (hydrocortisone, dexamethasone, betamethasone, budesonide, triamcinolone), metformin, glimepiride, chlorpropamide, mesalazine, balsalazide, aprepitant, and several bowel-preparation or potassium products. Minor interactions were reported with famotidine, cimetidine, and linaclotide. The interaction screen returned 100 entries in total; only a sample is shown here.

Package insert warnings and contraindications were not available in the data compiled for this report. Please refer to the package insert for full safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no supporting trials or publications, and there is no plausible mechanistic link between COX inhibition and a genetic skeletal developmental disorder. The evidence level is L5.

**To proceed, the following is needed:**
- Any preclinical or clinical evidence that directly studies flurbiprofen in this disease
- A mechanistic rationale connecting the GDF5/CDMP1 pathway to the drug's pharmacology
- Mechanism-of-action data for flurbiprofen
- The FDA package insert warnings and contraindications, to complete the safety review

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-05 | Removed: "All 3 licences listed are currently valid" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism-of-action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Lurbiro (flurbiprofen) prescribing information, IPG Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=7ebf7427-eaae-4035-a6b2-0ea6381e8763) |
| 2026-12-01 | “Flurbiprofen is a nonsteroidal anti-inflammatory drug (NSAID) that is …” → pointer to the Quick Overview / table | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

