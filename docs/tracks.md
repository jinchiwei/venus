# venus — the five tracks

This is the map of the project. **venus is not a fascia project** — fascia is one of five tracks inside a larger question:

> Where does rigorous Western science actually validate, refute, or illuminate Eastern / traditional medicine in 2026 — and what can a medical-AI builder concretely contribute at that intersection?

The lens is **evidence-first** (the same lens as the `venus` autofeeder profile): real science applied to traditional practice, including science that *debunks* a traditional claim. Credulous "ancient wisdom" content and pure pharma-biomedicine-with-no-traditional-angle both fall outside scope.

Each track below is a subspace where the East-West bridge is being actively built or stress-tested. For every track: what it is, what's **solid** in 2026, what's **contested / wrong**, the **open questions**, the **AI/builder angle**, and where the **living literature** is (the `venus` autofeeder feed is the daily instrument — see `arcadia/autofeeder/output/venus/`).

| # | Track | One-line | Evidence maturity | Builder leverage |
|---|---|---|---|---|
| 1 | **Anatomical substrate** | Is fascia/interstitium the physical basis of meridians? | Medium-strong, contested | High (imaging) |
| 2 | **Ethnopharmacology** | Do traditional remedies yield validated drugs/mechanisms? | Strong (volume), uneven (quality) | Very high (ML + chem) |
| 3 | **Neuromodulation & neuroimmune** | How does acupuncture/EA act on nerves & immunity? | Strong mechanistic anchor | High (closed-loop, signals) |
| 4 | **Mind-body & placebo** | Do meditation/qigong/tai-chi/ritual have measurable mechanisms? | Medium, mechanism-light | Medium (multimodal) |
| 5 | **Integrative care, evidence & policy** | Does combining systems improve measured outcomes? | Mixed, methodology-bound | Medium (evidence synthesis) |
| ✷ | **AI/computational layer** (cross-cutting) | What can modern AI build across tracks 1–5? | Emerging | This is the project's edge |

---

## Track 1 — Anatomical substrate (fascia / interstitium / meridians)

**What it is.** The hypothesis that TCM meridians/acupoints correspond to a physical Western structure — most plausibly the **fascial system** (Stecco's four-organ definition) with its fluid-filled **interstitium** (Theise) as the viscous, hyaluronic-acid-rich layer.

**Solid (2026).** Fascia is a real, body-wide, mechanically and chemically active system ([Stecco et al. 2025, *J Anat*](https://doi.org/10.1111/joa.14212)). Mechanotransduction in fibroblasts is a plausible local mechanism for needling ([Langevin et al. 2001, *FASEB J*](https://doi.org/10.1096/fj.01-0015hyp)). Acupoint location specificity has a *neuroanatomical* basis (Track 3, Ma 2021). Fascia is now imageable non-invasively at clinical resolution (HFUS, elastography, muscle DTI).

**Contested / wrong.** That ancient meridian maps were drawn from anatomy (they came from cosmology + clinical observation — **disproven**). That acupoint electrical impedance is reliable for localization (it isn't — Kramer 2009). That the Primo Vascular System is a separate circulatory channel (reproducibility problem). Langevin's "80% correspondence" (2002) lacked a null distribution.

**Open questions.** Whole-body, *in vivo*, null-controlled acupoint↔fascial-plane correspondence. An open fascia imaging dataset at scale (doesn't exist).

**AI/builder angle.** The deepest in this repo: fascia segmentation foundation model ("Fasc-Atlas"), quantitative acupoint-correspondence study, fascia-elastography response biomarker. **This is the track the full lit review covers** → `lit-review/lit-review.md`.

**Living literature.** Feed keywords: `fascia`, `interstitium`, `meridian`, `connective tissue`. Note the daily feed shows this is a *small* slice of the real East-West research volume — which is exactly why venus shouldn't be scoped to it.

---

## Track 2 — Ethnopharmacology & natural-product pharmacology

**What it is.** The largest-by-volume bridge: traditional pharmacopeias (Chinese herbal medicine, Ayurveda, others) as a source of **validated bioactive compounds, mechanisms, and drug leads**. The archetype is **artemisinin** — Tu Youyou's reading of a 4th-century text on *qinghao* (sweet wormwood) → an antimalarial → the 2015 Nobel Prize in Medicine. The honest 2026 version of "ancient wisdom" is: *the plants were a screening library; modern pharmacology is the validation layer.*

**Solid (2026).** A continuous, high-volume stream of mechanistic studies isolating single compounds from traditional formulae and mapping them onto named molecular pathways — e.g., berberine (metabolic/oncology), triptolide, ginkgolides, salvianolic acids, andrographolide, platycodin/saponins. The dominant content in the `venus` feed is exactly this: compound → target → pathway → disease model, often with multi-omics + network-pharmacology backing. Ethnopharmacology is also where **negative/safety findings** are strongest: herb-drug interactions, heavy-metal/adulterant contamination, hepatotoxicity (e.g., aristolochic-acid nephropathy as the cautionary archetype).

**Contested / wrong.** "Whole-formula synergy is irreducible to chemistry" (mostly an excuse for under-powered studies). Network-pharmacology papers that stop at *in silico* target lists with no wet-lab or clinical validation (a large fraction of the volume — high noise). Single-arm "traditional remedy cured X" reports with no controls.

**Open questions.** Which traditional formulae actually contain the *next* artemisinin-class lead? Can AI compress the screen? How to separate the reproducible mechanistic wins from the network-pharmacology noise floor at scale?

**AI/builder angle.** Strong and underexploited here: (a) **LLM + RAG triage** of the ethnopharmacology firehose into "mechanistically validated / *in silico*-only / uncontrolled" tiers (the `venus` autofeeder already does a first-pass version of this); (b) compound→target prediction and traditional-corpus → ChEMBL/PubChem entity linking; (c) network-pharmacology done *rigorously* (graph ML over herb-compound-target-disease graphs with held-out validation). See `docs/opportunities.md` track-2 projects.

**Living literature.** Feed keywords: `ethnopharmacology`, `pharmacognosy`, `herbal medicine`, `botanical medicine`, `traditional Chinese medicine`. Primary feeds: *Journal of Ethnopharmacology*, *Frontiers in Pharmacology*, *Chinese Medicine (BMC)*.

---

## Track 3 — Neuromodulation & neuroimmune

**What it is.** How acupuncture / electroacupuncture (EA) actually act on the nervous and immune systems — the most *mechanistically mature* bridge, and the one most converging with mainstream **bioelectronic medicine** (vagus-nerve stimulation, neuroimmune reflexes).

**Solid (2026).** The field's anchor: [Liu et al. 2021, *Nature*](https://doi.org/10.1038/s41586-021-04001-4) (Qiufu Ma lab) — PROKR2 sensory neurons in **deep hindlimb fascia** (near ST36, *not* abdominal ST25) drive a vagal-adrenal anti-inflammatory axis; optogenetic stimulation is sufficient, ablation abolishes the EA effect. This is a falsifiable, replicated, molecular-level explanation for **body-region specificity of acupoints**. Adjacent and growing: transcutaneous auricular VNS (taVNS) trials, EA-waveform/polarity effects on nerve repair, EA for neuropathic pain via noradrenergic modulation — the feed surfaces these weekly.

**Contested / wrong.** That the vagal-adrenal axis is the *whole* story (pushback exists — He et al. 2023). That all "acupuncture" shares one mechanism (manual vs. electro vs. auricular are different interventions). Sham-control interpretation (Track 5).

**Open questions.** Closed-loop *dosing* of EA/taVNS to a measured autonomic target. Which clinical indications have a real neuroimmune mechanism vs. generic somatosensory/expectation effect.

**AI/builder angle.** High and concrete: **multimodal closed-loop wearable** (HRV + EDA + skin temp + fNIRS) titrating stimulation to the vagal-adrenal target Ma identified; ML decoding of stimulation state from EEG ([Yu et al. 2025, *IEEE JBHI*](https://doi.org/10.1109/JBHI.2025.3530922)). This is where TCM and bioelectronic medicine meet — and where deployed/regulated device work is most plausible.

**Living literature.** Feed keywords: `acupuncture`, `electroacupuncture`, `vagus nerve`, `neuroimmune`. Primary feeds: *Acupuncture in Medicine (BMJ)*, *Integrative Medicine Research*, *Frontiers in Neuroscience*.

---

## Track 4 — Mind-body & placebo

**What it is.** Meditation, mindfulness, qigong, tai chi, breathwork — and the neuroscience of **expectation, ritual, and placebo** that underlies much of traditional medicine's reported effect.

**Solid (2026).** Placebo and expectation produce *real*, measurable neurobiology (endogenous opioid/dopamine systems, descending pain modulation) — placebo is signal, not noise. Mind-body practices show reproducible autonomic and (more modestly) clinical effects in pain, anxiety, and stress; tai chi has reasonable evidence for balance/falls in older adults.

**Contested / wrong.** Most "mindfulness improves wellbeing" lifestyle claims rest on weak, unblinded, expectation-confounded designs — mechanism is usually thin. Effect sizes shrink as blinding and active controls improve.

**Open questions.** Separating specific mind-body mechanisms from generic relaxation + expectation. Dose-response and durability.

**AI/builder angle.** Medium: multimodal physiological signatures of meditative/qigong states (the same sensor stack as Track 3); NLP over the large, noisy mind-body trial literature to grade evidence quality automatically.

**Living literature.** Feed keywords: `meditation`, `mindfulness`, `qigong`, `tai chi`, `breathwork`, `placebo`, `mind-body`. Primary feeds: *Journal of Psychosomatic Research*, *J. Integrative & Complementary Medicine*.

---

## Track 5 — Integrative clinical care, evidence & policy

**What it is.** The clinical and policy layer: does *combining* conventional + traditional/complementary care improve measured outcomes? Integrative oncology, integrative pain, integrative mental health; the RCT/meta-analysis evidence base; the **sham-control methodology problem**; and institutional posture (NIH-NCCIH, WHO traditional-medicine strategy).

**Solid (2026).** The strongest *clinical* evidence is for **pain** (chronic low back pain, knee OA, headache) and several supportive-care indications (chemotherapy nausea, cancer-related fatigue) where acupuncture/integrative programs show benefit in RCTs and meta-analyses. Honest **null/negative** results for popular practices are high-signal and increasingly published. NCCIH (led by Helene Langevin) gives the field a credible US institutional home.

**Contested / wrong.** The **sham-acupuncture problem** — sham needling produces real biological effects, so "verum minus sham" *underestimates* the true effect; many Cochrane reviews are dated and apply sham controls inappropriately. This cuts both ways and is the central methodological debate. Also contested: integrative claims that outrun their evidence in oncology marketing.

**Open questions.** Better-than-sham controls. Which integrative *programs* (not single modalities) are cost-effective and for whom. Real-world effectiveness vs. trial efficacy.

**AI/builder angle.** Medium: automated **evidence-grading / living systematic review** over the integrative-medicine RCT stream (LLM extraction of design, blinding, control type, effect size → an honest evidence dashboard). This is also the track where the **pset question lives** — *are there clinically deployed AI models here?* See `talks/` (or the note in `docs/opportunities.md`) for the verdict.

**Living literature.** Feed keywords: `integrative medicine`, `complementary medicine`, `randomized controlled trial`, `systematic review`, `integrative oncology`, `whole-person care`. Primary feeds: *J. Integrative & Complementary Medicine*, *BMC Complementary Medicine & Therapies*, NIH-NCCIH news, PubMed integrative-RCT query.

---

## ✷ Cross-cutting — the AI / computational layer

This isn't a sixth domain; it's the **method that cuts through all five tracks** and is the actual reason venus exists for *this* builder (radiomics ML + MCP/Obsidian knowledge automation + autoresearch loop). Mapped to tracks:

| Capability | Serves tracks | Concrete |
|---|---|---|
| Medical image segmentation / foundation models | 1 | Fasc-Atlas; acupoint-correspondence imaging |
| Radiomics feature pipelines | 1, 3 | Fascia-elastography response biomarker |
| Multimodal biosignal fusion (HRV/EDA/temp/fNIRS) | 3, 4 | Closed-loop EA/taVNS dosing |
| LLM + RAG over noisy corpora | 2, 5 | Ethnopharmacology triage; living evidence grading |
| Knowledge graphs + entity linking | 2, 3 | TCM-concept ↔ pathway/gene graph; hypothesis edges |
| Autonomous research loop (`/autoresearch`) | all | Iterating any of the above |
| Daily feed instrument (`venus` autofeeder) | all | Already running — the project's sensing layer |

**The deployed-AI question (pset hook).** Most of the above is *research-stage*. The narrower question "is there **clinically deployed** AI at the East-West intersection?" is investigated in Track 5 / `talks/`. Short answer recorded there: the deployed activity that exists is concentrated in **TCM diagnostic AI and TCM-specific LLMs (largely China-based)** rather than in the integrative-care systems most of this repo studies.

---

## How to use this map

- Picking what to **build** → `docs/opportunities.md` (projects are now tagged by track).
- Going **deep** on Track 1 → `lit-review/lit-review.md` + `lit-review/papers.md`.
- Staying **current** across all tracks → the `venus` autofeeder feed (`arcadia/autofeeder/output/venus/`, daily).
- Unfamiliar **terms** → `docs/glossary.md`.
- The 60-second **TL;DR** → `results/0_headline-summary.md`.
