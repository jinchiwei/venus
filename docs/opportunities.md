# Opportunities — what you can ship at this intersection

This is the "so what do I actually do with this" doc. Maps the literature (see `lit-review/lit-review.md`) onto **your specific stack**, then surfaces the bleeding-edge skills worth investing in.

## Your stack — what I see from this machine

Inferred from `/home/jkwei/arcadia/`, the global skills installed via superstack, and the structure of your existing repos. If anything's wrong, this is where the doc most needs editing.

- **Medical AI / radiomics:** brainlab projects for Alzheimer's (`ad`) and primary CNS lymphoma (`pcnsl`). The autoresearch SKILL.md references pyradiomics features, AUC/calibration figures, stratum-forest plots — you're doing oncology radiomics with proper ML hygiene.
- **Imaging modalities you have toolchains for:** MRI (clearly), likely structural + some functional/diffusion. Probably comfortable with DICOM, BIDS, monai or similar.
- **Knowledge automation:** `jkw_obs-brain` (Obsidian vault) with an `Autofeeder/` channel pulling daily paper feeds for meningioma, oakland-medical, paper-of-the-week. `jkw_obs-mcp` is an MCP server with PDF-to-raw tools, daily-review generator, learnings record. **You've built your own knowledge OS.**
- **Research automation:** superstack/autoresearch loop, ScheduleWakeup-driven, with built-in lit-review classify+synthesize prompts. Deck/PDF/DOCX/XLSX branded builders. CSO/QA/design pipelines.
- **Affiliation:** curiedx.com — medical AI company, presumably with some clinical-data access and IRB pathway potential.
- **Side interests:** musidia/musegen (music gen), so generative modeling isn't foreign.

What you do **not** appear to have set up (correct me): biosignal wearables, sensor SDKs (Empatica, Movesense, Polar), specialty ultrasound or elastography pipeline, fascia anatomy datasets.

---

## Project ideas — ranked by leverage × novelty × tractability

### A. (Strong) "Fasc-Atlas": a fascia-segmentation foundation model + open atlas

**The pitch.** Nobody has shipped a TotalSegmentator-style model for the fascial system. The 2025 Stecco unified definition (four organs: superficial, deep musculoskeletal, visceral, neural fascia) gives you the label schema. Existing CNN segmentation work (Stewart 2024, Roach 2024) covers muscle and tensor fascia lata with Dice >0.9 — extending to broader fascia is technically tractable.

**Concrete v1:**
1. Pick an anatomical region (start narrow — e.g., lower leg, given it's the most-studied in the meridian-overlap literature).
2. Pull public MRI datasets (UK Biobank if you have access, OAI for the knee, Stanford MRNet, RadImageNet). Filter to relevant sequences (T1, T2, possibly DTI).
3. Annotate fascial planes per Stecco's four-organ schema on a small seed set (or pay a clinical anatomist — Schleip's Fascia Research Group in Munich might collaborate).
4. Train V-Net / 3D nnUNet baselines. Compare to MONAI Auto3DSeg.
5. Release model + atlas as an open resource.

**Why this wins:**
- You already do segmentation; this is a domain pivot, not a methodology pivot.
- Open-source release = field-defining contribution. Nobody owns this niche yet.
- Bridges directly into project B (acupoint overlay) and C (clinical biomarker).
- Plausible NCCIH funding given Langevin is the director.

**Risk:** annotation cost is the bottleneck. Mitigate with semi-supervised + foundation-model fine-tuning (start from SAM/SAM-Med2D and prompt-segment from sparse keypoints).

**Stack:** PyTorch + MONAI + nnUNet. Your autoresearch loop is perfect for sweeping architectures × loss × input modalities.

---

### B. (Strong) Quantitative acupoint-to-fascial-plane correspondence study

**The pitch.** Langevin 2002's "80% correspondence" was on serial postmortem arm sections. Twenty-four years later, with MRI + a Fasc-Atlas (project A) + the WHO Standard Acupuncture Point Locations atlas, you can do the **whole body, in vivo, with a proper null distribution** — and answer the question quantitatively for the first time in modern terms.

**Concrete:**
1. Use Fasc-Atlas to segment fascial planes on N MRI scans.
2. Register WHO acupoint locations to each subject (atlas-to-subject deformable registration via SimpleITK or ANTs).
3. For each acupoint, measure distance to nearest fascial plane.
4. Generate a null distribution: 100k randomly placed "control points" within the same body region.
5. Compute the acupoint-to-fascial-plane distance distribution vs. the null.
6. Stratify by meridian (some meridians may correspond better than others — Stomach/Gallbladder in lower limb appear strongest per Bauer 2019).

**Why this wins:** it's the **headline empirical question** of the whole field and nobody has answered it with modern tools. Could land in *eLife*, *NeuroImage*, possibly *Nature Communications* if the effect is real and clean.

**Risk:** if the null is well-constructed, the effect might disappear. That's still a publishable, important null result — and it's the answer the field actually needs.

---

### C. (Medium-strong) Fascia US elastography as an imaging biomarker for chronic LBP / fibromyalgia response

**The pitch.** Most directly clinically actionable. Plantar / deep fascia elastography is reliable (Aguilar-Núñez 2023) and dynamic stretching changes fascia stiffness (Warneke 2024). For chronic LBP and fibromyalgia (both reasonably acupuncture-responsive), build a **radiomics-style classifier predicting treatment response from pre-treatment fascia stiffness maps**.

**Concrete:**
1. Pilot cohort at your clinical partner: pre/post acupuncture + sham-acupuncture, with pre-treatment US elastography of thoracolumbar fascia.
2. Extract radiomics features from elastography ROIs (you already have pyradiomics in autoresearch — point it at fascia ROIs instead of tumor ROIs).
3. Predict responder/non-responder. Calibration + ROC.
4. Use SHAP for interpretability — which fascia features are predictive? Stiffness heterogeneity? Anisotropy?

**Why this wins:** lowest barrier-to-entry — uses standard US, your existing radiomics pipeline, an existing clinical patient pool (chronic LBP is everywhere). Generates a translational clinical paper.

**Risk:** US operator variance. Mitigate with strict acquisition protocol and possibly automated US guidance.

---

### D. (Medium) "FasciaFeed": extend your Obsidian Autofeeder to a fascia/meridian channel

**The pitch.** Pure infrastructure win. You already have an Autofeeder for meningioma + oakland-medical + paper-of-the-week. Add a `Autofeeder/fascia-meridian/` channel that:

1. Runs a daily PubMed query for new fascia/meridian/interstitium/electroacupuncture papers (you have the MCP tool wired up).
2. Classifies abstracts with an LLM into the five hypothesis tiers from `lit-review.md`.
3. Writes a daily markdown summary into the vault.
4. Flags high-impact papers (Nature/Science/NEJM/PNAS hits) for immediate review.

**Concrete:** extend `jkw_obs-mcp` with a `fascia-autofeed` tool. Use the lit-review.md tier definitions as the classification rubric. Reuse the prompts/lit-review-classify.md template from autoresearch.

**Why this wins:** ships in a weekend. Then runs forever, keeping your knowledge base current with zero ongoing effort.

**Risk:** trivial. The cost is daily LLM tokens.

---

### E. (Medium, more ambitious) Multimodal wearable for vagal-adrenal acupuncture dosing

**The pitch.** Ma 2021 *Nature* gave us a real, biological target: the vagal-adrenal axis activated via PROKR2 sensory neurons in deep fascia. **Closed-loop wearable** that titrates electroacupuncture (or transcutaneous electrical nerve stimulation) intensity based on real-time HRV + EDA + peripheral skin temperature + possibly fNIRS.

**Concrete:**
1. Off-the-shelf hardware: Polar H10 chest strap (HRV gold standard) + Empatica E4 (EDA, temperature) + cheap Arduino-based TENS unit.
2. Build the multimodal sensor fusion stack — synchronize streams, extract HRV (RMSSD, pNN50, HF/LF), EDA features, etc.
3. Reinforcement-learning loop or simpler PID controller: stimulate at ST36, measure vagal-tone response, adjust intensity.
4. Pilot in healthy volunteers; later RCT in chronic-pain or anxiety cohort.

**Why this wins:** novel device-class. Plausible IP. Bridges TCM and modern bioelectronic medicine. NCCIH or DARPA bio-electronic-medicine money.

**Risk:** highest. Requires hardware, IRB, harder clinical translation. Probably needs a co-founder with hardware/regulatory experience. But the prize is the biggest.

**Stack:** Python + PyTorch for the model side, MicroPython or Arduino for hardware. The signal-processing tools are well-trodden.

---

### F. (Speculative, high upside) TCM ↔ biomedical knowledge graph

**The pitch.** Most TCM corpora (classical texts, herb databases, modern reviews) aren't entity-linked to biomedical ontologies (UMLS, MeSH, Gene Ontology, Reactome, PrimeKG). LLMs in 2026 are good enough to extract entity-relation tuples from semi-structured text reliably.

**Concrete:**
1. Pick a focused subdomain: e.g., **acupuncture point → reported clinical effect → plausible molecular pathway**.
2. Pull WHO acupoint atlas + Ma 2021 + Cai 2017 (fMRI review) + recent meta-analyses.
3. Use an LLM (Claude with tool use) to extract triples (`ST36 → reduces → systemic_inflammation`, `via → PROKR2_vagal_adrenal_axis`).
4. Link entities to UMLS CUIs + Reactome pathways where possible.
5. Build a queryable graph (Neo4j or just NetworkX + a small UI).
6. Use the graph to surface **novel hypothesis edges** (the LLM-graph hybrid does this well — see recent work on hypothesis generation in biomedical KGs).

**Why this wins:** sits at the intersection of LLM tool use, biomedical knowledge graphs, and an underexplored corpus. Could be the substrate for an entire research program.

**Risk:** LLM hallucination in entity linking. Use retrieval-grounded extraction (RAG over the source PDFs) and human verification of edges before they enter the graph.

---

## Ranked recommendation

If you want **one project** to ship this quarter:
- **Project D (FasciaFeed)** — weekend build, then take a longer look.

If you want **a research program** for the next 1-2 years:
- **Project A (Fasc-Atlas) → Project B (quantitative acupoint study) → Project C (clinical biomarker)** as a stack. Each builds on the previous.

If you want **the moonshot**:
- **Project E (vagal closed-loop wearable)** — but find a hardware co-founder.

---

## Bleeding-edge skills to learn

Roughly ordered by ROI for the project above. Most of these have great open-source learning paths in 2026.

### 1. Fascia-specific imaging modalities
- **High-frequency musculoskeletal ultrasound** (15-22 MHz linear probe imaging of superficial structures).
- **US strain elastography + shear-wave elastography** — Aixplorer or Canon Aplio rigs, or affordable Clarius wireless probes.
- **MR elastography (MRE)** — fascia application is nascent.
- **Diffusion tensor imaging applied to muscle/fascia** (not brain DTI, which is what most tutorials cover).

**Resources:** Stecco's *Functional Atlas of the Human Fascial System* (book). Robert Schleip's Fascia Research Society proceedings. Carla Stecco's YouTube lectures.

### 2. Foundation models for medical imaging
- **MONAI Auto3DSeg, SAM-Med2D, BiomedCLIP, MedSAM** — fine-tuning these for fascia segmentation is the obvious lift.
- **TotalSegmentator** as the gold-standard reference architecture for body-wide anatomy segmentation. Look at how it's structured; that's the design pattern for Fasc-Atlas.
- **nnUNet v2** still the workhorse for medical segmentation.

**Resources:** MONAI tutorials, the nnUNet GitHub, Project MONAI's bootcamp recordings.

### 3. Multimodal biosignal sensor fusion
- **HRV time-domain + frequency-domain feature extraction** (NeuroKit2 is the standard library).
- **EDA decomposition into tonic + phasic components** (Ledalab / cvxEDA).
- **Real-time stream synchronization** across heterogeneous sources (LSL — Lab Streaming Layer — is the academic standard).
- **fNIRS for cortical hemodynamics** if you go deeper (NIRSToolbox).

**Resources:** NeuroKit2 docs are excellent. The Empatica E4 SDK + Polar SDK. LSL tutorials.

### 4. Mechanotransduction / ECM cell biology (read-up, not skill-up)
- Just enough to read papers and not say embarrassing things. Cytoskeletal remodeling, integrin signaling, fibroblast YAP/TAZ pathways.
- **Resources:** any cell-biology review on mechanotransduction from the past 3 years. Lance Munn / Don Ingber labs.

### 5. Biomedical knowledge graphs + entity linking
- **UMLS Metathesaurus, MeSH, SnomedCT** — the vocabulary layer.
- **PrimeKG, Hetionet, BIKG** — existing biomedical KGs to build on / link into.
- **scispacy + medspacy** for biomedical NER. **LLM + RAG** for relation extraction.
- **Neo4j or Memgraph** for the query layer.

**Resources:** PrimeKG paper + GitHub. Stanford BMI / Marinka Zitnik's KG work.

### 6. LLM-as-research-assistant patterns (you already do this; refine)
- **Tool-use orchestration** with Claude — your MCP server is already this pattern, push it further.
- **Retrieval-augmented hypothesis generation** — feed an LLM a curated graph slice + ask for novel edges, verify against literature.
- **Critique-and-revise loops** for paper synthesis (your existing autoresearch lit-review prompts are a great seed).

**Resources:** Anthropic's tool-use cookbook. The recent agentic-medicine papers (Med-PaLM 2, Med-Agent-Bench).

---

## What I'd do if I were you (90-day plan, autoresearch-style)

| Week | Phase | Deliverable |
|------|-------|-------------|
| 1 | Sharpen | Read Stecco 2025 + Ma 2021 + Langevin 2002 + Theise 2018 in full. Update `lit-review.md` with anything you find missing. |
| 2 | Ship project D | FasciaFeed live in your Obsidian vault. Daily fascia/meridian paper digest. |
| 3-4 | Scope project A | Pull MRI datasets you have access to, audit available labels, identify the smallest viable region (lower leg recommended). |
| 5-8 | Build project A v0 | Fine-tune SAM-Med2D or nnUNet on hand-labeled fascia in lower leg. Target Dice ≥0.85 on superficial + deep fascia segmentation. |
| 9-10 | Prototype project B | Register WHO acupoints to subject MRI for ~10 subjects. Compute distance distribution vs. null. **The headline number.** |
| 11-12 | Write & decide | If the project B number is interesting (effect size > random), pursue this as a paper + extend Fasc-Atlas. If it's null, pivot to project C (clinical biomarker) where the path is more pragmatic. |

This is the kind of plan `/autoresearch` would happily wrap. If you want to actually launch it as a managed loop, the wrapping is straightforward — though for human-paced research this is probably better run as a `/loop`-style weekly check-in than a `/autoresearch` autonomous sweep.

---

## What to NOT pursue

- **PVS / Bonghan ducts.** Real risk of going down a rabbit hole into a literature that doesn't reproduce well outside its home journals. If you find evidence in your imaging data, fine — but don't start there.
- **Direct meridian-as-acupoint-impedance work.** The signal is too weak and drifty (Kramer 2009).
- **Pulse / tongue diagnosis classifiers via deep learning.** Crowded space, mostly mediocre work, low marginal contribution.
- **Yet-another LLM-summarizes-acupuncture-papers paper.** Specifically, don't write that paper unless you have something genuinely novel like the KG-based hypothesis edges from project F.
