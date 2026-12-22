---
layout: default
title: Hydroxyzine
parent: Model Prediction Only (L5)
nav_order: 782
drugbank_id: DB00557
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-24
monitor_inn: "HYDROXYZINE"
predicted_indications: ["rosacea conjunctivitis"]
description: "Hydroxyzine: predicted new indication Rosacea conjunctivitis (evidence level L5). In the US: 151 FDA applications (35 active)"
---

# Hydroxyzine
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

## Hydroxyzine: Rosacea conjunctivitis
{: .text-alpha }

## One-Sentence Summary

Hydroxyzine is a first-generation antihistamine, originally used for allergic conditions such as atopic dermatitis, allergic rhinitis, allergic conjunctivitis, urticaria and angioedema.
Most of the publications concern cetirizine (hydroxyzine's active metabolite) and other antihistamines, so the support is indirect.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Rosacea conjunctivitis |
| TxGNN Prediction Score | 0.9970 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 35 of 151) |
| Number of FDA Applications | 151 (active: 35) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the FDA-approved prescribing information for hydroxyzine: "Hydroxyzine is not a cortical depressant, but its action may be due to a suppression of activity in certain key regions of the subcortical area of the central nervous system. Primary skeletal muscle relaxation has been demonstrated experimentally." ([DailyMed: hydroxyzine hydrochloride prescribing information, PD-Rx Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=1a3e389f-391d-4f37-9e34-ce3c6f5fe8c1), label version 2026-11-12; accessed 2026-11-19.) From the known pharmacology, hydroxyzine is a first-generation histamine H1-receptor inverse agonist, and cetirizine is its active metabolite.

In allergic urticaria, histamine released from mast cells drives the wheal-and-flare reaction, so H1 blockade is mechanistically well supported. Urticaria and angioedema are already among hydroxyzine's recorded indications. This prediction is therefore close to an existing use rather than a true repurposing.

The retrieved literature mostly covers cetirizine and other second-generation antihistamines, which supports the mechanism only indirectly. No hydroxyzine-specific trial data are available for allergic urticaria. Current guidance also favors newer-generation antihistamines because of hydroxyzine's sedative and anticholinergic burden.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

The table lists the most relevant publications, with reviews prioritized. None is a randomized trial of hydroxyzine for allergic urticaria.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [14680442](https://pubmed.ncbi.nlm.nih.gov/14680442/) | 2004 | Review | Expert Opin Pharmacother | Cetirizine, a hydroxyzine metabolite, is a selective peripheral H1 antagonist with documented antihistaminic activity |
| [16278258](https://pubmed.ncbi.nlm.nih.gov/16278258/) | 2005 | Review | Ann Pharmacother | Efficacy and safety of first- and newer-generation antihistamines in allergic rhinitis and chronic idiopathic urticaria |
| [31582993](https://pubmed.ncbi.nlm.nih.gov/31582993/) | 2019 | Review | Allergy Asthma Clin Immunol | Position statement: newer antihistamines are safer than first-generation ones (including hydroxyzine) and should be first-line for rhinitis and urticaria |
| [10582734](https://pubmed.ncbi.nlm.nih.gov/10582734/) | 1999 | Review | Ann Allergy Asthma Immunol | Summary of cetirizine use, efficacy and safety in dermatologic disorders |
| [1981354](https://pubmed.ncbi.nlm.nih.gov/1981354/) | 1990 | Review | Drugs | Cetirizine, the carboxylated metabolite of hydroxyzine, is a potent H1 antagonist lacking CNS depressant effects at 10 mg/day |
| [28913986](https://pubmed.ncbi.nlm.nih.gov/28913986/) | 2017 | Article | Allergy Asthma Immunol Res | Chronic spontaneous urticaria treatment begins with antihistamines; hydroxyzine was used similarly in the past |
| [7510611](https://pubmed.ncbi.nlm.nih.gov/7510611/) | 1993 | Review | Drugs | Cetirizine is effective and well tolerated in allergic rhinitis and chronic idiopathic urticaria |
| [32127782](https://pubmed.ncbi.nlm.nih.gov/32127782/) | 2020 | Review | Clin Mol Allergy | Update on cetirizine use in children, derived from hydroxyzine metabolism |
| [7528133](https://pubmed.ncbi.nlm.nih.gov/7528133/) | 1994 | Review | Drugs | Loratadine was as effective as several antihistamines, including hydroxyzine, in comparative studies |
| [11034010](https://pubmed.ncbi.nlm.nih.gov/11034010/) | 2000 | Case report | J Clin Gastroenterol | Case of cetirizine-induced cholestasis, a safety signal for the metabolite |

## US Market Information

The data compiled for this report do not include approved indication text, so none is shown. The table lists 5 of the 15.

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA040156 | HYDROXYZINE PAMOATE | IMPAX LABS INC | Capsule; oral | Valid |
| ANDA040391 | HYDROXYZINE HYDROCHLORIDE | PAI HOLDINGS PHARM | Syrup; oral | Valid |
| ANDA040580 | HYDROXYZINE HYDROCHLORIDE | PRINSTON | Tablet; oral | Valid |
| ANDA040600 | Hydroxyzine Hydrochloride | Bryant Ranch Prepack | Tablet, film coated; oral | Valid |
| ANDA040602 | Hydroxyzine Hydrochloride | NuCare Pharmaceuticals,Inc. | Tablet, film coated; oral | Valid |

Showing 5 of 151 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Contraindication signals (knowledge graph, not label text)**: Disease associations flagged include cardiovascular conditions (hypertension, coronary artery disease, myocardial infarction, heart conduction disease, sudden cardiac arrest), glaucoma (open-angle and angle-closure), epilepsy, liver and gallbladder disease, thyroid disorders (hypothyroidism, hyperthyroidism), peptic ulcer disease, benign prostatic hyperplasia, diabetes and diabetic ketoacidosis, psychotic and other mental disorders, and substance abuse/dependence.
- **Drug Interactions**: 100 interactions were found. The major ones among those reviewed are:
  - Morphine
  - Potassium citrate
  - Dolasetron

  Moderate interactions include anticholinergics (atropine, hyoscyamine, dicyclomine, trospium), clarithromycin, levofloxacin and several laxatives and antiemetics. Famotidine and cimetidine are also on the list, with cimetidine rated minor.
- **Literature signal**: A 2019 position statement notes that first-generation antihistamines, including hydroxyzine, commonly cause sedation, cognitive impairment, dry mouth, dizziness and orthostatic hypotension, and have been linked to accidents, overdoses and sudden cardiac death.

Please also refer to the package insert for full safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is mechanistically sound but is essentially an existing use. Guidelines now prefer second-generation antihistamines. The evidence is at level L4, which supports further research but not progression.

**To proceed, the following is needed:**
- Hydroxyzine-specific clinical data in allergic urticaria, with a rationale for choosing it over second-generation antihistamines
- Package insert warnings and contraindications for formal safety screening
- Detailed mechanism-of-action data
- A safety review of sedation, anticholinergic and cardiac risks (including QT-related concerns) for the target population

### Other Predicted Indications (for reference)

| Predicted Indication | TxGNN Score | Evidence Level | Assessment |
|------|------|------|------|
| Rosacea conjunctivitis | 0.9970 | L5 | Hold. Weak mechanistic link, since ocular rosacea is not mainly histamine-driven, and no trials or literature. |

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism-of-action data for hydroxyzine are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: hydroxyzine hydrochloride prescribing information, PD-Rx Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=1a3e389f-391d-4f37-9e34-ce3c6f5fe8c1) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

