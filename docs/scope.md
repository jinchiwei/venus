# venus — scope card

Autoresearch-style framing of the project. `/autoresearch` expects a scope + axes + target metric; this project is exploratory rather than a numerical sweep, so the "axes" here are research directions rather than candidate configurations.

> **Broadened 2026-05-29.** The original scope was fascia-only (see the bottom of this file for the archived v1 card). venus is now the full evidence-first East-West bridge; fascia is one of five tracks. The track map is `docs/tracks.md`.

## Scope text

```
Map where rigorous Western science validates, refutes, or illuminates
Eastern / traditional medicine in 2026 — across five tracks: (1) anatomical
substrate (fascia/interstitium ≈ meridians), (2) ethnopharmacology &
natural-product pharmacology, (3) neuromodulation & neuroimmune mechanisms,
(4) mind-body & placebo, (5) integrative clinical care, evidence & policy.
For each track, stake out what's solid / contested / wrong, and surface
concrete projects a medical-AI builder (radiomics, MCP-Obsidian, autoresearch
infra) could ship to push the bridge forward. Lens is evidence-first:
real science, including science that debunks a traditional claim.
```

## Target metric

Not a numerical metric — this is a knowledge-synthesis project. The "success" condition, per track:

- A defensible position on what's **solid / contested / wrong** (done for Track 1; mapped for Tracks 2–5 in `docs/tracks.md`).
- **≥1 concrete, stack-matched project idea per track**, ranked by leverage × novelty × tractability (`docs/opportunities.md`).
- A **living sensing layer** that keeps the map current with zero ongoing effort (the `venus` autofeeder feed — already running).

## Axes (research directions = the five tracks)

The primary axis is now **which track**. Each track is itself a subspace you could iterate within. The fascia-specific sub-axes (imaging modality, mechanism class, etc.) are preserved under Track 1.

| Axis (track) | Sub-levels | Why it matters |
|---|---|---|
| **1. Anatomical substrate** | fascia (Langevin/Stecco), interstitium (Theise), primo vascular system, perforator vessels (Ding), neural (Ma) | What is the *thing* meridians correspond to, if any? |
| **2. Ethnopharmacology** | single-compound mechanism, whole-formula, network pharmacology, drug-lead discovery, safety/herb-drug interaction | Which traditional remedies yield validated chemistry — and which are noise? |
| **3. Neuromodulation / neuroimmune** | vagal-adrenal (PROKR2), taVNS, EA waveform/dose, somatosensory-autonomic reflex | What's the causal chain from stimulation to systemic effect? |
| **4. Mind-body / placebo** | meditation/mindfulness, qigong/tai chi, breathwork, placebo neurobiology | Real mechanism vs. expectation + weak design? |
| **5. Integrative care / evidence** | integrative oncology/pain/mental health, RCT quality, sham-control methodology, NCCIH/WHO policy | Does combining systems improve *measured* outcomes? |
| **✷ AI/ML technique** (cross-cut) | segmentation, radiomics, multimodal sensor fusion, LLM+RAG, knowledge graph, foundation models, autoresearch loop | What modern tooling lets you make progress where prior efforts couldn't? |

### Track-1 sub-axes (preserved from v1)

| Sub-axis | Levels |
|---|---|
| Imaging modality | high-res US, US/MR elastography, fascial DTI, MRI T1/T2, IR thermography, EIM |
| Mechanism class | mechanotransduction, neural reflex (PROKR2→vagal-adrenal), fluid flow, endocrine (HPA), placebo |
| Clinical endpoint | chronic LBP, fibromyalgia, IBS, anxiety, oncology supportive care, sports recovery, neuropathy |

## Novelty argument

Most existing literature is either (a) hardcore biomedicine ignoring traditional framing, or (b) integrative-medicine reviews that gesture at biomedicine without engaging it quantitatively, or (c) a flood of network-pharmacology papers that stop at *in silico* target lists. The **medical-AI-builder angle is underrepresented across every track** — there's almost no published work that combines:

1. Foundation-model-quality medical imaging (fascia segmentation — Track 1).
2. LLM + RAG + knowledge graphs to triage and entity-link the ethnopharmacology firehose against ChEMBL/UMLS/Reactome (Track 2).
3. Multimodal wearable sensor fusion for closed-loop neuromodulation dosing (Track 3).
4. Autonomous-research-loop infrastructure to iterate over any of the above (cross-cutting).

Each is something you already do or can do with light skill-up. The bridge plus the builder stack is the defensible, novel position.

## Confirm / launch decision

This is a research-notebook project, not an experimental sweep. No `/autoresearch` iteration loop. The lit review (Track 1) + track map (Tracks 2–5) + the daily autofeeder are the "Step 2.5" outputs that inform whatever you decide to build next.

When ready to ship a concrete project: see `docs/opportunities.md` (ranked, now spanning all tracks).

---

## Archived — v1 scope card (fascia-only, 2026-05-15)

> Kept for provenance. Superseded by the broadened scope above.

```
Investigate whether fascia / the interstitium is the anatomical substrate
behind TCM meridians / acupoints / qi flow. Stake out where the 2026
evidence actually sits, identify the bleeding edge, and surface concrete
projects a medical-AI builder (radiomics, MCP-Obsidian, autoresearch
infra) could ship to push the field forward.
```

v1 target: a defensible 1-page position on the fascia hypothesis + ≥3 project ideas + ≥3 bleeding-edge skills to learn. **Achieved** — see `lit-review/lit-review.md`, which is now the Track 1 deep dive.
