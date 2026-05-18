# venus

*eastern/western medicine integration*

Research project investigating whether **fascia / the interstitium** is the missing anatomical substrate behind TCM concepts like meridians, acupoints, and qi flow — and what a medical-AI builder can do at the intersection.

Started **2026-05-15**. Structured the way `/autoresearch` would scaffold a project (`docs/` for plans/synthesis, `lit-review/` for retrieved literature + synthesis, `results/` for findings/figures, `exp/` gitignored for big artifacts).

## Scope

> "Recent NYT coverage suggests fascia / the interstitium may be the missing piece between Eastern (TCM, acupuncture, meridians, qi) and Western (anatomy, mechanotransduction, neural reflexes) medicine. Where does the evidence actually stand in 2026, what's the bleeding edge, and what could a medical-AI/radiomics/MCP-Obsidian builder concretely contribute?"

See `docs/scope.md` for the autoresearch-style scope card (target, axes, target metric, novelty argument).

## Status

Phase: **Lit review complete.** No iterations run yet — this is a sense-making project, not a model sweep, so the "axes" are research-direction proposals rather than a candidate queue.

## Read these in order

1. **`lit-review/lit-review.md`** — the synthesis. What's solid, what's contested, where the field is in 2026.
2. **`lit-review/papers.md`** — curated paper list with abstracts + DOIs (the source material).
3. **`docs/scope.md`** — autoresearch-style scope/target/axes for the project.
4. **`docs/opportunities.md`** — concrete project ideas mapped to your existing stack (radiomics ML, Obsidian + MCP, autoresearch loop) + bleeding-edge skills to learn.
5. **`docs/glossary.md`** — quick reference for fascia/TCM/imaging terms.
6. **`results/0_headline-summary.md`** — TL;DR if you only have 60 seconds.

## TL;DR (one paragraph)

The fascia-as-meridian hypothesis is **partially supported, partially contested**. The strongest anatomical evidence is Langevin's 80% acupoint-to-connective-tissue-plane correspondence (2002), the Stecco lab's 2025 unified fascial-system definition (four organs: superficial / deep / visceral / neural fascia), and Theise's interstitium (2018) re-conceived as fluid-filled spaces *within* fascia — synthesized in [Stecco et al. 2025](https://doi.org/10.1111/joa.14212) as one anatomical system. The strongest mechanistic evidence is Qiufu Ma's [Nature 2021 paper](https://doi.org/10.1038/s41586-021-04001-4) showing PROKR2-expressing sensory neurons in **deep hindlimb fascia** (not abdominal fascia) drive a vagal-adrenal anti-inflammatory axis — explaining body-region specificity of acupoints in modern molecular terms. **What's NOT supported**: that ancient meridian maps were drawn from anatomical observation (they came from cosmology), that acupoint electrical impedance is reliably distinct, or that the Primo Vascular System exists as a separate circulatory channel. **The honest 2026 framing**: fascia is a real, body-wide, mechanically and chemically active connective network; some acupoint effects map to fascial mechanotransduction + region-specific neural pathways; meridian lines themselves remain a mix of useful clinical heuristic, partial anatomical fit, and post-hoc rationalization. **Where AI helps**: high-resolution fascia segmentation on MRI/US, mechanotransduction biomarkers, multimodal wearables for vagal/autonomic correlates of acupoint stimulation — all of which slot directly into your existing radiomics + MCP + Obsidian workflow.

## Conventions

- All papers cited with DOI links (PubMed attribution required by the MCP tool).
- Dates are 2026-05-15 unless noted otherwise (lit-review run date).
- `exp/` is gitignored. `results/` is committed.
- This is a research notebook, not production code. Casual tone, dense content.
