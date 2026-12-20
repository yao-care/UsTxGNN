---
layout: default
title: Dasiglucagon
parent: Model Prediction Only (L5)
nav_order: 624
evidence_level: L5
indication_count: 1
drugbank_id: DB00040
monitor_inn: "Glucagon"
predicted_indications: ["irritable bowel syndrome"]
last_modified_at: 2026-12-20
description: "Dasiglucagon: predicted new indication Irritable bowel syndrome (evidence level L5). In the US: 1 FDA application (0 active)"
---

# Dasiglucagon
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

## Dasiglucagon: Irritable bowel syndrome
{: .text-alpha }

## One-Sentence Summary

Dasiglucagon is a glucagon analogue whose approved indication is not recorded in the local data.
The TxGNN model predicts it may be useful for **irritable bowel syndrome**,
with **2 clinical trials** (both on the related compound ROSE-010 or native GLP-1, mostly motility studies) and **20 publications** compiled for this report, none of which are efficacy trials of dasiglucagon in IBS.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Irritable bowel syndrome |
| TxGNN Prediction Score | 0.9924 |
| Evidence Level | L5 |
| US Market Status | Not marketed (licenses canceled: 1 of 1) |
| Authorization Number | 1 (active: 0) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

The mechanistic reasoning below is drawn from trial titles and published literature, not from curated drug data. According to the Mechanism of Action section of the FDA-approved prescribing information for dasiglucagon: "Glucagon increases blood glucose concentration by activating hepatic glucagon receptors, thereby stimulating glycogen breakdown and release of glucose from the liver. Hepatic stores of glycogen are necessary for glucagon to produce an antihypoglycemic effect." ([DailyMed: glucagon prescribing information, Fresenius Kabi USA, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e4be1c0e-0fe6-45a0-9229-5cde98434b84), label version 2020-09-16; accessed 2026-12-20.)

The cited trials study ROSE-010, a GLP-1 receptor agonist, and native GLP-1. GLP-1 receptor activation reduces prandial motor activity in the stomach, duodenum and jejunum and may slow transit. Reviews also describe a role for GLP-1 in gut regulation and in the brain-gut axis. Reduced motility and pain modulation are biologically plausible benefits in IBS, particularly the constipation-predominant form.

The link between dasiglucagon and ROSE-010 is not established in the data compiled here, so the trial evidence applies to dasiglucagon only by inference. The high TxGNN score is a computational prediction and is not clinical evidence.

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT01056107](https://clinicaltrials.gov/study/NCT01056107) | Phase 1/2 | Completed | 52 | ROSE-010 effects on gastric emptying, accommodation and colonic transit in women with constipation-predominant IBS (motor-function study; no symptom efficacy results available) |
| [NCT02731664](https://clinicaltrials.gov/study/NCT02731664) | Phase 1 | Completed | 12 | Native GLP-1 versus ROSE-010 on prandial antro-duodeno-jejunal motility in humans; supports the motility mechanism, with no IBS population confirmed |

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [40134805](https://pubmed.ncbi.nlm.nih.gov/40134805/) | 2025 | Systematic Review | Front Endocrinol | Systematic review and meta-analysis of GLP-1 receptor agonists in IBS; notes GLP-1 and ROSE-010 inhibit motility in IBS patients |
| [38997662](https://pubmed.ncbi.nlm.nih.gov/38997662/) | 2024 | Systematic Review | J Headache Pain | GLP-1 receptor agonists in headache and pain disorders (indirect relevance) |
| [30444291](https://pubmed.ncbi.nlm.nih.gov/30444291/) | 2019 | Review | Exp Physiol | Role of GLP-1-secreting L-cells in IBS pathophysiology |
| [20518750](https://pubmed.ncbi.nlm.nih.gov/20518750/) | 2011 | Review | Acta Physiol | GLP-1 as a gut regulatory compound with a motility-inhibiting effect |
| [25427821](https://pubmed.ncbi.nlm.nih.gov/25427821/) | 2015 | Review | Adv Exp Med Biol | Aerosolized GLP-1 for diabetes and IBS |
| [26765585](https://pubmed.ncbi.nlm.nih.gov/26765585/) | 2016 | Review | Expert Opin Investig Drugs | Investigational drugs for constipation-predominant IBS |
| [40697433](https://pubmed.ncbi.nlm.nih.gov/40697433/) | 2025 | Observational | Ann Gastroenterol | Prescription and discontinuation patterns of GLP-1 receptor agonists in IBS patients |
| [31602785](https://pubmed.ncbi.nlm.nih.gov/31602785/) | 2020 | Preclinical | Neurogastroenterol Motil | Exendin-4 improved gastrointestinal dysfunction in a rat IBS model |
| [23338623](https://pubmed.ncbi.nlm.nih.gov/23338623/) | 2013 | Preclinical | Int J Mol Med | GLP-1 in the pathogenesis of experimental IBS rat models |
| [30023410](https://pubmed.ncbi.nlm.nih.gov/30023410/) | 2018 | Review | Cell Mol Gastroenterol Hepatol | Brain-gut-microbiome axis interactions |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDA214231 | ZEGALOGUE | ZEALAND PHARMA | Solution; subcutaneous | Discontinued in Drugs@FDA |

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
No cited study directly tests dasiglucagon in irritable bowel syndrome. The two trials involve ROSE-010 or native GLP-1 and are small early-phase motility studies. The remaining literature is mostly reviews and animal work. The evidence therefore stays at L5 despite the high model score, and the only US licence is cancelled.

**To proceed, the following is needed:**
- Confirmation that ROSE-010 and dasiglucagon are the same or pharmacologically equivalent compound, or direct IBS data for dasiglucagon
- Mechanism of action data for dasiglucagon
- Package insert warnings and contraindications, which are currently missing
- Controlled trials with symptom endpoints (pain, bowel habit) in IBS patients
- Clarification of the cancelled US licence status and the route or formulation suitable for chronic IBS use

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism-of-action data for dasiglucagon is not available in the data compiled for this report. The mechanistic reasoning below is drawn from trial titles and published literature, not from curated drug data" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: glucagon prescribing information, Fresenius Kabi USA, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e4be1c0e-0fe6-45a0-9229-5cde98434b84) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

