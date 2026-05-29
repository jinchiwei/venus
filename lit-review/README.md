# lit-review/

Retrieved literature + synthesis for venus.

**Important:** this folder is a **deep dive on Track 1 only** (the anatomical-substrate hypothesis — fascia/interstitium ≈ meridians). It is the most rigorous part of the repo because it was the project's original (fascia-only) scope. venus has since broadened to five tracks (`docs/tracks.md`); tracks 2–5 are mapped but don't have a standalone deep review yet.

## Files

- **`lit-review.md`** — the Track 1 synthesis. Five competing anatomical hypotheses, evidence tiers, what skeptics get right, what the field got right, 2026 honest framing, open questions. The Ma 2021 vagal-adrenal section (§1e) is shared with **Track 3** (neuromodulation/neuroimmune).
- **`papers.md`** — curated source list with abstracts + DOIs. Tiered by hypothesis, plus an ML-touching-acupuncture section.

## Where the other tracks' literature lives

| Track | Literature source |
|---|---|
| 1 — Anatomical substrate | **here** (`lit-review.md` + `papers.md`) |
| 2 — Ethnopharmacology | `venus` autofeeder feed (the daily firehose) + `docs/tracks.md` §2 |
| 3 — Neuromodulation / neuroimmune | partly here (§1e, §5) + autofeeder feed + `docs/tracks.md` §3 |
| 4 — Mind-body / placebo | autofeeder feed + `docs/tracks.md` §4 |
| 5 — Integrative care / evidence | autofeeder feed + `docs/tracks.md` §5 |

The `venus` autofeeder profile (`arcadia/autofeeder/profiles/venus.toml`) is the living instrument; daily outputs are in `arcadia/autofeeder/output/venus/`. If/when a track warrants its own deep review, add `lit-review-<track>.md` here following the `lit-review.md` template.

## Citation hygiene

The PubMed MCP tool requires attributing retrieved facts to PubMed with DOI links. `papers.md` is the source of truth for Track 1 citations — copy DOIs from there. New claims for tracks 2–5 should cite specific papers when added; until then `docs/tracks.md` points to the feed rather than inventing citations.
