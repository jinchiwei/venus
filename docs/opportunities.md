# Opportunities — what you can ship at this intersection

This is the "so what do I actually do with this" doc. Maps the literature onto **your specific stack**, then surfaces the bleeding-edge skills worth investing in.

**Projects are tagged by track** (see `docs/tracks.md`). Projects A–F came from the original fascia scope and cluster in **Track 1** (anatomical substrate) plus the cross-cutting AI layer; the **Cross-track projects** section adds ideas for Tracks 2–5. Track-1 claims are sourced in `lit-review/lit-review.md`.

## Your stack — what I see from this machine

Inferred from `/home/jkwei/arcadia/`, the global skills installed via superstack, and the structure of your existing repos. If anything's wrong, this is where the doc most needs editing.

- **Medical AI / radiomics:** brainlab projects for Alzheimer's (`ad`) and primary CNS lymphoma (`pcnsl`). The autoresearch SKILL.md references pyradiomics features, AUC/calibration figures, stratum-forest plots — you're doing oncology radiomics with proper ML hygiene.
- **Imaging modalities you have toolchains for:** MRI (clearly), likely structural + some functional/diffusion. Probably comfortable with DICOM, BIDS, monai or similar.
- **Knowledge automation:** `jkw_obs-brain` (Obsidian vault) with an `Autofeeder/` channel pulling daily paper feeds for meningioma, oakland-medical, paper-of-the-week. `jkw_obs-mcp` is an MCP server with PDF-to-raw tools, daily-review generator, learnings record. **You've built your own knowledge OS.** *(Update 2026-05-29: the `autofeeder` now also runs a broad `venus` profile — daily East-West medicine digest spanning all five tracks. Project D below is therefore partly already shipped; the remaining work is per-track tiering/classification, not the feed itself.)*
- **Research automation:** superstack/autoresearch loop, ScheduleWakeup-driven, with built-in lit-review classify+synthesize prompts. Deck/PDF/DOCX/XLSX branded builders. CSO/QA/design pipelines.
- **Affiliation:** curiedx.com — medical AI company, presumably with some clinical-data access and IRB pathway potential.
- **Side interests:** musidia/musegen (music gen), so generative modeling isn't foreign.

What you do **not** appear to have set up (correct me): biosignal wearables, sensor SDKs (Empatica, Movesense, Polar), specialty ultrasound or elastography pipeline, fascia anatomy datasets.

---

## Project ideas — ranked by leverage × novelty × tractability

### A. (Strong · Track 1) "Fasc-Atlas": a fascia-segmentation foundation model + open atlas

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

### B. (Strong · Track 1) Quantitative acupoint-to-fascial-plane correspondence study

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

### C. (Medium-strong · Tracks 1+3) Fascia US elastography as an imaging biomarker for chronic LBP / fibromyalgia response

**The pitch.** Most directly clinically actionable. Plantar / deep fascia elastography is reliable (Aguilar-Núñez 2023) and dynamic stretching changes fascia stiffness (Warneke 2024). For chronic LBP and fibromyalgia (both reasonably acupuncture-responsive), build a **radiomics-style classifier predicting treatment response from pre-treatment fascia stiffness maps**.

**Concrete:**
1. Pilot cohort at your clinical partner: pre/post acupuncture + sham-acupuncture, with pre-treatment US elastography of thoracolumbar fascia.
2. Extract radiomics features from elastography ROIs (you already have pyradiomics in autoresearch — point it at fascia ROIs instead of tumor ROIs).
3. Predict responder/non-responder. Calibration + ROC.
4. Use SHAP for interpretability — which fascia features are predictive? Stiffness heterogeneity? Anisotropy?

**Why this wins:** lowest barrier-to-entry — uses standard US, your existing radiomics pipeline, an existing clinical patient pool (chronic LBP is everywhere). Generates a translational clinical paper.

**Risk:** US operator variance. Mitigate with strict acquisition protocol and possibly automated US guidance.

---

### D. (Medium · all tracks — partly shipped) "FasciaFeed" → the broad venus autofeeder

**Status: partly shipped.** The original pitch was a narrow fascia/meridian channel. What actually got built is broader and better: the `venus` autofeeder profile (`arcadia/autofeeder/profiles/venus.toml`) — a daily East-West digest spanning all five tracks, bilingual (繁體中文 + English), with an evidence-first scoring rubric in the profile `narrative`. Outputs land in `arcadia/autofeeder/output/venus/`.

**Remaining work (the actual v2):**
1. **Per-track tagging.** Classify each surfaced item into Track 1–5 (currently one flat feed). Trivial LLM pass over the existing JSON outputs.
2. **Evidence-tier tagging (Track 2 especially).** Tag ethnopharmacology items as `mechanism-validated / in-silico-only / uncontrolled` — this is the single highest-value filter, because the feed is dominated by network-pharmacology noise (see Track 2 in `docs/tracks.md`).
3. **Vault sync.** Pipe the digest into `jkw_obs-brain` so it shows up in the daily review alongside meningioma/oakland-medical.
4. **High-impact flagging.** Auto-flag Nature/Science/NEJM/Lancet/Cell hits for immediate review.

**Why this wins:** the feed already runs forever for free; the remaining work is a classification layer that turns a firehose into a triaged, per-track instrument. This is also the seed for the **living evidence-grading** project (Cross-track G below).

**Risk:** trivial. The cost is daily LLM tokens (already being paid).

---

### E. (Medium, more ambitious · Track 3) Multimodal wearable for vagal-adrenal acupuncture dosing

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

### F. (Speculative, high upside · Tracks 2+3) TCM ↔ biomedical knowledge graph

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

## Cross-track projects (Tracks 2–5)

These open up now that venus isn't fascia-only. They lean on the LLM/RAG/knowledge-automation half of your stack rather than the imaging half — which means **lower barrier to entry** than the imaging projects above.

### G. (Strong · Track 2) Ethnopharmacology evidence-triage engine

**The pitch.** The Track-2 firehose (*J. Ethnopharmacology*, *Front. Pharmacol.*, *Chinese Medicine*) produces hundreds of "compound X → pathway Y → disease model Z" papers a month — but a large fraction stop at *in silico* network-pharmacology target lists with no wet-lab or clinical validation. **Nobody is grading this stream at scale.** Build an LLM classifier that tiers each paper into `mechanism-validated (in vivo/clinical) / in-silico-only / uncontrolled-anecdote`, extracts the (herb, compound, target, pathway, disease, evidence-tier) tuple, and writes a clean table.

**Concrete:** point it at the `venus` autofeeder JSON outputs you already have (20+ days archived). Few-shot the tier rubric. Validate against a hand-labeled set of ~50 papers. Output a sortable evidence table + a monthly "what actually validated this month" digest.

**Why this wins:** turns noise into signal in the highest-volume track; directly reusable for any drug-discovery scouting; the hand-labeled set + rubric is itself a publishable methods contribution ("automated evidence grading for ethnopharmacology").

**Risk:** LLM over-trusting abstract claims. Mitigate by grading on *study design* (does it report in-vivo/RCT data?) not on the authors' conclusions.

### H. (Medium-strong · Tracks 2+5) Compound→target→indication knowledge graph (the rigorous network pharmacology)

**The pitch.** Network pharmacology done *right*. Most papers build a one-off herb-compound-target graph and eyeball it. Instead, build a persistent KG linking traditional-formula compounds → ChEMBL/PubChem structures → known protein targets → Reactome pathways → clinical indications, with **held-out validation** (predict known drug-target edges, report AUC) before trusting novel edges. This is project F generalized from acupoint→pathway to herb→pathway.

**Stack:** scispacy/medspacy + LLM extraction, ChEMBL/PubChem/UMLS/Reactome, Neo4j or NetworkX, a GNN link-predictor. Your autoresearch loop sweeps the GNN configs.

**Risk:** entity-linking precision; data licensing for some chemical DBs.

### I. (Medium · Track 5) Living evidence dashboard for integrative medicine

**The pitch.** The integrative-RCT literature is where the *clinical* truth lives, and it's bottlenecked by the sham-control problem (`docs/tracks.md` §5). Build an LLM pipeline that extracts, for each integrative RCT: indication, modality, control type (active/sham/waitlist), blinding, N, effect size, registration status → a living, sortable evidence dashboard that makes the methodology quality visible at a glance. A "GRADE-lite, automated" view.

**Why this wins:** the honest-broker artifact the field lacks; surfaces where the evidence is real (pain, supportive oncology) vs. where it's weak; reusable framework for any clinical-evidence domain.

**Risk:** extraction accuracy on heterogeneous trial reporting; needs spot-check validation.

### J. (Medium · Track 4) Multimodal physiological signatures of mind-body states

**The pitch.** Same sensor stack as project E (HRV/EDA/temp/fNIRS), pointed at meditation / qigong / breathwork states instead of EA dosing. Question: is there a reproducible multimodal signature that distinguishes a trained-practitioner meditative state from rest, beyond generic relaxation? Honest null is publishable.

**Risk:** confounds (breathing rate drives HRV directly); needs careful controls. Lower novelty than E.

---

## Ranked recommendation

If you want **one project** to ship this quarter (lowest barrier, uses the half of your stack that's already running):
- **Project D v2 + Project G** — finish the per-track / evidence-tier classification layer on the `venus` autofeeder, then build the ethnopharmacology evidence-triage engine on top of the archived feed. Weekend-plus, and it makes every other track legible.

If you want **a research program** for the next 1-2 years (imaging-heavy, highest novelty):
- **Project A (Fasc-Atlas) → Project B (quantitative acupoint study) → Project C (clinical biomarker)** as a Track-1 stack. Each builds on the previous.

If you want **the moonshot**:
- **Project E (vagal closed-loop wearable)** — Track 3, the most plausible deployed/regulated device path, but find a hardware co-founder.

Track coverage of the recommendations: D/G (2,5 + all), A/B/C (1), E (3), H (2), I (5), J (4) — so the portfolio now spans all five tracks, not just fascia.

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
- **Pulse / tongue diagnosis classifiers via deep learning.** Crowded space, mostly mediocre work, low marginal contribution — *as a research project*. (Note: this is paradoxically the one corner of the East-West intersection with **actual clinical deployment**, largely in China — so it's worth *studying* for the pset / deployed-AI question even though it's not worth *building* another one of. See the deployed-AI note below / `talks/`.)
- **Yet-another LLM-summarizes-acupuncture-papers paper.** Specifically, don't write that paper unless you have something genuinely novel like the KG-based hypothesis edges from project F.
