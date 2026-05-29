---
title: "Can AI Bridge East and West Medicine?"
eyebrow: "VENUS · CPH 200C PS3 · 2026"
subtitle: "Deployed clinical AI at the integrative-medicine frontier"
name: "Jinchi Wei"
org: "CPH 200C · Computational Precision Health"
date: "2026-06-04"
---

# Motivation

## The question

Traditional and East-Asian medicine serves hundreds of millions of people and is formal health policy in China, Korea, and beyond.

It is also the hardest part of medicine to hand to AI: the inputs are subjective (tongue color, pulse quality, "pattern"), the ground truth is contested, and the evidence base is uneven.

- The deployed question, not the research one: where has AI actually shipped in real clinics at the East-West intersection?
- What works, what does not, and how is success measured?
- The research literature is enormous. The deployed footprint is small and geographically concentrated. That gap is the story.

---

## Why it matters

- **Access.** AI triage or diagnosis could extend scarce TCM expertise into community clinics, which is exactly how the deployed Chinese systems are pitched.
- **A hard test bed.** Subjective, multimodal, weakly-labeled clinical data is precisely where mainstream clinical AI also struggles.
- **A policy frontier.** WHO has a Traditional Medicine Strategy; NIH has NCCIH. Regulation (China's NMPA vs the US FDA) shapes what gets deployed.
- **A cautionary case.** Black-box outputs against a contested ground truth is where deployed clinical models go wrong, everywhere.

---

# What is deployed

## Three surfaces, three maturities

Deployment falls off sharply as you move from perception to reasoning. Tongue-diagnosis AI ships at scale; TCM language models are piloting; acupuncture decision support is still pre-deployment.

![Maturity gradient across the three deployment surfaces](figures/maturity_gradient.png)

- **Tongue / pulse / face diagnosis:** real clinical and community deployment, almost all in China.
- **TCM-specific LLMs:** many models and active benchmarking, mostly pilot stage.
- **Acupuncture CDSS:** prototypes and reviews, little real deployment.

---

## Surface 1: tongue-diagnosis AI

This is the one surface with genuine deployment, and the dedicated imaging hardware (controlled lighting) is the unsung enabler.

- **Multi-hospital validation.** Device-based deep-learning tongue analysis (standardized capture, color correction, segmentation) validated on **2,738 patients across four Sichuan TCM hospitals**. *Front. Physiol. 2025.*
- **Community rollout.** A TCM **constitution-identification device** deployed across **11 Guangzhou communities** by late 2023. *China Daily 2024.*
- **Consumer scale.** Tongue mini-programs return a "health report" from a phone photo in under two minutes.

---

## Surface 2: TCM large language models

The signal here is maturing evaluation, not bedside deployment.

- **Models.** A wave of TCM-tuned LLMs for **syndrome differentiation** (pathogenesis to syndrome to suggested treatment): BianCang, Qibo, the Zhongjing / HuatuoGPT family. *arXiv 2411.11027.*
- **Reasoning.** Method work teaching LLMs TCM diagnostic reasoning, scored against expert annotation. *JMIR Med. Inform. 2025.*
- **Benchmarks.** Dedicated suites now include content-safety and ethics tasks, tested across 15 models. *TCM-BEST4SDT, 2025.*
- Deployment is described as local or cloud tool integration; real bedside adoption is limited.

---

## Surface 3: acupuncture decision support

The earliest-stage surface, and the source of one transferable design idea.

- **Neuro-symbolic CDSS.** Structured chain-of-thought paired with a **knowledge-graph safety check** that constrains unsafe recommendations. *CORE-Acu, 2026.*
- **Reviews.** 2025 to 2026 surveys frame AI-guided point selection and outcome prediction as emerging and mostly pre-deployment.
- **The pattern that travels:** when ground truth is soft, builders bolt a knowledge-graph guardrail onto the model.

---

# Results

## What works, what does not

The split is clean: narrow perception with a device works; open-ended reasoning against contested truth does not.

### Works
Standardized perception tasks (tongue segmentation and classification with a controlled-capture device), and constrained deployment with a TCM clinician in the loop (community screening, workload relief).

### Does not yet
Open-ended LLM diagnosis or prescription, where black-box output against contested ground truth erodes clinician trust (*Front. AI 2025 roadmap*); and generalization, where cross-hospital and capture-condition distribution shift degrades performance.

---

## How success is measured, and the catch

Almost all reported "success" is agreement with a human label, not benefit to a patient.

- **Typical metric:** accuracy, F1, or AUC versus **expert TCM annotations**, sometimes inter-rater agreement.
- **Rarely measured:** patient outcomes, prospective trials, calibration, real-world effectiveness.
- **The deep problem:** the label is another clinician's diagnosis inside a contested framework. High agreement with the expert is not the same as being right about the patient.
- This mirrors the **sham-control problem** in acupuncture trials (venus Track 5): defining the comparator is the hard part of the whole field.

---

# Conclusion

## Takeaways

- Deployed AI at this intersection is **real but narrow and China-concentrated**, dominated by device-based **tongue diagnosis**; LLMs and acupuncture CDS are mostly pilots.
- The asymmetry (**China ships, the West publishes**) is driven by regulation and by who will accept a soft ground truth. Almost nothing is FDA-cleared.
- The pattern back to mainstream clinical AI: **standardize the input, keep a human in the loop, and add a safety constraint** when ground truth is soft.

---

## Promising next directions

- Move the metric from "agrees with the expert" to **patient outcomes** (prospective, registered).
- **Multimodal fusion** (tongue, pulse, history, labs) with explicit uncertainty, not a single black box. *Sci. Bull. 2026.*
- The most validated AI-and-traditional-medicine win is actually **ethnopharmacology and drug discovery** (the artemisinin lineage, venus Track 2), not bedside diagnosis.
- Honest evidence infrastructure: automated, **living grading** of integrative-medicine trials (venus Track 5).

---

## References

| # | Source | Venue / year |
|---|---|---|
| 1 | Tongue analysis system, multi-hospital validation | Front. Physiology, 2025 |
| 2 | TCM constitution-ID device, community deployment | China Daily, 2024 |
| 3 | BianCang TCM LLM | arXiv:2411.11027 |
| 4 | Syndrome-differentiation reasoning in LLMs | JMIR Med. Informatics, 2025 |
| 5 | TCM-BEST4SDT benchmark | arXiv:2512.02816 |
| 6 | CORE-Acu acupuncture CDSS | arXiv:2603.08321 |
| 7 | AI-guided acupuncture decision making (review) | Front. Medicine, 2026 |
| 8 | AI in traditional medicine: evidence, barriers, roadmap | Front. AI, 2025 |
| 9 | AI-driven TCM diagnosis: multimodal fusion + LLM | Science Bulletin, 2026 |
| 10 | AI in TCM: mechanism to real-world evidence to CDS | Chinese J. Natural Medicines, 2025 |
