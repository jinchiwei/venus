# talks/cph200c-ps3

Pset-aligned deliverable for **CPH 200C Problem Set 3** (Recent Advances in Deployed Clinical Models). The pset's only deliverable is a 5 to 15 min class presentation; this folder is the talk, drawn from the `venus` project.

Maps to pset **Topic 10** (additional clinical applications). Source pset: `arcadia/cph/cph200c/ps3/pset3.pdf`.

## Artifacts

| File | What it is |
|---|---|
| `venus-cph200c-ps3.pptx` | **The deck.** 17 slides, Jin-branded (build-pptx expressive mode, `bone` theme). Speaker notes are embedded in the PowerPoint notes pane (Presenter View). |
| `venus-cph200c-ps3_notes.pdf` | **Presenter handout.** One landscape page per slide: the slide image on top, that slide's notes below. The thing to rehearse from. |
| `slide-notes.md` / `slide-notes.pdf` | Standalone comprehensive notes (prose, per slide) plus full citations and an anticipated-questions section. Reading reference. |
| `talk.md` | Deck source markdown (YAML frontmatter + 4 sections). |
| `talk.md.layout.json` | build-pptx sidecar: handcrafted freeform code + per-slide `notes`. Commit alongside `talk.md` for reproducible re-renders. |
| `figures/` | Two analytical figures (`maturity_gradient.png`, `measurement_ladder.png`), matplotlib, Geist, brand colors. |

### Rebuild

```
# from skill dir, with the deepdream env + brew GTK libs on the dyld path
DYLD_LIBRARY_PATH=/opt/homebrew/lib python build.py \
  --input  .../talk.md \
  --output .../venus-cph200c-ps3.pptx
```
Re-render is deterministic from the sidecar (no `--shake`), and auto-emits the `_notes.pdf` handout. Regenerate figures with the script history in this folder's build, or `--shake` to reroll the whole layout. Requires `python-pptx`, `matplotlib`, `weasyprint` (deepdream env) and LibreOffice + poppler for the handout.

## Why this topic is viable (the deployed-AI check)

The user's constraint: a pset talk is only worth doing if there is *clinically deployed* AI at the East-West intersection. There is, verified 2026-05-29 via literature search:

- **Real deployment:** device-based TCM **tongue-diagnosis AI** (multi-hospital validation on 2,738 patients, Sichuan; constitution-ID device across 11 Guangzhou communities; consumer mini-programs). This is the genuine deployed footprint.
- **Pilot / pre-deployment:** TCM-specific LLMs for syndrome differentiation (BianCang, etc., with 2025 benchmarks like TCM-BEST4SDT) and acupuncture CDSS (CORE-Acu). Active research, limited bedside adoption, trust/black-box barriers.
- **Essentially nothing FDA-cleared** in the US. Deployment is concentrated in China (regulation + willingness to accept a soft ground truth).

So the honest framing is a **maturity gradient**, not a hype piece. The talk's methodological spine: most "success" is measured as agreement with expert annotations on a contested ground truth, not patient outcomes, which is exactly the deployed-clinical-AI failure mode the course cares about.

## Relation to venus tracks

This talk is venus **Track 5** (integrative care / evidence / policy) crossed with the **cross-cutting AI layer** (`docs/tracks.md`). It deliberately ends by pointing at **Track 2** (ethnopharmacology / drug discovery) as the higher-yield, more-validated AI-x-traditional-medicine frontier than bedside diagnosis.
