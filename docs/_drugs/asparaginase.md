---
layout: default
title: Asparaginase
parent: Model Prediction Only (L5)
nav_order: 430
evidence_level: L5
indication_count: 6
drugbank_id: DB00023
monitor_inn: "Asparaginase Escherichia coli"
predicted_indications: ["chronic lymphocytic leukemia/small lymphocytic lymphoma with immunoglobulin heavy chain variable-region gene somatic hypermutation", "pregerminal center chronic lymphocytic leukemia/small lymphocytic lymphoma", "follicular lymphoma", "Hodgkins lymphoma", "lymphoid neoplasm", "methylcobalamin deficiency type cblE"]
last_modified_at: 2026-12-20
description: "Asparaginase: predicted new indication Chronic lymphocytic leukemia/small lymphocytic lymphoma with immunoglobulin heavy chain variable-region gene somatic hypermutation (evidence level L5)."
---

# Asparaginase
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **6** 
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

## Asparaginase: Chronic lymphocytic leukemia/small lymphocytic lymphoma with immunoglobulin heavy chain variable-region gene somatic hypermutation
{: .text-alpha }

## One-Sentence Summary

Asparaginase is an enzyme drug that depletes the amino acid asparagine in the blood, and its approved indication is not recorded in the local data.
The TxGNN model predicts it may be effective for **chronic lymphocytic leukemia/small lymphocytic lymphoma with immunoglobulin heavy chain variable-region gene somatic hypermutation**.
This is a model prediction only: **0 clinical trials** and **0 publications** directly support it.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Chronic lymphocytic leukemia/small lymphocytic lymphoma with immunoglobulin heavy chain variable-region gene somatic hypermutation |
| TxGNN Prediction Score | 0.9991 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 1 of 1) |
| Authorization Number | 1 (active: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

Detailed mechanism-of-action data are not available for this report. Asparaginase is generally understood to break down circulating asparagine. This harms cells that make little of their own asparagine because they have low asparagine synthetase expression, as in acute lymphoblastic leukemia.

The link to the predicted disease is weak. Mature, indolent B-cell malignancies such as CLL/SLL are not known to depend on extracellular asparagine. The high score (0.9991) reflects a computational association only, with no supporting trials or literature. The same applies to the other predictions for this drug: pregerminal center CLL/SLL (identical score, so likely a redundant prediction), follicular lymphoma, Hodgkin lymphoma and methylcobalamin deficiency type cblE. None of these has direct clinical evidence, and the cblE prediction has no plausible mechanistic connection.

The broader prediction of "lymphoid neoplasm" has four linked trials. They concern acute lymphoblastic leukemia and lymphoblastic disease, not CLL/SLL, so they do not support the main prediction.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| BLA101063 | ELSPAR | MERCK | Vial | Valid |

<!-- licenses:end -->

The local licence record carries no indication text.

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Enzyme-based antineoplastic agent (not a conventional DNA-damaging cytotoxic) |
| Myelosuppression Risk | Please refer to the package insert warnings and precautions |
| Emetogenicity Classification | Please refer to the package insert warnings and precautions |
| Monitoring Items | Commonly monitored with asparaginase therapy: liver function, pancreatic enzymes, coagulation parameters, blood glucose, and signs of hypersensitivity; confirm against the package insert |
| Handling Protection | Please refer to the package insert warnings and precautions |

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on the model score alone. There are no trials or publications for this disease, and there is no known asparagine dependency in CLL/SLL. The evidence level is L5.

**To proceed, the following is needed:**
- Preclinical evidence that CLL/SLL cells depend on extracellular asparagine, such as low asparagine synthetase expression or sensitivity to asparagine depletion
- Mechanism-of-action data for the product
- The package insert warnings and contraindications, which are currently missing and block safety screening
- Any clinical or observational data in CLL/SLL
## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

