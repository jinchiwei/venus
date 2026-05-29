# Headline summary — venus (East-West medicine bridge)

**60-second read.** Broadened 2026-05-29 from the original fascia-only summary (archived below).

## The framing

There is no single "missing piece" linking Eastern and Western medicine. There are **five distinct bridges at very different maturities.** venus maps all five with an evidence-first lens (real science, including science that debunks a traditional claim) and asks, per track, what a medical-AI builder can ship. Full map: `docs/tracks.md`.

## The five tracks at a glance

| # | Track | What's solid (2026) | What's oversold / wrong | Maturity |
|---|---|---|---|---|
| 1 | **Anatomical substrate** (fascia/interstitium ≈ meridians) | Fascia is a real body-wide mechanically-active system (Stecco 2025); mechanotransduction is a plausible local mechanism | Meridian maps came from cosmology not dissection; impedance & Primo Vascular System don't hold up; "80%" had no null | Medium-strong, contested |
| 2 | **Ethnopharmacology** | Traditional pharmacopeia = screening library; compound-by-compound validation works (artemisinin archetype); strong safety/herb-drug-interaction signal | Most daily output is *in silico* network-pharmacology noise with no wet-lab/clinical validation | High volume, uneven quality |
| 3 | **Neuromodulation & neuroimmune** | **The field's anchor:** PROKR2 deep-fascia neurons → vagal-adrenal anti-inflammatory axis (Ma 2021 *Nature*); converges with bioelectronic medicine / taVNS | Vagal-adrenal isn't the whole story; "acupuncture" isn't one mechanism | Strongest mechanism |
| 4 | **Mind-body & placebo** | Placebo/expectation is real neurobiology; tai chi for balance/falls; modest autonomic effects | Most "mindfulness improves wellbeing" rests on weak, expectation-confounded designs | Medium, mechanism-light |
| 5 | **Integrative care, evidence & policy** | Best clinical evidence in pain + supportive oncology; honest nulls now published; NCCIH credible home | Sham-control problem distorts effect estimates both ways; oncology marketing outruns evidence | Mixed, methodology-bound |

## The honest one-liner

> Fascia/interstitium is the anatomical infrastructure for *some* acupuncture effects; the **neuroimmune** pathway (Ma 2021) is the falsifiable mechanism that explains acupoint specificity; **ethnopharmacology** is where traditional medicine most reliably converts into validated chemistry; **mind-body** is real neurobiology buried in weak trials; and **integrative care** works best for pain. None of it requires believing the ancients knew modern anatomy, and none of it requires dismissing traditional medicine as superstition.

## What you could build (top pick per track)

1. **Fasc-Atlas** — open foundation model for fascia segmentation. Nobody has shipped it. Direct extension of your radiomics work.
2. **Ethnopharmacology triage + KG** — LLM/RAG over the *J. Ethnopharmacology* / *Front. Pharmacol.* firehose, tiering papers (validated / in-silico-only / uncontrolled) and entity-linking compound→target→pathway. The `venus` autofeeder is a first-pass version already running.
3. **Closed-loop EA/taVNS dosing wearable** — HRV+EDA+temp+fNIRS titrating stimulation to the vagal-adrenal target Ma identified. Bioelectronic-medicine crossover; most plausible deployed/regulated device path.
4. **Multimodal mind-body state signatures** — same sensor stack, applied to meditation/qigong states.
5. **Living evidence-grading dashboard** — LLM extraction of design/blinding/control-type/effect-size over the integrative-RCT stream → honest evidence scores.

Full ranked list with stack mapping: `docs/opportunities.md`.

## The deployed-AI question (pset hook)

"Is there **clinically deployed** AI at the East-West intersection?" Short answer: the deployed activity that exists is concentrated in **TCM diagnostic AI (tongue/pulse/face) and TCM-specific LLMs, largely China-based** — *not* in the integrative-care systems most of this repo studies. Verdict + sources recorded in `talks/` (or the note in `docs/opportunities.md`).

## Where to read next

- The map: `docs/tracks.md`
- Track-1 depth: `lit-review/lit-review.md`
- Source papers (Track 1): `lit-review/papers.md`
- Projects: `docs/opportunities.md`
- Scope card: `docs/scope.md`
- Terms: `docs/glossary.md`
- Living literature, all tracks: the `venus` autofeeder (`arcadia/autofeeder/output/venus/`, daily)

---

## Archived — v1 headline (fascia-only, 2026-05-15)

> Superseded by the broadened summary above. The fascia evidence table moved into `lit-review/lit-review.md` (Track 1 deep dive). The original verdicts, for reference:

| Hypothesis | Evidence | Verdict |
|---|---|---|
| Fascia = substrate of meridians | Strong-medium | Mostly supported; replications uneven |
| Interstitium = "missing organ" | Strong (structure), weak (meridian link) | Real finding, oversold to press |
| Mechanotransduction via fibroblasts | Strong | Replicated, plausible |
| PROKR2 deep-fascia → vagal-adrenal | **Very strong** | Ma 2021 *Nature*. The anchor. |
| Primo Vascular System (Bonghan) | Weak | Reproducibility problem |
| Acupoint electrical impedance | Weak | Not reliable for localization |
| Meridian maps drawn from anatomy | **Disproven** | Cosmology + clinical observation |
