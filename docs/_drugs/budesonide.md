---
layout: default
title: Budesonide
parent: Model Prediction Only (L5)
nav_order: 475
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Budesonide: predicted new indication Atopic eczema (evidence level L5). Approved use: Crohn's disease, inflammatory bowel disease, asthma, allergic rhinitis"
monitor_inn: "BUDESONIDE"
predicted_indications: ["atopic eczema", "bronchitis", "dermatitis, atopic", "polyp of vocal cord", "polyp of middle ear", "epulis", "fibroepithelial polyp", "uterine polyp", "polyp of frontal sinus", "polyp of external auditory canal"]
---

# Budesonide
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

## Budesonide: From Crohn's Disease and Asthma to Atopic Eczema
{: .text-alpha }

## One-Sentence Summary

Budesonide is a glucocorticoid originally used for Crohn's disease, inflammatory bowel disease, asthma and allergic rhinitis.
The TxGNN model predicts it may be effective for **atopic eczema**, but there are **0 registered clinical trials** and only indirect literature (mostly allergy reviews, contact-allergy studies and one preclinical formulation study) supporting this direction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Crohn's disease, inflammatory bowel disease, asthma, allergic rhinitis (approved indication text is not available in the US license records) |
| Predicted New Indication | Atopic eczema |
| TxGNN Prediction Score | 0.9996 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 32 of 39) |
| Number of FDA Applications | 39 (active: 32) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for budesonide: "Budesonide is an anti-inflammatory corticosteroid that exhibits potent glucocorticoid activity and weak mineralocorticoid activity. In standard in vitro and animal models, budesonide has approximately a 200-fold higher affinity for the glucocorticoid receptor and a 1000-fold higher topical anti-inflammatory potency than cortisol (rat croton oil ear edema assay)." ([DailyMed: Budesonide Inhalation Suspension (budesonide) prescribing information, Cipla USA Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=c52c5382-1400-44b9-95be-a30e1cf706da), label version 2026-06-10; accessed 2026-11-19.) Based on known pharmacology, budesonide is a glucocorticoid with broad anti-inflammatory and immunosuppressive activity, including suppression of Th2 cytokines and reduced eosinophil and mast cell activity. Its efficacy in allergic and inflammatory conditions such as asthma, allergic rhinitis and inflammatory bowel disease is established.

Atopic eczema is a type 2 inflammatory skin disease, so the mechanism is biologically plausible. Topical corticosteroids are already standard care for it. The very high TxGNN score likely reflects class similarity to approved topical corticosteroids rather than budesonide-specific evidence.

The retrieved literature is mostly indirect: allergy reviews, studies of contact allergy to corticosteroids, safety studies of growth and adrenal suppression, and a preclinical nanoparticle hydrogel formulation. Budesonide's incremental value over existing topical steroids would need a head-to-head rationale.

## Clinical Trial Evidence

Currently no related clinical trials registered for atopic eczema.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [38275852](https://pubmed.ncbi.nlm.nih.gov/38275852/) | 2024 | Preclinical formulation study | Gels | Budesonide-loaded pH-sensitive nanoparticles in hydrogels developed for local therapy of pediatric atopic dermatitis |
| [35056927](https://pubmed.ncbi.nlm.nih.gov/35056927/) | 2021 | Ex vivo formulation study | Pharmaceutics | Cyclodextrin complexation plus poloxamer hydrogels to improve budesonide skin retention |
| [16428071](https://pubmed.ncbi.nlm.nih.gov/16428071/) | 2006 | In vitro study | Int Immunopharmacol | Budesonide, unlike tacrolimus, suppressed immune functions of normal human keratinocytes |
| [9496795](https://pubmed.ncbi.nlm.nih.gov/9496795/) | 1998 | Open longitudinal trial | Pediatr Dermatol | Knemometry in 14 children with atopic dermatitis treated with topical budesonide, assessing short-term growth effects (safety focus) |
| [8864369](https://pubmed.ncbi.nlm.nih.gov/8864369/) | 1996 | Clinical study | Dermatology | Growth-related and bone/collagen turnover markers in children with atopic dermatitis on topical corticosteroids |
| [19571596](https://pubmed.ncbi.nlm.nih.gov/19571596/) | 2009 | Review | Neuroimmunomodulation | Adrenal suppression with intranasal corticosteroids in patients with allergic disease |
| [14616123](https://pubmed.ncbi.nlm.nih.gov/14616123/) | 2003 | Review | Allergy | Corticosteroid allergy in patients with asthma |
| [33931866](https://pubmed.ncbi.nlm.nih.gov/33931866/) | 2021 | Patch-test series | Contact Dermatitis | Budesonide is a marker of corticosteroid hypersensitivity; a decreasing trend of budesonide allergy has been seen over two decades |
| [37927648](https://pubmed.ncbi.nlm.nih.gov/37927648/) | 2023 | Case report | Cureus | Steroid-induced angioedema and urticaria in a patient with a history of atopic dermatitis |
| [21062310](https://pubmed.ncbi.nlm.nih.gov/21062310/) | 2010 | RCT (veterinary) | J Vet Pharmacol Ther | 0.025% budesonide leave-on conditioner reduced skin lesions and pruritus in dogs with atopic dermatitis |

No human efficacy trial of budesonide in atopic eczema was found among these publications.

## US Market Information

The drug has been marketed in the US (current status: see the Quick Overview and the table under US Market Information). Approved indication text is not available in the records.

<!-- review:begin us-lic-20261106-budesonide-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US, with 12 valid licenses." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-budesonide-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA077519 | BUDESONIDE | TEVA PHARMS | Suspension; inhalation | Valid |
| ANDA078202 | BUDESONIDE | NEPHRON | Suspension; inhalation | Valid |
| ANDA078404 | BUDESONIDE | IMPAX LABS INC | Suspension; inhalation | Valid |
| ANDA078949 | BUDESONIDE | APOTEX | Spray, metered; nasal | Valid |
| ANDA090410 | BUDESONIDE | AUROBINDO PHARMA USA | Capsule, delayed release; oral | Valid |

Showing 5 of 39 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Contraindications flagged in the knowledge graph (not label text):** hypertension, epilepsy, liver disease, gallbladder disease, hyperglycemia, congestive heart failure, measles, herpes simplex virus keratitis, urea cycle disorders (carbamoyl phosphate synthetase I deficiency, hyperargininemia, citrullinemia), and pituitary or growth hormone deficiency conditions (including hypopituitarism and Sheehan syndrome).
- **Drug interactions:** 100 interactions were identified. Major-level examples include **adalimumab** and **fosamprenavir**. Moderate examples include zidovudine, isotretinoin, acebutolol, ketorolac, nifedipine, ibuprofen, ethinylestradiol and fluvoxamine. Minor examples include formoterol and salbutamol.
- **Class-related concerns in the literature:** contact allergy to corticosteroids, adrenal suppression, and growth effects in children with topical steroid use.

Package insert warnings and contraindications were not available for this report, so please refer to the package insert for label safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The mechanism is plausible, but there are no registered clinical trials and the literature is indirect or preclinical (evidence level L4). Topical corticosteroids are already standard care, so budesonide's added value is unproven. The label safety data are missing.

<!-- review:begin us-lic-20261106-budesonide-2 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US, with 12 valid licenses, and the label safety data are missing." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-budesonide-2 -->

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (a blocking gap for safety screening)
- Mechanism of action data from DrugBank
- A targeted search for human efficacy data on topical budesonide in atopic dermatitis, plus a head-to-head rationale versus existing topical corticosteroids
- Route and formulation compatibility assessment, since no topical dermal product exists among the listed forms
- A pediatric safety plan covering adrenal suppression, growth and contact sensitization

**Other predictions of note:** Bronchitis (score 0.9981) has the stronger evidence base at L2, with completed Phase 2 trials of budesonide/formoterol in bronchiolitis obliterans and a Phase 4 trial in eosinophilic bronchitis. The evidence is adjacent rather than direct, and it may merit separate evaluation as a research question. The remaining predictions (polyps of various sites, epulis) are model-only or have tangential evidence and should be held.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Removed: "with 12 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 12 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism-of-action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Budesonide Inhalation Suspension (budesonide) prescribing information, Cipla USA Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=c52c5382-1400-44b9-95be-a30e1cf706da) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

