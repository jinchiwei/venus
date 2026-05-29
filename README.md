# venus

*eastern/western medicine integration*

Research project mapping where rigorous Western science actually **validates, refutes, or illuminates** Eastern / traditional medicine in 2026 — and what a medical-AI builder can concretely contribute at that intersection.

The lens is **evidence-first**: real science applied to traditional practice, *including* science that debunks a traditional claim. Not a wellness / supplement feed. (Same lens as the `venus` autofeeder profile in `arcadia/autofeeder/`, which is venus's daily sensing layer.)

Started **2026-05-15** as a fascia-only lit review; **broadened 2026-05-29** into the full East-West bridge. Structured the way `/autoresearch` scaffolds a project (`docs/` for the map/scope/opportunities, `lit-review/` for retrieved literature + synthesis, `results/` for findings, `exp/` gitignored for big artifacts).

## The five tracks

venus is **not** a fascia project — fascia is one track of five. See **`docs/tracks.md`** for the full map.

1. **Anatomical substrate** — is fascia / the interstitium the physical basis of meridians? *(the original lit review; still the deepest track here)*
2. **Ethnopharmacology** — do traditional pharmacopeias yield validated compounds, mechanisms, and drugs? *(the artemisinin archetype; largest by research volume)*
3. **Neuromodulation & neuroimmune** — how do acupuncture / electroacupuncture act on nerves & immunity? *(the most mechanistically mature bridge — Ma 2021 Nature)*
4. **Mind-body & placebo** — do meditation / qigong / tai-chi / ritual have measurable mechanisms?
5. **Integrative care, evidence & policy** — does combining systems improve measured outcomes? *(where the sham-control problem and the "deployed clinical AI" question live)*

Cutting across all five: **the AI / computational layer** — segmentation, radiomics, multimodal biosignals, LLM+RAG, knowledge graphs, the autoresearch loop. That's the project's actual edge for a radiomics + MCP/Obsidian builder.

## Status

- **Track 1 (fascia):** lit review complete (`lit-review/`). Defensible position on what's solid / contested / wrong.
- **Tracks 2–5:** mapped in `docs/tracks.md`; living literature tracked daily by the `venus` autofeeder. No standalone deep lit review yet — these are sense-making + opportunity-scoping, not model sweeps.
- **Deliverable:** `talks/cph200c-ps3/` — a CPH 200C pset talk ("Can AI Bridge East and West Medicine?") on *clinically deployed* AI at the intersection (Track 5 × the AI layer). Buildable to a deck via `/build-pptx`.
- This is a research notebook, not production code. No `/autoresearch` iteration loop has been run.

## Read these in order

1. **`docs/tracks.md`** — the map. The five tracks: what's solid, what's contested, the AI angle for each. **Start here.**
2. **`results/0_headline-summary.md`** — 60-second TL;DR across all tracks.
3. **`docs/opportunities.md`** — concrete projects to ship, tagged by track + mapped to your stack.
4. **`docs/scope.md`** — autoresearch-style scope/target/axes for the project.
5. **`lit-review/lit-review.md`** — the deep dive (Track 1, anatomical substrate). The most rigorous synthesis in the repo.
6. **`lit-review/papers.md`** — curated paper list with abstracts + DOIs (Track 1 source material).
7. **`docs/glossary.md`** — quick reference for fascia / TCM / ethnopharmacology / imaging / sensor terms.

## TL;DR (one paragraph)

There is no single "missing piece" linking East and West — there are **five distinct bridges at very different maturities.** The **mechanistic anchor** is neuroimmune: Qiufu Ma's [Nature 2021 paper](https://doi.org/10.1038/s41586-021-04001-4) shows PROKR2 sensory neurons in deep fascia near ST36 drive a vagal-adrenal anti-inflammatory axis — a falsifiable, replicated explanation for acupoint specificity that converges with mainstream bioelectronic medicine. The **highest-volume bridge** is ethnopharmacology: traditional pharmacopeias as a screening library, validated compound-by-compound (artemisinin is the archetype), though most of the daily literature is network-pharmacology noise that never reaches wet-lab or clinical validation. The **anatomical-substrate** story (fascia/interstitium ≈ meridians) is partially supported (Stecco's 2025 unified fascial-system definition; Langevin's connective-tissue work) and partially oversold (meridian maps came from cosmology, not dissection; impedance and the Primo Vascular System don't hold up). **Mind-body/placebo** is real neurobiology wrapped in mostly weak trial designs. **Integrative clinical care** has its strongest evidence in pain and supportive oncology, bottlenecked by the sham-control problem. **Where AI helps**, by track: fascia segmentation + acupoint-correspondence imaging (1); LLM/RAG triage and knowledge graphs over the ethnopharmacology firehose (2); multimodal closed-loop EA/taVNS dosing (3); physiological signatures of mind-body states (4); automated living evidence-grading (5) — all of which slot into an existing radiomics + MCP + Obsidian + autoresearch workflow.

## Conventions

- All Track-1 papers cited with DOI links (PubMed attribution required by the MCP tool). New claims in `docs/tracks.md` for tracks 2–5 point to the autofeeder feed as the living source rather than inventing citations.
- Dates are 2026-05-15 (original fascia lit-review run) unless noted; broadening pass 2026-05-29.
- `exp/` is gitignored. `results/` is committed.
- Casual tone, dense content. A research notebook, not a deliverable.
