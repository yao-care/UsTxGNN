---
layout: default
title: Valacyclovir
parent: Model Prediction Only (L5)
nav_order: 1505
evidence_level: L5
indication_count: 10
drugbank_id: DB00787
monitor_inn: "Acyclovir"
predicted_indications: ["punctate epithelial keratoconjunctivitis", "common wart", "post-infectious neuralgia", "hepatitis C induced liver cirrhosis", "eosinophilic pustular folliculitis", "sequela of COVID-19", "vulvovaginal candidiasis", "papular urticaria", "disease of orbital region", "epidemic keratoconjunctivitis"]
last_modified_at: 2026-12-20
description: "Valacyclovir: predicted new indication Punctate epithelial keratoconjunctivitis (evidence level L5). In the US: 18 FDA applications (11 active)"
---

# Valacyclovir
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

## Valacyclovir: Punctate epithelial keratoconjunctivitis
{: .text-alpha }

## One-Sentence Summary

Valacyclovir is an oral antiviral prodrug of acyclovir, a nucleoside analogue used against herpesvirus infections.
The TxGNN model predicts it may be effective for **punctate epithelial keratoconjunctivitis**, but the data compiled for this report contain **no clinical trials** and only **2 publications**, neither of which supports valacyclovir use in this condition.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Punctate epithelial keratoconjunctivitis |
| TxGNN Prediction Score | 0.9967 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 11 of 18) |
| Authorization Number | 18 (active: 11) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for valacyclovir: "Acyclovir is a synthetic purine nucleoside analogue with in vitro and in vivo inhibitory activity against herpes simplex virus types 1 (HSV-1), 2 (HSV-2), and varicella-zoster virus (VZV). The inhibitory activity of acyclovir is highly selective due to its affinity for the enzyme thymidine kinase (TK) encoded by HSV and VZV." ([DailyMed: acyclovir prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=499c6a98-0614-4ded-8526-909942bae8a4), label version 2026-06-26; accessed 2026-12-20.) Valacyclovir is known as a prodrug of acyclovir. Acyclovir is activated by viral thymidine kinase and inhibits viral DNA polymerase, which gives it activity against herpesviruses such as HSV and VZV.

An antiviral effect could plausibly matter if punctate epithelial keratoconjunctivitis had a herpesviral cause. However, the common infectious causes of keratoconjunctivitis in the retrieved material are adenoviral and microsporidial, and neither is herpesvirus-driven. The mechanistic link is therefore weak and rests on the model prediction alone, despite the very high score.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [21934222](https://pubmed.ncbi.nlm.nih.gov/21934222/) | 2011 | Case series | Indian J Pathol Microbiol | Describes the characteristics of microsporidial keratoconjunctivitis in an eastern Indian cohort; does not involve valacyclovir |
| [7825685](https://pubmed.ncbi.nlm.nih.gov/7825685/) | 1995 | Clinical observation | Am J Ophthalmol | Drug-induced corneal lipidosis in two AIDS patients treated for opportunistic infections; does not support valacyclovir use |

## US Market Information

Valacyclovir has 11 valid and 7 cancelled single-ingredient US licences (18 in total), all oral tablets. Indication text is not recorded for these licences. Main authorizations:

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA076588 | VALACYCLOVIR HYDROCHLORIDE | SUN PHARM INDS LTD | Tablet; oral | Valid |
| ANDA078518 | VALACYCLOVIR HYDROCHLORIDE | MYLAN PHARMS INC | Tablet; oral | Valid |
| ANDA079012 | VALACYCLOVIR HYDROCHLORIDE | RISING | Tablet; oral | Valid |
| ANDA079137 | VALACYCLOVIR HYDROCHLORIDE | ZYDUS LIFESCIENCES | Tablet; oral | Valid |
| ANDA090216 | VALACYCLOVIR HYDROCHLORIDE | CHARTWELL RX | Tablet; oral | Valid |

Showing 5 of 18 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The TxGNN score is very high, but there are no trials and the two retrieved papers (microsporidial keratoconjunctivitis and corneal lipidosis in AIDS) do not study valacyclovir in this disease. The evidence level is therefore L5, a prediction only.

**To proceed, the following is needed:**
- Clarification of the causative agent (herpesviral versus adenoviral or other) in punctate epithelial keratoconjunctivitis, to establish whether an antiviral mechanism applies
- Studies that directly address valacyclovir or acyclovir in this condition
- Mechanism of action data for valacyclovir
- Package insert warnings and contraindications for a safety review

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: acyclovir prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=499c6a98-0614-4ded-8526-909942bae8a4) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

