---
title: "Slide Notes: Can AI Bridge East and West Medicine?"
subtitle: "Comprehensive per-slide notes for CPH 200C Problem Set 3"
author: "Jinchi Wei"
date: "2026-06-04"
---

# About these notes

Comprehensive notes for the deck `venus-cph200c-ps3.pptx`, one section per slide, in deck order. Each entry covers: what the slide shows, the substance behind it, the sources, and how to deliver or defend it. The talk is venus Track 5 (integrative clinical care) crossed with the cross-cutting AI layer. Target length is 5 to 15 minutes depending on group size; if short, cut the three Surface slides down to the one-line headline each.

The through-line of the whole talk: **deployed AI at the East-West intersection is real but narrow, and almost all of it lives in China.** The research literature is enormous; the deployed footprint is small. That gap, and why it exists, is the argument.

---

# Slide 1: Cover

**Shows.** Title "Can AI Bridge East and West Medicine?", subtitle "Deployed clinical AI at the integrative-medicine frontier", eyebrow "VENUS / CPH 200C PS3 / 2026".

**Say.** One sentence of framing: traditional and modern medicine have been treated as separate worlds, and the question for a deployed-models course is not whether they *should* merge but whether AI has actually shipped anything real at the seam. Set expectations that this is a survey with a point of view, not a hype reel.

---

# Slide 2: Section divider, Motivation

**Shows.** Navy section break, "Motivation", turquoise accent.

**Say.** Nothing or one beat. It signals the first arc: why this question is worth a clinical-AI audience's time.

---

# Slide 3: The question

**Shows.** Two setup sentences, then the core question in a large accent band, then three framing beats.

**Substance.** Two facts set up the tension. First, traditional and East-Asian medicine is not niche: it serves hundreds of millions and is formal health-system policy in China and Korea. Second, it is uniquely hard for AI because the inputs are subjective (tongue color, pulse quality, the TCM notion of a "pattern" or syndrome), the ground truth is contested (different practitioners disagree, and the framework itself is debated), and the evidence base is uneven.

The band states the actual question of the talk: **where has AI actually shipped in real clinics at this intersection?** The three beats narrow it: (1) this is the *deployed* question, not the research question; (2) we will judge by what works, what fails, and how success is measured; (3) there is a huge asymmetry between an enormous research literature and a tiny deployed footprint.

**Say.** Emphasize "deployed." A class on deployed clinical models should care about the gap between papers and practice, and this field has one of the widest such gaps in medicine.

---

# Slide 4: Why it matters

**Shows.** Four quadrants: Access, A hard test bed, A policy frontier, A cautionary case.

**Substance.**
- **Access.** AI triage or diagnosis is pitched as a way to extend scarce TCM expertise into community and rural clinics. This is the explicit selling point of the deployed Chinese systems, so it is the real-world driver, not a hypothetical.
- **A hard test bed.** Subjective, multimodal, weakly-labeled data is exactly the regime where mainstream clinical AI also struggles, so lessons here transfer outward.
- **A policy frontier.** This is not fringe: the WHO has a Traditional Medicine Strategy and the NIH funds it through NCCIH (currently directed by Helene Langevin). The regulatory split between China's NMPA and the US FDA largely explains what gets deployed where.
- **A cautionary case.** Black-box outputs judged against a contested ground truth is precisely where deployed clinical models go wrong, which makes this a useful warning case for the whole field.

**Say.** The fourth point is the bridge to the course's broader themes: this is a magnified version of a problem every deployed clinical model has.

---

# Slide 5: Section divider, What is deployed

**Shows.** Navy break, "What is deployed", section accent.

**Say.** Signal the shift from motivation to evidence. This is the survey core.

---

# Slide 6: Three surfaces, three maturities

**Shows.** The maturity-gradient figure (the deck's thesis visual) plus a short aside listing the three surfaces and their deployment status.

**Substance.** This is the spine of the talk. There are three places AI touches this field, and they are at very different maturities:
1. **Tongue / pulse / face diagnosis** (perception): genuine clinical and community deployment, almost entirely in China.
2. **TCM language models** (reasoning): many models and active benchmarking, but mostly pilot stage.
3. **Acupuncture decision support** (recommendation): prototypes and reviews, little real deployment.

The key visual claim: **deployment maturity decreases as you move from perception to reasoning to recommendation.** The harder the cognitive task and the softer the ground truth, the less has actually shipped.

**Say.** Spend the most time here and on Surface 1, because that is where the real deployment evidence lives. Tell the audience the rest of the section walks each surface top to bottom.

---

# Slide 7: Surface 1, tongue-diagnosis AI

**Shows.** A three-row ledger: Multi-hospital validation, Community rollout, Consumer scale, each with a citation.

**Substance.** This is the concrete answer to "is anything actually deployed." Yes:
- **Multi-hospital validation.** A device-based deep-learning tongue analysis system (dedicated imaging hardware with standardized capture, color correction, and segmentation) was validated on 2,738 patients across four Sichuan TCM hospitals (Front. Physiol. 2025).
- **Community rollout.** A TCM constitution-identification device, trained on tongue images labeled by TCM doctors, was deployed across 11 Guangzhou communities by late 2023 (China Daily 2024).
- **Consumer scale.** Tongue-photo mini-programs return a "health report" from a phone photo in under two minutes.

The unsung enabler is the **hardware**: controlled lighting and standardized capture. Uncontrolled phone photos are the main failure mode, so the device is doing a lot of the work.

**Say.** This is the slide that proves the talk is not vaporware. Note that "validation" here means agreement with expert labels on held-out data, which sets up the measurement critique later.

---

# Slide 8: Surface 2, TCM large language models

**Shows.** Three rows (Models, Reasoning, Benchmarks) with citations, plus an accent caveat band.

**Substance.** The signal here is maturing *evaluation*, not bedside deployment.
- **Models.** A wave of TCM-tuned LLMs aimed at syndrome differentiation (the TCM reasoning chain from pathogenesis to syndrome to suggested treatment): BianCang, Qibo, and the Zhongjing / HuatuoGPT family (arXiv:2411.11027).
- **Reasoning.** Method work specifically on teaching LLMs the TCM diagnostic reasoning process, scored against expert annotation (JMIR Med. Inform. 2025).
- **Benchmarks.** Dedicated benchmark suites now include content-safety and ethics tasks and have been run across 15 mainstream models (TCM-BEST4SDT, 2025).

The caveat band states the honest status: deployment is described as local or cloud tool integration, and real bedside adoption is limited.

**Say.** We are at the "build benchmarks and measure" stage, which is healthy but is not deployment. The trust and black-box barriers (Results section) explain why adoption lags the model count.

---

# Slide 9: Surface 3, acupuncture decision support

**Shows.** Two stacked cards (Neuro-symbolic CDSS, Reviews) on the left, a tall feature panel on the right ("The pattern that travels").

**Substance.** This is the earliest-stage surface.
- **Neuro-symbolic CDSS.** CORE-Acu (2026) pairs structured chain-of-thought with a knowledge-graph safety check that constrains unsafe recommendations.
- **Reviews.** 2025 to 2026 surveys frame AI-guided acupuncture point selection and outcome prediction as emerging and mostly pre-deployment.

The transferable idea (the feature panel): **when the ground truth is soft, builders bolt a knowledge-graph guardrail onto the model.** That design pattern generalizes to any high-uncertainty deployed system, which is why it is worth one slide even though almost nothing here is deployed.

**Say.** Keep this brief. The one durable takeaway is the safety-layer design pattern.

---

# Slide 10: Section divider, Results

**Shows.** Navy break, "Results", amber accent.

**Say.** Pivot from "what exists" to "does it work, and how do we know."

---

# Slide 11: What works, what does not

**Shows.** Two panels: WORKS (turquoise header) and DOES NOT YET (pink header), two points each.

**Substance.**
- **Works.** Narrow, standardized perception tasks with a capture device (tongue segmentation and classification), and constrained deployment with a TCM clinician in the loop (community screening, workload relief). The common thread: bounded task, controlled input, human oversight.
- **Does not yet.** Open-ended LLM diagnosis or prescription, where black-box output against a contested ground truth erodes clinician trust (Front. AI 2025 roadmap); and generalization, where cross-hospital and capture-condition distribution shift degrades performance.

**Say.** The split is clean and it is the rubric's "what works / how is success measured" beat. Be explicit that "works" here usually means a held-out F1 or accuracy versus expert labels, not a clinical-outcome trial. That is the field's core measurement weakness, which the next slide unpacks.

---

# Slide 12: How success is measured, and the catch

**Shows.** The validation-ladder figure (dominant, left) plus an aside: Typical metric, Rarely measured, and the catch in an amber panel. A footnote ties it to the sham-control problem.

**Substance.** This is the most important methodological point in the talk.
- **Typical metric.** Accuracy, F1, or AUC versus expert TCM annotations, sometimes inter-rater agreement.
- **Rarely measured.** Patient outcomes, prospective trials, calibration, real-world effectiveness.
- **The catch.** The label is another clinician's diagnosis inside a contested framework. High agreement with the expert is not the same as being right about the patient. The validation ladder shows the field clustered at the bottom rung (agreement with a label) and far from the top (patient outcomes in an RCT).

This mirrors the **sham-control problem** in acupuncture trials (venus Track 5): defining a good comparator is the hard part of the entire field, whether the comparator is a sham needle or an expert label.

**Say.** For a deployed-models audience, this is the punchline of the Results section: optimizing agreement with a soft label is fine for a bounded perception task with a device, and dangerous for an autonomous treatment recommender. Expect questions here; the validation ladder is the slide to linger on.

---

# Slide 13: Section divider, Conclusion

**Shows.** Navy break, "Conclusion", blueviolet accent.

**Say.** Move to synthesis.

---

# Slide 14: Takeaways

**Shows.** Three numbered bands (01, 02, 03), brand-color badges.

**Substance.**
1. Deployed AI at this intersection is **real but narrow and China-concentrated**, dominated by device-based tongue diagnosis; LLMs and acupuncture CDS are mostly pilots.
2. **China ships, the West publishes.** The asymmetry is driven by regulation and by who is willing to accept a soft ground truth. Almost nothing is FDA-cleared.
3. A pattern back to mainstream clinical AI: **standardize the input, keep a human in the loop, and add a safety constraint when the ground truth is soft.**

**Say.** Hit all three crisply. The middle one (ship vs publish) is the most quotable and is the answer to "why does deployment cluster in China."

---

# Slide 15: Promising next directions

**Shows.** Four arrow rows: Outcome-grounded metrics, Multimodal fusion, Drug discovery is the real win, Honest evidence infrastructure.

**Substance.**
- **Outcome-grounded metrics.** Move the field's metric from "agrees with the expert" to patient outcomes, prospective and registered.
- **Multimodal fusion.** Combine tongue, pulse, history, and labs with explicit uncertainty, rather than a single black box (Sci. Bull. 2026).
- **Drug discovery is the real win.** The most validated AI-and-traditional-medicine result is in ethnopharmacology and drug discovery (the artemisinin lineage; venus Track 2), not bedside diagnosis. Naming this reframes where the durable value has actually come from.
- **Honest evidence infrastructure.** Automated, living grading of integrative-medicine trials (venus Track 5).

**Say.** The third point is the deliberate twist: the flashy deployed diagnostics are not where AI plus traditional medicine has produced the most durable clinical value. That has come from compound discovery. Good place to hand to Q&A.

---

# Slide 16: References

**Shows.** A ten-row table, source and venue, weighted to the last year per the pset rubric.

**Say.** Leave it up during Q&A. If asked for the single strongest deployment claim, point to row 1 (the multi-hospital tongue system) and row 2 (the community rollout).

**Full citations.**
1. Deep learning-based automated tongue analysis system for assisted Chinese medicine diagnosis. Frontiers in Physiology, 2025. PMC12066954.
2. AI contributes to the modernization of TCM (constitution-ID device, 11-community deployment). China Daily, 2024.
3. BianCang: a TCM large language model. arXiv:2411.11027, 2024.
4. Evaluating and improving syndrome-differentiation thinking in LLMs. JMIR Medical Informatics, 2025 (e75103).
5. TCM-BEST4SDT: a benchmark for syndrome differentiation and treatment in LLMs. arXiv:2512.02816, 2025.
6. CORE-Acu: structured reasoning traces and knowledge-graph safety verification for acupuncture CDS. arXiv:2603.08321, 2026.
7. Artificial intelligence guided acupuncture decision making and treatment: a review. Frontiers in Medicine, 2026.
8. Artificial intelligence in traditional medicine: evidence, barriers, and a research roadmap for personalized care. Frontiers in AI, 2025.
9. AI-driven intelligentization of TCM diagnosis: multimodal fusion and large language models. Science Bulletin, 2026.
10. AI in TCM: from systems-biological mechanism discovery to real-world clinical evidence to personalized CDS. Chinese Journal of Natural Medicines, 2025.

---

# Slide 17: Closing

**Shows.** The branded closing slide.

**Say.** One-line close: the honest answer to the title question is "partly, and mostly in one place, for one task." Take questions.

---

# Anticipated questions

- **"Why is everything in China?"** Regulation (NMPA accepts device-based TCM diagnostics; the FDA has no pathway that fits a contested ground truth), plus a health system that already treats TCM as first-class, plus willingness to validate against expert labels.
- **"Is tongue-diagnosis AI actually good, or just deployed?"** It reports strong agreement with expert labels on held-out data with a controlled-capture device. Whether that improves patient outcomes is largely unmeasured. Deployed is not the same as validated against outcomes.
- **"What about the LLMs, surely they are the future?"** Many exist and benchmarking is maturing, but trust, the black-box problem, and the soft ground truth keep them at pilot stage. The safety-layer pattern from CORE-Acu is the most interesting near-term direction.
- **"Where is the real value then?"** Ethnopharmacology and drug discovery (artemisinin lineage), not bedside diagnosis. That is the higher-yield frontier and is venus Track 2.
