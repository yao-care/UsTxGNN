---
layout: default
title: Citric Acid Monohydrate
parent: Model Prediction Only (L5)
nav_order: 540
evidence_level: L5
indication_count: 8
drugbank_id: DB04272
monitor_inn: "Citric acid"
predicted_indications: ["stomach disease", "pharyngitis", "acute laryngopharyngitis", "postgastrectomy syndrome", "nasal cavity disease", "papillary conjunctivitis", "blepharoconjunctivitis", "rhinitis"]
last_modified_at: 2026-12-19
description: "Citric Acid Monohydrate: predicted new indication Stomach disease (evidence level L5). In the US: 8 FDA applications (5 active), plus 153 OTC monograph/unapproved NDC listings"
---

# Citric Acid Monohydrate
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

## Citric Acid Monohydrate: Stomach disease
{: .text-alpha }

## One-Sentence Summary

Citric acid monohydrate is a widely used acidulant and chelating compound that appears in many marketed products in the United States, mostly as part of combination formulations.
The TxGNN model predicts it may be relevant for **stomach disease**, but **no clinical trials** and only **incidental publications** are available, none of which show a therapeutic effect.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Stomach disease |
| TxGNN Prediction Score | 0.9974 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 5 of 8; OTC monograph / unapproved listings: 153) |
| Number of FDA Applications | 8 (active: 5) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for sodium picosulfate, magnesium oxide, and anhydrous citric acid (a combination product containing citric acid monohydrate): "Magnesium oxide and citric acid react to create magnesium citrate in solution, which is an osmotic agent that causes water to be retained within the gastrointestinal tract." ([DailyMed: Clenpiq (sodium picosulfate, magnesium oxide, and anhydrous citric acid) prescribing information, Ferring Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e95fff66-4ec0-4001-a727-33e66a5ec7d5), label version 2026-04-15; accessed 2026-12-19.) Citric acid could plausibly alter gastric pH or act as an acidulant, but this is speculative. It could also worsen acid-related conditions such as reflux or ulcer.

The retrieved literature is largely incidental. It covers gastric cancer biology (cuproptosis, metabolomics), *Helicobacter pylori* physiology, breath-test methods in which citric acid is part of a test meal, and formulation work where citric acid or pH modifiers act as excipients. None of it shows that citric acid treats a stomach condition. The high TxGNN score is a model output only and is not backed by clinical data.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

None of the retrieved publications directly studies citric acid as a treatment for stomach disease. The most relevant ones are listed below.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [39539553](https://pubmed.ncbi.nlm.nih.gov/39539553/) | 2024 | Review | Frontiers in immunology | Role of copper-dependent cell death (cuproptosis) in gastric cancer; not a citric acid study |
| [9889978](https://pubmed.ncbi.nlm.nih.gov/9889978/) | 1998 | Review | Advances in microbial physiology | Physiology and metabolism of the gastric pathogen *H. pylori* |
| [2072799](https://pubmed.ncbi.nlm.nih.gov/2072799/) | 1991 | Review | Medical Clinics of North America | Diet in peptic ulcer disease; no restrictive diet needed |
| [26088916](https://pubmed.ncbi.nlm.nih.gov/26088916/) | 2015 | Observational | Applied Biochemistry and Biotechnology | Metabolomic profiling in gastric cancer |
| [28416775](https://pubmed.ncbi.nlm.nih.gov/28416775/) | 2017 | Observational | Journal of Breath Research | Volatile compounds in gastrointestinal stromal tumour xenografts |
| [33292963](https://pubmed.ncbi.nlm.nih.gov/33292963/) | 2020 | Preclinical | Food Research International | Blueberry extracts protect against ethanol-induced gastric ulcer in rats |
| [29607517](https://pubmed.ncbi.nlm.nih.gov/29607517/) | 2018 | Preclinical | Biopharmaceutics & Drug Disposition | Carvedilol solid dispersions with pH modifiers under low stomach acid |
| [31505905](https://pubmed.ncbi.nlm.nih.gov/31505905/) | 2019 | Editorial | Gut and Liver | Citric acid meal and accuracy of the 13C-urea breath test |
| [31204406](https://pubmed.ncbi.nlm.nih.gov/31204406/) | 2019 | Diagnostic study | J Gastrointestin Liver Dis | Short versus standard sampling time for 13C-urea breath test in *H. pylori* detection |
| [8864680](https://pubmed.ncbi.nlm.nih.gov/8864680/) | 1996 | Clinical | Eur J Gastroenterol Hepatol | Effect of omeprazole on *H. pylori* urease activity |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDA021314 | IDKIT:HP | MERIDIAN BIOSCIENCE | For solution, tablet, for solution; oral | Valid |
| ANDA212789 | SODIUM PICOSULFATE, MAGNESIUM OXIDE AND ANHYDROUS CITRIC ACID | HETERO LABS LTD V | For solution; oral | Valid |
| NDA019481 | RENACIDIN | UNITED GUARDIAN | Solution; irrigation | Valid |
| NDA208352 | PHEXX | EVOFEM INC | Gel; vaginal | Valid |
| NDA209589 | CLENPIQ | FERRING PHARMS INC | Solution; oral | Valid |

Showing 5 of 161 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

These are combination products, so they do not describe how the single-ingredient drug is approved. The licence list covers 8 records, 5 of them currently valid.

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a model score alone. No clinical trial or publication directly studies citric acid for stomach disease, and the retrieved literature is incidental. Acidifying effects could be harmful in acid-related stomach conditions.

**To proceed, the following is needed:**
- Mechanism of action data (for example from DrugBank)
- Package insert warnings and contraindications
- Preclinical or clinical studies that directly test citric acid in a defined stomach condition
- Review of the safety of acid exposure in patients with reflux or ulcer

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Clenpiq (sodium picosulfate, magnesium oxide, and anhydrous citric acid) prescribing information, Ferring Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e95fff66-4ec0-4001-a727-33e66a5ec7d5) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

