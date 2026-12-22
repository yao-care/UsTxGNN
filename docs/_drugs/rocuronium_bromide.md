---
layout: default
title: Rocuronium Bromide
parent: Model Prediction Only (L5)
nav_order: 1182
evidence_level: L5
indication_count: 9
drugbank_id: DB00728
monitor_inn: "Rocuronium"
predicted_indications: ["migraine disorder", "migraine with brainstem aura", "cauda equina syndrome", "atrophoderma vermiculata", "ulerythema ophryogenesis", "obsolete neurogenic bladder (disease)", "irritable bowel syndrome", "sciatic neuropathy", "headache disorder"]
last_modified_at: 2026-12-19
description: "Rocuronium Bromide: predicted new indication Migraine disorder (evidence level L5). In the US: 25 FDA applications (20 active)"
---

# Rocuronium Bromide
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **9** 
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

## Rocuronium Bromide: Migraine disorder
{: .text-alpha }

## One-Sentence Summary

Rocuronium bromide is a non-depolarizing neuromuscular blocking agent given by injection in anesthesia care.
The TxGNN model predicts it may be relevant to **migraine disorder**, but the support is very thin: **1 registered clinical trial** (a general pediatric pharmacokinetics study that does not test migraine efficacy) and **no publications** directly on this disease.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Migraine disorder |
| TxGNN Prediction Score | 0.9990 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 20 of 25) |
| Number of FDA Applications | 25 (active: 20) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for rocuronium bromide: "Rocuronium bromide is a nondepolarizing neuromuscular blocking agent with a rapid to intermediate onset depending on dose and intermediate duration. It acts by competing for cholinergic receptors at the motor end-plate. This action is antagonized by acetylcholinesterase inhibitors, such as neostigmine and edrophonium." ([DailyMed: rocuronium bromide prescribing information, Hospira, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=309aeb1b-8022-4df7-8194-ae6529e3395c), label version 2026-12-04; accessed 2026-12-19.) Based on general pharmacology, rocuronium is a competitive antagonist at nicotinic acetylcholine receptors at the motor endplate, producing skeletal muscle relaxation.

No established mechanism links this action to migraine, which is driven by CGRP signalling, trigeminovascular activation and cortical spreading depression. At most, one could speculate that relaxing pericranial muscles might matter, but this is not a recognized migraine mechanism. The high TxGNN score is a network-based computational prediction and is not backed by mechanistic or clinical evidence. On this basis the prediction should be treated as a hypothesis only.

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT01431326](https://clinicaltrials.gov/study/NCT01431326) | N/A | Completed | 3520 | Pharmacokinetics of understudied drugs given to children as standard of care. It has no migraine efficacy endpoint, and the link to migraine is incidental. |

## Literature Evidence

Currently no related literature available for migraine disorder.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA078519 | ROCURONIUM BROMIDE | HOSPIRA | Injectable; injection | Valid |
| ANDA078651 | ROCURONIUM BROMIDE | FRESENIUS KABI USA | Injectable; injection | Valid |
| ANDA079195 | ROCURONIUM BROMIDE | SANDOZ | Injectable; injection | Valid |
| ANDA079199 | ROCURONIUM BROMIDE | MYLAN INSTITUTIONAL | Injectable; injection | Valid |
| ANDA091115 | ROCURONIUM BROMIDE | TAMARANG | Injectable; injection | Valid |

Showing 5 of 25 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

Of 25 licences on record, 20 are valid and 5 are cancelled.

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a computational score. No cited trial or publication directly studies rocuronium in migraine, and there is no plausible mechanistic link, so the evidence level is L5.

**To proceed, the following is needed:**
- Mechanism-of-action data and a documented rationale connecting neuromuscular blockade to migraine
- Package insert warnings and contraindications, which are currently missing and block safety screening
- Any direct preclinical or clinical study of rocuronium in migraine; without one, the prediction should not advance

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-19 | "Detailed mechanism-of-action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: rocuronium bromide prescribing information, Hospira, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=309aeb1b-8022-4df7-8194-ae6529e3395c) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

