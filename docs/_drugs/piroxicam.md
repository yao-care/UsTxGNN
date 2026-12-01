---
layout: default
title: Piroxicam
parent: Model Prediction Only (L5)
nav_order: 1050
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
monitor_inn: "PIROXICAM"
predicted_indications: ["colobomatous microphthalmia-rhizomelic dysplasia syndrome", "brachydactyly-syndactyly syndrome", "acromesomelic dysplasia, Hunter-Thompson type", "brachyolmia-amelogenesis imperfecta syndrome", "myosclerosis", "brachyolmia", "pseudoachondroplasia", "WHIM syndrome", "rheumatoid nodulosis", "juvenile idiopathic arthritis"]
description: "Piroxicam: predicted new indication Colobomatous microphthalmia-rhizomelic dysplasia syndrome (evidence level L5). In the US: 24 FDA applications (7 active)"
---

# Piroxicam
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

## Piroxicam: Colobomatous microphthalmia-rhizomelic dysplasia syndrome
{: .text-alpha }

## One-Sentence Summary

Piroxicam is a nonsteroidal anti-inflammatory drug (NSAID) originally used for rheumatoid arthritis and osteoarthritis.
The TxGNN model's top-ranked prediction is a rare skeletal and ocular syndrome with no supporting evidence, whereas the only prediction with real literature support is **Juvenile Idiopathic Arthritis (JIA)**, backed by **0 registered clinical trials** and **11 publications**, mostly dated and several only indirectly related.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Colobomatous microphthalmia-rhizomelic dysplasia syndrome |
| TxGNN Prediction Score | 1.0000 |
| Evidence Level | L5 (rank 1); L3 (juvenile idiopathic arthritis) |
| US Market Status | Marketed (active FDA-approved applications: 7 of 24) |
| Number of FDA Applications | 24 (active: 7) |
| Recommended Decision | Hold (rank 1); Proceed with Guardrails is suggested only for the JIA research question |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for piroxicam: "Piroxicam has analgesic, anti-inflammatory, and antipyretic properties. The mechanism of action of Piroxicam Capsules, like that of other NSAIDs, is not completely understood but involves inhibition of cyclooxygenase (COX-1 and COX-2)." ([DailyMed: piroxicam prescribing information, Sportpharm LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=41425352-2a59-43ef-bccc-f8cc69e72be4), label version 2026-09-29; accessed 2026-11-19.) Based on general pharmacology, piroxicam is an NSAID that inhibits cyclo-oxygenase (COX-1/COX-2) and reduces prostaglandin-mediated inflammation. This is the same mechanism that underlies its use in rheumatoid arthritis and osteoarthritis.

**Top-ranked prediction (colobomatous microphthalmia-rhizomelic dysplasia syndrome):** No mechanistic link was identified. This is a rare developmental skeletal and ocular syndrome, and COX inhibition would not be expected to alter its course. The very high score is most likely a TxGNN model (deep learning) artifact. The same applies to the other top-ranked predictions (brachydactyly-syndactyly syndrome, Hunter-Thompson acromesomelic dysplasia, brachyolmia and related syndromes, pseudoachondroplasia, WHIM syndrome). Myosclerosis and rheumatoid nodulosis have at most weak, indirect plausibility.

**Best-supported prediction (juvenile idiopathic arthritis):** JIA is an inflammatory arthropathy in which NSAIDs are used as symptomatic first-line therapy. The existing literature includes piroxicam head-to-head studies against naproxen in children, as well as pediatric pharmacokinetic data. This is better described as an extension within the same anti-inflammatory class than as a true repurposing. The evidence is also old (1986–1991).

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

The table covers the juvenile idiopathic arthritis prediction, the only one with literature. It is ordered by evidence priority and lists the 10 most relevant publications.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [38680254](https://pubmed.ncbi.nlm.nih.gov/38680254/) | 2024 | Systematic review / network meta-analysis | World J Clin Cases | Compares different NSAIDs for JIA; the abstract states that the optimal approach has not yet been established |
| [33632948](https://pubmed.ncbi.nlm.nih.gov/33632948/) | 2021 | Systematic review / network meta-analysis | Indian Pediatrics | Compares the efficacy and safety of nine NSAIDs in JIA |
| [2957205](https://pubmed.ncbi.nlm.nih.gov/2957205/) | 1987 | Randomized clinical study | Eur J Rheumatol Inflamm | 26 patients aged 3–25 years randomized to piroxicam or naproxen in juvenile rheumatoid arthritis; painful and swollen joint counts decreased significantly |
| [3510686](https://pubmed.ncbi.nlm.nih.gov/3510686/) | 1986 | Multicentre double-blind crossover study | Br J Rheumatol | Piroxicam vs naproxen in 47 children with seronegative juvenile chronic arthritis; no significant difference between the two treatments |
| [1782984](https://pubmed.ncbi.nlm.nih.gov/1782984/) | 1991 | Pharmacokinetic study | Eur J Clin Pharmacol | 10 children with arthritis on piroxicam (about 0.4 mg/kg once daily); mean half-life about 32.6 hours |
| [2185374](https://pubmed.ncbi.nlm.nih.gov/2185374/) | 1990 | Review | Kinderarztl Prax | Overview of drug therapy for juvenile chronic arthritis, including piroxicam |
| [9890680](https://pubmed.ncbi.nlm.nih.gov/9890680/) | 1998 | Long-term follow-up | Clin Rheumatol | Long-term toxicity of antirheumatic and anti-inflammatory drugs in 117 children (general NSAID safety, not piroxicam-specific) |
| [21175420](https://pubmed.ncbi.nlm.nih.gov/21175420/) | 2010 | Review (indirect) | Crit Rev Ther Drug Carrier Syst | NSAID drug delivery systems in arthritis |
| [15456329](https://pubmed.ncbi.nlm.nih.gov/15456329/) | 2004 | Review (indirect) | Drugs | Nabumetone in osteoarthritis and rheumatoid arthritis; not about piroxicam |
| [3539573](https://pubmed.ncbi.nlm.nih.gov/3539573/) | 1986 | Review (indirect) | Drugs | Pirprofen review; piroxicam is mentioned only as a comparator |

## US Market Information

No approved-indication text is available for them.

<!-- review:begin us-lic-20261106-piroxicam-1 -->

> **Review correction (2026-11-06)**: Originally stated: "All seven authorizations are generic capsules and all are now cancelled. No approved-indication text is available for them." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-piroxicam-1 -->

<!-- review:begin us-lic-20261106-piroxicam-2 -->

> **Review correction (2026-11-06)**: Originally stated: "Two further cancelled authorizations are not shown: ANDA206136 (Proficient Rx) and ANDA074118 (Bryant Ranch Prepack)." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-piroxicam-2 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA074116 | Piroxicam | Bryant Ranch Prepack | Capsule; oral | Valid |
| ANDA074118 | PIROXICAM | SOLIS PHARMS | Capsule; oral | Valid |
| ANDA074131 | PIROXICAM | TEVA | Capsule; oral | Valid |
| ANDA205585 | PIROXICAM | ZYDUS LIFESCIENCES | Capsule; oral | Valid |
| ANDA206152 | PIROXICAM | MICRO LABS | Capsule; oral | Valid |

Showing 5 of 24 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Package insert warnings and contraindications were not available in the data compiled for this report. Please refer to the package insert for safety information.

**Contraindication-related conditions (from the knowledge graph, not label text):** The drug-disease contraindication links include:
- Cardiovascular: hypertension, congestive heart failure, myocardial infarction, stroke and cerebrovascular disorders, coronary thrombosis, thrombotic disease
- Hepatic and renal: kidney disease, liver disease, acute liver failure, hepatitis, drug-induced liver injury, gallbladder disease
- Gastrointestinal and haematological: active peptic ulcer disease, blood coagulation disease, anaemia and hemoglobinopathy
- Other: substance abuse/dependence, vision disorders and blindness

**Drug interactions:** The interaction query returned 100 records. The main ones among the first 20 listed are:
- Moderate: acetylsalicylic acid (aspirin), corticosteroids (hydrocortisone, dexamethasone, betamethasone, triamcinolone, budesonide), metformin, sulfonylureas (glimepiride, chlorpropamide), aprepitant, mesalazine, balsalazide, potassium citrate and bicarbonate, and bowel-preparation agents (picosulfuric acid, polyethylene glycol with electrolytes)
- Minor: H2 blockers (famotidine, ranitidine, cimetidine) and linaclotide

## Conclusion and Next Steps

**Decision: Hold** for the top-ranked predictions. For juvenile idiopathic arthritis, only a limited research question (Proceed with Guardrails) is suggested.

**Rationale:**
- The highest-scoring predictions are rare genetic skeletal, ocular, or immune syndromes with no trials, no literature, and no plausible COX-inhibition rationale, so they look like model artifacts (L5).
- Juvenile idiopathic arthritis has some support (L3), but the evidence is dated, there are no registered trials, and it is essentially an extension of the existing NSAID class use rather than a new repurposing.

<!-- review:begin us-lic-20261201s-piroxicam-1 -->

> **Review correction (2026-12-01)**: Originally stated: "rather than a new repurposing. The drug is marketed in the US, with 7 valid licenses." Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-piroxicam-1 -->

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (a blocking gap for safety screening)
- Detailed mechanism of action data from DrugBank
- A review of current JIA guidelines and newer therapies to judge whether piroxicam adds value over available NSAIDs
- A pediatric safety assessment, given the cardiovascular, gastrointestinal, hepatic, and renal contraindication signals
- Confirmation of current commercial availability in the US

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "All seven authorizations are generic capsules and all are now cancelled" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-06 | Removed: "Two further cancelled authorizations are not shown: ANDA206136 (Proficient Rx) and ANDA074118 (Bryant Ranch Prepack)" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: piroxicam prescribing information, Sportpharm LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=41425352-2a59-43ef-bccc-f8cc69e72be4) |
| 2026-12-01 | “marketed, 7 valid” → removed | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

