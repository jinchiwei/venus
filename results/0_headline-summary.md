# Headline summary — venus lit review (2026-05-15)

**60-second read.**

## The claim

NYT-ish framing: fascia / the interstitium is the missing anatomical substrate for TCM concepts like meridians, acupoints, and qi flow — bridging Eastern and Western medicine.

## Where the evidence actually sits in 2026

| Hypothesis | Evidence strength | Verdict |
|---|---|---|
| Fascia = anatomical substrate of meridians | Strong-medium | Mostly supported; some replications weaker than 80% |
| Interstitium = "missing organ" | Strong (structure), weak (meridian link) | Real anatomical finding, oversold to popular press |
| Mechanotransduction via fibroblasts = local mechanism | Strong | Replicated, plausible, mechanistic |
| PROKR2 deep-fascia neurons → vagal-adrenal axis (acupoint specificity) | **Very strong** | Ma 2021 *Nature*. Optogenetic causality. The field's anchor. |
| Primo Vascular System (Bonghan ducts) | Weak | Reproducibility problem; treat with skepticism |
| Acupoint electrical impedance | Weak | Not reliable enough for localization |
| Ancient meridian maps were drawn from anatomy | **Disproven** | They came from cosmology + clinical observation |

## The honest framing

Fascia is real, body-wide, mechanically active, and the best 2026 candidate for the anatomical substrate behind many acupuncture effects. **Ancient meridian maps weren't drawn from anatomical observation**, but they encode enough clinically useful regional information that they correlate non-randomly with real connective-tissue + innervation structure. The field has a proper mechanistic anchor (Ma 2021) for body-region specificity, and a proper anatomical framework (Stecco 2025) for fascia as a system.

## What you could build (in order of priority)

1. **Fasc-Atlas** — open foundation model for fascia segmentation across the body. Nobody has shipped this. Direct extension of your radiomics work.
2. **Quantitative acupoint-to-fascial-plane correspondence study** — Langevin 2002 with modern tools, in vivo, with a proper null. The headline empirical question of the field.
3. **Fascia US elastography biomarker for chronic LBP/FM treatment response** — clinical translation path, uses your radiomics stack on a new tissue.
4. **FasciaFeed** — extend your Obsidian Autofeeder with a fascia/meridian channel. Weekend ship.
5. **Multimodal vagal-adrenal closed-loop wearable** — moonshot. Bioelectronic dosing using the Ma 2021 target. Hardware partner needed.
6. **TCM ↔ biomedical knowledge graph** — LLM tool-use + biomedical entity linking + Neo4j. Sits at the LLM-agentic-medicine bleeding edge.

## Bleeding-edge skills worth investing in

1. Fascia-specific imaging (HFUS, elastography, fascial DTI)
2. Foundation models for medical imaging (MONAI Auto3DSeg, SAM-Med2D, TotalSegmentator)
3. Multimodal biosignal sensor fusion (NeuroKit2, LSL, Empatica/Polar SDKs)
4. Mechanotransduction / ECM biology (just enough to read papers fluently)
5. Biomedical knowledge graphs + LLM-driven entity linking (PrimeKG, scispacy, RAG patterns)

## Where to read next

- For depth: `lit-review/lit-review.md`
- For the source papers: `lit-review/papers.md`
- For project specifics: `docs/opportunities.md`
- For unfamiliar terms: `docs/glossary.md`
- For the autoresearch-style scope card: `docs/scope.md`
