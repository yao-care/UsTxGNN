---
layout: default
title: Codeine
parent: Model Prediction Only (L5)
nav_order: 546
evidence_level: L5
indication_count: 3
monitor_inn: "CODEINE"
predicted_indications: ["nasal cavity disease", "trigeminal autonomic cephalalgia", "allergic urticaria"]
last_modified_at: 2026-11-20
description: "Codeine: predicted new indication nasal cavity disease (evidence level L5). In the US: 165 FDA applications (27 active), plus 14 OTC monograph/unapproved NDC listings"
---

# Codeine
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **3** 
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

## Codeine: opioid analgesic and antitussive → nasal cavity disease (nasal cavity disease)
{: .text-alpha }

## One-Sentence Summary

Codeine is an opioid medicine that has been marketed in the United States as single-ingredient tablets and as oral solutions combined with guaifenesin (current status: see the Quick Overview and the table under US Market Information).
The TxGNN model predicts it may be relevant to **nasal cavity disease**, but the support is very thin: **no clinical trials** and **1 publication**, a case report that describes an adverse event rather than a benefit.

<!-- review:begin us-lic-20261201m-codeine-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Codeine is an opioid medicine marketed in the United States as single-ingredient tablets and as oral solutions combined with guaifenesin." Changed the present-tense statement that the drug is marketed in the US (review 2026-12-01): FDA application status changes with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201m-codeine-1 -->

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | nasal cavity disease |
| TxGNN Prediction Score | 0.9993 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 27 of 165; OTC monograph / unapproved listings: 14) |
| Number of FDA Applications | 165 (active: 27) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for codeine: "Codeine sulfate is an opioid agonist relatively selective for the mu-opioid receptor, but with a much weaker affinity than morphine. The analgesic properties of codeine have been speculated to come from its conversion to morphine, although the exact mechanism of analgesic action remains unknown." ([DailyMed: codeine sulfate prescribing information, Lannett Company, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5819bdf7-300e-45b8-8f3a-447b53656293), label version 2026-01-16; accessed 2026-11-19.) Codeine is an opioid, and opioids are generally used for pain relief and cough suppression. Nothing in the data shows how this would translate into treating structural or inflammatory disease of the nasal cavity.

The only publication retrieved describes a rhinolith (a stone in the nose) that formed around a hardened mixture of codeine and opium, an "opioma", which was a foreign body. That is an unusual complication, not a therapeutic effect. The very high TxGNN score therefore appears to reflect a model association and not a plausible disease-modifying mechanism. At this point the prediction should be treated as a hypothesis with no supporting evidence.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [17315836](https://pubmed.ncbi.nlm.nih.gov/17315836/) | 2007 | Case report | Ear, Nose & Throat Journal | A 21-year-old man had a unilateral rhinolith formed around an impacted foreign body, which turned out to be a hardened codeine and opium mixture; it was removed under local anesthesia. This is an adverse or incidental event, not evidence of benefit. |

---

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA203046 | CODEINE SULFATE | LANNETT CO INC | Tablet; oral | Valid |
| NDA022402 | CODEINE SULFATE | HIKMA | Tablet; oral | Valid |
| ANDA040419 | ACETAMINOPHEN AND CODEINE PHOSPHATE | SPECGX LLC | Tablet; oral | Valid |
| ANDA040779 | ACETAMINOPHEN AND CODEINE PHOSPHATE | AMNEAL PHARMS NY | Tablet; oral | Valid |
| ANDA087083 | ACETAMINOPHEN AND CODEINE PHOSPHATE | SUN PHARM INDS LTD | Tablet; oral | Valid |

Showing 5 of 179 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

---

## Safety Considerations

- **Disease-related cautions (from relationship data, not label text)**: Codeine has recorded contraindication relations with several conditions, including hypertension, liver failure and liver disease, kidney disease, epilepsy, chronic obstructive pulmonary disease, pancreatitis, gallbladder disease, hypothyroidism, peptic ulcer disease, inflammatory bowel disease, porphyria, thrombocytopenia, psychotic and anxiety disorders, and insomnia. These should be checked against the actual package insert.
- **Drug Interactions**: 100 interactions were found. Major ones include **alvimopan** and **bupropion**. Moderate ones include atropine, cimetidine, dexamethasone, dicyclomine, glycopyrronium, granisetron, hyoscyamine, loperamide, dronabinol and eliglustat. Anticholinergic and other gut-slowing drugs are common among these.

Please refer to the package insert for label warnings and contraindications.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The TxGNN score is very high (0.9993), but no study supports codeine as a treatment for nasal cavity disease. The only publication is a case report of a foreign-body complication, so the evidence level is L5.

**To proceed, the following is needed:**
- A clear mechanistic hypothesis linking codeine to nasal cavity disease, and its mechanism of action data
- Any clinical or observational study that directly examines codeine for this condition
- Package insert warnings and contraindications for safety screening
- A review of opioid-specific risks (dependence, respiratory depression, drug interactions) against any plausible benefit

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: codeine sulfate prescribing information, Lannett Company, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5819bdf7-300e-45b8-8f3a-447b53656293) |
| 2026-12-01 | “Codeine is an opioid medicine marketed in the United States as single-…” → pointer to the Quick Overview / table | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

