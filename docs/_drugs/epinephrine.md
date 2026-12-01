---
layout: default
title: Epinephrine
parent: Model Prediction Only (L5)
nav_order: 660
evidence_level: L5
indication_count: 3
last_modified_at: 2026-12-01
monitor_inn: "EPINEPHRINE"
predicted_indications: ["obstructive lung disease", "Rienhoff syndrome", "respiratory malformation"]
description: "Epinephrine: predicted new indication Obstructive lung disease (evidence level L5). In the US: 96 FDA applications (53 active), plus 143 OTC monograph/unapproved NDC listings"
---

# Epinephrine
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

## Epinephrine: Obstructive lung disease
{: .text-alpha }

## One-Sentence Summary

Epinephrine is a non-selective adrenergic agonist, originally used for conditions such as anaphylaxis, asthma, bronchitis, hypotensive disorder and open-angle glaucoma.
The TxGNN model predicts it may be effective for **Obstructive Lung Disease**,
with **15 clinical trials** and **20 publications** currently supporting this direction. Because the original indications already include asthma and emphysema, this is largely an on-label or near-label extension rather than true repurposing.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Obstructive lung disease |
| TxGNN Prediction Score | 0.9971 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 53 of 96; OTC monograph / unapproved listings: 143) |
| Number of FDA Applications | 96 (active: 53) |
| Recommended Decision | Proceed with Guardrails |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for epinephrine: "Epinephrine acts on both alpha and beta-adrenergic receptors. Through its action on alpha-adrenergic receptors, epinephrine lessens the vasodilation and increased vascular permeability that occurs during anaphylaxis, which can lead to loss of intravascular fluid volume and hypotension." ([DailyMed: Auvi-Q (epinephrine) prescribing information, Sportpharm LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5f40988b-8365-4f7b-84d1-b88e053725cf), label version 2026-09-18; accessed 2026-11-19.) Based on known pharmacology, epinephrine is a non-selective adrenergic agonist. Beta-2 receptor stimulation relaxes bronchial smooth muscle, and alpha-1 stimulation reduces mucosal oedema. Together these reduce airway obstruction.

Obstructive lung disease covers asthma and chronic obstructive pulmonary disease (COPD). Asthma, bronchitis, emphysema and bronchiectasis are already among epinephrine's known indications, so the prediction is consistent with its established use.

Two caveats apply. The Phase 3 evidence is for an inhaled HFA-MDI epinephrine formulation (E004) in asthma, and the evidence in bronchiolitis is mixed.

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT01357642](https://clinicaltrials.gov/study/NCT01357642) | Phase 3 | Completed | 373 | 12-week efficacy and safety of epinephrine HFA inhalation aerosol vs placebo and Primatene Mist in adolescents and adults with asthma |
| [NCT01476904](https://clinicaltrials.gov/study/NCT01476904) | Phase 3 | Completed | 208 | 3-month double-blind safety extension of E004 vs placebo in asthma (6-month safety profile) |
| [NCT01460511](https://clinicaltrials.gov/study/NCT01460511) | Phase 3 | Completed | 70 | 4-week placebo-controlled study of E004 in children aged 4-11 with asthma |
| [NCT01737905](https://clinicaltrials.gov/study/NCT01737905) | Phase 3 | Completed | 28 | Single-dose crossover study of E004 in children aged 4-11 with asthma (small) |
| [NCT01705964](https://clinicaltrials.gov/study/NCT01705964) | Phase 4 | Completed | 49 | IM epinephrine as an adjunct to inhaled β2 agonists in severe paediatric asthma exacerbation |
| [NCT01834820](https://clinicaltrials.gov/study/NCT01834820) | Phase 4 | Completed | 120 | Pilot RCT of epinephrine, dexamethasone and hypertonic saline in bronchiolitis |
| [NCT00817466](https://clinicaltrials.gov/study/NCT00817466) | Phase 4 | Unknown | 500 | Optimal inhalation treatment for infants aged 0-12 months with acute bronchiolitis |
| [NCT00114478](https://clinicaltrials.gov/study/NCT00114478) | N/A | Unknown | 600 | Epinephrine vs albuterol in bronchiolitis |
| [NCT00622817](https://clinicaltrials.gov/study/NCT00622817) | N/A | Completed | 65 | Inhaled epinephrine vs xylometazoline nasal drops in bronchiolitis |
| [NCT04207840](https://clinicaltrials.gov/study/NCT04207840) | Phase 4 | Completed | 28 | Systemic exposure of Primatene Mist vs IM epinephrine and ProAir in healthy adults (PK and safety only) |

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [35093318](https://pubmed.ncbi.nlm.nih.gov/35093318/) | 2022 | RCT | The Journal of Pediatrics | Pragmatic trial of corticosteroids plus inhaled epinephrine for bronchiolitis in intensive care, assessing duration of positive pressure support |
| [33893229](https://pubmed.ncbi.nlm.nih.gov/33893229/) | 2021 | Meta-analysis | Pediatrics | Network meta-analysis comparing bronchiolitis interventions in acute care |
| [21678340](https://pubmed.ncbi.nlm.nih.gov/21678340/) | 2011 | Review | Cochrane Database Syst Rev | Systematic review of epinephrine for bronchiolitis |
| [14974006](https://pubmed.ncbi.nlm.nih.gov/14974006/) | 2004 | Review | Cochrane Database Syst Rev | Earlier Cochrane review of epinephrine for bronchiolitis |
| [35953216](https://pubmed.ncbi.nlm.nih.gov/35953216/) | 2022 | Review | Emerg Med Clin North Am | Emergency department management of asthma and COPD exacerbations |
| [30488718](https://pubmed.ncbi.nlm.nih.gov/30488718/) | 2019 | Review | Expert Rev Respir Med | Role of racemic epinephrine, corticosteroids, hypertonic saline and high-flow oxygen in paediatric bronchiolitis |
| [20876171](https://pubmed.ncbi.nlm.nih.gov/20876171/) | 2010 | Economic analysis | Pediatrics | Cost-effectiveness of epinephrine and dexamethasone in bronchiolitis |
| [11940264](https://pubmed.ncbi.nlm.nih.gov/11940264/) | 2002 | Review | Critical Care | Clinical review of severe asthma |
| [30856157](https://pubmed.ncbi.nlm.nih.gov/30856157/) | 2019 | News item | Medical Letter | OTC Primatene Mist returns |
| [23393929](https://pubmed.ncbi.nlm.nih.gov/23393929/) | 2012 | Review | Duodecim | Finnish overview of bronchiolitis, including inhaled racemic epinephrine |

## US Market Information

The drug has been marketed in the US (current status: see the Quick Overview and the table under US Market Information). The approved-indication text is not available.

<!-- review:begin us-lic-20261106-epinephrine-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US, with 11 valid licenses. The approved-indication text is not available for any of them." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-epinephrine-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA090589 | EPINEPHRINE (AUTOINJECTOR) | TEVA PHARMS USA | Injectable; intramuscular, subcutaneous | Valid |
| ANDA211880 | EPINEPHRINE | INTL MEDICATION SYS | Solution; intramuscular, intravenous, subcutaneous | Valid |
| ANDA213708 | EPINEPHRINE | FRESENIUS KABI USA | Solution; intravenous, intraocular, intramuscular, subcutaneous | Valid |
| ANDA217192 | EPINEPHRINE | AM REGENT | Solution; intramuscular, intravenous, subcutaneous | Valid |
| ANDA217426 | EPINEPHRINE | DEVA HLDING | Solution; intramuscular, intravenous, subcutaneous | Valid |

Showing 5 of 239 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Contraindications flagged in the knowledge graph** (not label text): hypertension, coronary artery disease, myocardial infarction, atrial fibrillation, sudden cardiac arrest, heart conduction disease, hyperthyroidism, diabetes mellitus, diabetic ketoacidosis, angle-closure glaucoma, epilepsy, liver and kidney disease, respiratory failure, myasthenia gravis, and benign prostatic hyperplasia, among others.
- **Drug Interactions**: 100 interactions were recorded. Those listed include major interactions with tricyclic antidepressants such as amitriptyline and amoxapine. Moderate interactions include beta-blockers (atenolol, acebutolol, betaxolol), other beta-agonists (formoterol, arformoterol, salbutamol), stimulants (amphetamine, methylphenidate, atomoxetine), antidiabetic agents (acarbose, alogliptin, albiglutide, acetohexamide) and antipsychotics (aripiprazole, asenapine, amisulpride).

Please refer to the package insert for full warnings and contraindications.

## Conclusion and Next Steps

**Decision: Proceed with Guardrails**

**Rationale:**
Three completed Phase 3 trials of inhaled epinephrine (E004) in asthma support the prediction (L1), and asthma is already an established indication. However, the evidence is specific to one inhaled formulation, and bronchiolitis data are mixed.

<!-- review:begin us-lic-20261106-epinephrine-2 -->

> **Review correction (2026-12-01)**: Originally stated: "However, the evidence is specific to one inhaled formulation, bronchiolitis data are mixed, and the drug is marketed with 11 valid US licenses." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-epinephrine-2 -->

**To proceed, the following is needed:**
- Confirm current US regulatory status and formulation
- Obtain the package insert warnings and contraindications
- Obtain detailed mechanism-of-action data
- Review the cardiovascular and drug-interaction risks for the intended population

<!-- review:begin us-lic-20261106-epinephrine-3 -->

> **Review correction (2026-11-06)**: Originally stated: "Confirm current US regulatory status and formulation against the 11 valid licenses" Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-epinephrine-3 -->

---

## Other Predicted Indications (Brief Notes)

| Predicted Indication | TxGNN Score | Evidence Level | Decision | Note |
|------|------|------|------|------|
| Rienhoff syndrome | 0.9957 | L5 | Hold | No trials, no literature and no identifiable mechanistic rationale. |
| Respiratory malformation | 0.9956 | L3 | Research Question | The only trial covers transient tachypnoea of the newborn, which is not a structural malformation. Much of the literature is off-target. |

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Removed: "with 11 valid licenses for any of them" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 11 valid US licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-06 | Removed: "against the 11 valid licenses" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism-of-action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Auvi-Q (epinephrine) prescribing information, Sportpharm LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5f40988b-8365-4f7b-84d1-b88e053725cf) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

