# venus — scope card

Autoresearch-style framing of the project. `/autoresearch` expects a scope + axes + target metric; this project is exploratory rather than a numerical sweep, so the "axes" here are research directions rather than candidate configurations.

## Scope text

```
Investigate whether fascia / the interstitium is the anatomical substrate
behind TCM meridians / acupoints / qi flow. Stake out where the 2026
evidence actually sits, identify the bleeding edge, and surface concrete
projects a medical-AI builder (radiomics, MCP-Obsidian, autoresearch
infra) could ship to push the field forward.
```

## Target metric

Not a numerical metric — this is a knowledge-synthesis project. The "success" condition is:

- A defensible 1-page position on what's solid, what's contested, what's wrong
- ≥3 concrete project ideas with a clear stack-to-task mapping
- ≥3 named bleeding-edge skills to learn with rationale + resources

## Axes (research directions)

These map roughly to "what subspaces of the field exist." Each axis is a place where you could iterate — gather more literature, run an experiment, prototype a tool.

| Axis | Levels | Why it matters |
|---|---|---|
| **Anatomical substrate** | fascia (Langevin/Stecco), interstitium (Theise), primo vascular system (Bonghan/Soh), perforator vessels (Ding), neural (Ma) | What is the *thing* meridians correspond to, if any? |
| **Imaging modality** | high-res ultrasound, US elastography, MR elastography, fascial DTI, MRI T1/T2, IR thermography, EIM | How do you measure fascia non-invasively, and what's the resolution ceiling? |
| **Mechanism class** | mechanotransduction (fibroblast cytoskeleton), neural reflex (PROKR2 → vagal-adrenal), fluid flow (interstitial), endocrine (HPA), psychological/placebo | What's the actual causal chain from needle insertion to clinical effect? |
| **Clinical endpoint** | chronic LBP, fibromyalgia, IBS, anxiety, oncology supportive care, sports recovery, peripheral neuropathy | Where does the evidence base look strongest for outcomes? |
| **AI/ML technique** | image segmentation, time-series ML on wearable sensors, multimodal fusion, knowledge graph + LLM, RAG over TCM corpora, foundation models | What modern tooling lets you make progress where prior efforts couldn't? |

## Novelty argument

Most existing literature is either (a) hardcore biomedicine ignoring TCM framing, or (b) integrative-medicine reviews that gesture at biomedicine without engaging it quantitatively. The **medical-AI-builder angle is underrepresented** — there's almost no published work that combines:

1. Modern foundation-model-quality medical imaging (TotalSegmentator-style fascia segmentation)
2. Multimodal wearable sensor fusion (HRV + EDA + thermography + fNIRS at acupoint regions)
3. LLM-driven knowledge graph bridging TCM concept vocabulary to anatomy/pathway vocabulary
4. Autonomous-research-loop infrastructure to iterate over the space

Each of those is something you already do or can do with light skill-up. Putting them together is a defensible, novel research direction.

## Confirm / launch decision

This is a research-notebook project, not an experimental sweep. No `/autoresearch` iteration loop. Treat the lit review as the "Step 2.5" output that informs whatever you decide to actually build next.

When you're ready to pick a concrete project to ship: see `docs/opportunities.md` for ranked options.
