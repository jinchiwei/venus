# Glossary — fascia, TCM, ethnopharmacology, imaging terms

Quick-reference. Definitions tuned for someone with a medical-AI / radiomics background who doesn't routinely work in this domain. Organized roughly by track (`docs/tracks.md`): fascia/imaging/sensors serve Track 1/3; the ethnopharmacology, neuroimmune, mind-body, and integrative-evidence sections serve Tracks 2–5.

## Fascia / connective tissue terms

- **Fascia (Stecco 2025 definition).** A layered, body-wide, multiscale network of connective tissue allowing tensional loading and shearing mobility along its interfaces. Four anatomical organs: superficial, deep musculoskeletal, visceral, neural fascia.
- **Superficial fascia.** The layer of loose connective tissue + adipose immediately under the skin, above the deep fascia.
- **Deep (musculoskeletal) fascia.** Denser, more organized collagen layer enveloping muscles, tendons, bone. Includes the **epimysium / perimysium / endomysium** continuum and structures like the iliotibial band, thoracolumbar fascia, plantar fascia.
- **Visceral fascia.** Sheaths organs (pleura, pericardium, peritoneum, etc.). The Theise 2018 interstitium was first observed in this layer.
- **Neural fascia.** Sheaths nerves (epineurium, perineurium, endoneurium).
- **Interstitium (Theise 2018).** Fluid-filled spaces supported by collagen bundles, lined intermittently by fibroblast-like cells, distributed throughout the body. In the 2025 Stecco synthesis, **the interstitium IS the viscous, hyaluronic-acid-rich layer of the fascial system** — not a separate structure.
- **Hyaluronic acid (HA).** Glycosaminoglycan. The "viscous" half of the fascial system's two layer types. Provides sliding/gliding function. Excess HA cross-linking → fascia stiffening → reduced mobility.
- **Mechanotransduction.** Cellular signaling in response to mechanical force. Fibroblasts sense connective-tissue tension via integrins → cytoskeletal remodeling → downstream gene expression (YAP/TAZ, etc.). The leading mechanistic candidate for acupuncture local effects.
- **Tensegrity.** Architectural framework (Buckminster Fuller, applied to biology by Don Ingber) where structures hold shape via continuous tension + isolated compression elements. Used to describe fascial-skeletal mechanics.
- **Myofascial chains / lines (Anatomy Trains, Thomas Myers).** Putative continuous lines of fascial connectivity through the body (Superficial Back Line, Lateral Line, etc.). Clinically useful heuristic, less rigorously validated than the Stecco anatomical framework.

## TCM terms (Western-medicine framing)

- **Meridian (经络, jīngluò).** Channels along which qi flows in TCM theory. Twelve primary meridians plus eight extraordinary vessels. Each associated with an organ system. The fascia hypothesis says these correspond (loosely, with caveats) to fascial planes.
- **Acupoint (穴位, xuéwèi).** Specific points along meridians where needles are inserted. ~360 standard points in the WHO atlas. Each has a coded location (e.g., ST36 = Stomach meridian, point 36, on the lower leg).
- **Qi (氣, qì).** The TCM concept of vital energy flow. In modern biomechanical reframings, often loosely mapped to fluid flow + mechanical signal propagation + neural signaling.
- **De qi (得氣).** "Obtaining qi" — the sensation of needle grasp, heaviness, distension at the needle site. Langevin's work attributes this to connective tissue winding.
- **ST36 (Zusanli).** Most-studied acupoint. Located on the lower leg below the knee. The Ma 2021 *Nature* paper showed PROKR2 sensory neurons in deep fascia near ST36 drive the vagal-adrenal anti-inflammatory axis.
- **ST25 (Tianshu).** Abdominal acupoint. The control comparison in Ma 2021 — stimulation here doesn't drive the vagal-adrenal axis.
- **Electroacupuncture (EA).** Needles connected to a low-frequency electrical stimulator (typically 2-100 Hz). Most modern mechanistic research uses EA rather than manual needling.
- **Auricular acupuncture.** Stimulation of points on the ear. Modulates the auricular branch of the vagus nerve directly.
- **Sham acupuncture.** Control condition in clinical trials. Variants: shallow insertion at non-acupoints, retractable "placebo needles" that don't pierce skin, off-meridian points. **Methodologically contested** — even shallow needling probably has biological effects.

## Imaging terms

- **High-frequency US (HFUS).** 15-22 MHz linear-array ultrasound. The standard modality for visualizing fascia (which is too superficial for low-frequency abdominal/cardiac probes).
- **Strain elastography.** US-based imaging of tissue stiffness via measured displacement under externally applied compression. Semi-quantitative.
- **Shear-wave elastography (SWE).** Quantitative tissue stiffness measurement via shear wave propagation speed. Reports stiffness in kPa.
- **MR elastography (MRE).** MRI-based stiffness imaging using mechanical actuators + phase-contrast imaging. Quantitative.
- **Diffusion tensor imaging (DTI).** MRI sequence measuring water diffusion anisotropy. Brain DTI traces white matter tracts. Muscle DTI traces muscle fascicle architecture. **Fascial DTI is nascent** — the directional structure of fascia makes it a plausible target.
- **IDEAL-IQ.** A specific MR sequence (GE) producing water + fat fraction maps. Widely used in muscle quality assessment (see Roach 2024).
- **TotalSegmentator.** Open-source foundation model for whole-body anatomical segmentation on CT and MRI. The reference architecture for body-wide segmentation work.
- **nnUNet.** "no-new-UNet" — auto-configuring UNet-family architecture for medical image segmentation. Still the workhorse benchmark.
- **SAM-Med2D / MedSAM.** Foundation models for medical image segmentation, fine-tuned versions of Meta's Segment Anything Model.

## Sensors / wearables

- **HRV (heart rate variability).** Time- or frequency-domain features of the inter-beat interval signal. RMSSD, pNN50, HF/LF are the standard features. HF power is a vagal-tone proxy.
- **EDA (electrodermal activity).** Skin conductance. Decomposes into **tonic** (slow drift, sympathetic arousal baseline) + **phasic** (fast peaks, sympathetic responses to stimuli).
- **PPG (photoplethysmography).** Optical pulse measurement, the basis of most wrist wearables' HR.
- **fNIRS (functional near-infrared spectroscopy).** Optical measurement of cortical hemodynamics. Approximation of fMRI without the scanner.
- **Polar H10.** Gold-standard consumer chest-strap ECG, used in research because of its raw R-R data export.
- **Empatica E4 / EmbracePlus.** Wrist-worn research-grade EDA + temperature + PPG + accelerometer.
- **LSL (Lab Streaming Layer).** Network protocol for time-aligned multimodal sensor streams. Academic standard.

## Statistical / methodological

- **Sham control problem.** In acupuncture trials, sham needling produces real biological effects (skin penetration, connective tissue interaction). Subtracting "sham" from "verum" therefore underestimates the true acupuncture effect — but you can't easily build a better control.
- **Null distribution (acupoint correspondence).** When checking "do acupoints lie on fascial planes more than chance," you must compare to a properly constructed null — typically Monte Carlo over random points within the same anatomical region.
- **80% correspondence.** Langevin 2002's headline number. Should not be cited without the methodological context (postmortem arm sections, no null comparison in the original).

## People to know

- **Helene Langevin** — Director NCCIH NIH. Connective tissue + acupuncture pioneer. Author of foundational 2002 papers.
- **Carla Stecco** — Padova. Anatomist. Author of *Functional Atlas of the Human Fascial System* + the 2025 unified definition.
- **Robert Schleip** — Munich/Ulm. Fascia Research Group. The conference-organizer voice of the field.
- **Neil Theise** — NYU. Pathologist. Lead author on the 2018 interstitium paper.
- **Qiufu Ma** — Dana-Farber / Harvard. Sensory neurobiologist. Author of the 2021 *Nature* PROKR2 paper. **The mechanistic anchor.**
- **Kwang-Sup Soh** — Seoul National. Revived the Primo Vascular System line (treat with calibration per §1c of lit-review).
- **Qiufu Ma** — Dana-Farber/Harvard. PROKR2 vagal-adrenal axis (Ma 2021 *Nature*). The mechanistic anchor for Tracks 1+3.
- **Tu Youyou (屠呦呦)** — China Academy of Chinese Medical Sciences. Derived artemisinin from *Artemisia annua* guided by a 4th-century text; 2015 Nobel in Medicine. The archetype of Track 2 done right.

## Ethnopharmacology / natural-product terms (Track 2)

- **Ethnopharmacology.** Study of traditionally-used medicinal substances and their bioactivity — the scientific bridge from traditional pharmacopeia to validated pharmacology.
- **Pharmacognosy.** The study of drugs derived from natural sources (plants, fungi, etc.); the chemistry-and-identification side of ethnopharmacology.
- **Natural product / bioactive compound.** A single chemical entity isolated from a traditional remedy (e.g., artemisinin, berberine, triptolide). The unit of validated Track-2 evidence.
- **Network pharmacology.** Computational approach modeling a herb/formula as many compounds hitting many targets across a biological network. Powerful in principle; in practice a large share of papers stop at *in silico* target-list generation with **no wet-lab or clinical validation** — the Track-2 noise floor.
- **Multi-omics integration.** Combining transcriptomics/proteomics/metabolomics to support a mechanism claim. A marker (not a guarantee) of a higher-rigor Track-2 paper.
- **Herb-drug interaction (HDI).** Pharmacokinetic/dynamic interaction between a botanical and a conventional drug (e.g., St. John's wort inducing CYP3A4). A core safety signal.
- **Adulteration / contamination.** Traditional products spiked with undeclared pharmaceuticals or contaminated with heavy metals/pesticides. A recurring safety theme in the feed.
- **Aristolochic acid nephropathy.** The cautionary archetype — a traditional herbal constituent causing kidney failure and urothelial cancer. Track 2's reminder that "natural" ≠ "safe."
- **ChEMBL / PubChem.** Public databases of bioactive molecules + their assayed targets. The entity-linking anchors for a rigorous compound→target knowledge graph (project H).
- **Reactome.** Curated pathway database; the pathway layer for linking compounds to mechanism.

## Neuroimmune / neuromodulation terms (Track 3)

- **Vagal-adrenal axis.** The reflex circuit Ma 2021 showed EA at ST36 drives: sensory neuron → vagal efferent → adrenal catecholamine release → systemic anti-inflammatory effect.
- **PROKR2.** Prokineticin receptor 2; marks the deep-fascia sensory neurons whose presence/absence gates the vagal-adrenal acupuncture effect.
- **Bioelectronic medicine.** The mainstream field treating disease by modulating neural circuits (esp. the vagus nerve) — the Western discipline acupuncture/EA mechanistically converges with.
- **taVNS (transcutaneous auricular vagus nerve stimulation).** Non-invasive ear stimulation of the auricular vagal branch; the regulated, deployed cousin of auricular acupuncture.
- **Cholinergic anti-inflammatory pathway.** Vagal efferent signaling that suppresses cytokine release (Tracey's "inflammatory reflex") — the broader framework the vagal-adrenal axis sits within.

## Mind-body / placebo terms (Track 4)

- **Placebo (active neurobiology).** Expectation/ritual-driven effects mediated by endogenous opioid and dopamine systems and descending pain modulation — measurable, not "nothing." The reason sham controls are hard.
- **Nocebo.** The negative counterpart — expectation of harm producing real adverse effect.
- **Psychosomatic / psychophysiological.** Mind-state effects on measurable bodily physiology (autonomic tone, HPA axis, immune markers).
- **Qigong / tai chi / breathwork.** Movement-and-breath practices; tai chi has the strongest clinical evidence (balance/falls in older adults). Caution: breathing rate directly drives HRV, a common confound.

## Integrative care / evidence terms (Track 5)

- **Integrative medicine.** Combining conventional care with evidence-supported complementary approaches (vs. "alternative," which replaces conventional care).
- **Integrative oncology.** The most developed integrative subspecialty; best evidence for chemo-induced nausea and cancer-related fatigue supportive care.
- **GRADE.** Standard framework for rating certainty of evidence (high→very low). The target output schema for an automated evidence dashboard (project I).
- **Living systematic review.** A review continuously updated as new trials appear — the format an LLM evidence pipeline naturally produces.
- **NCCIH.** NIH National Center for Complementary and Integrative Health (directed by Helene Langevin). The credible US institutional home + funding source.
- **WHO Traditional Medicine Strategy.** WHO's policy framework for integrating traditional medicine into health systems; the global-policy layer.

## AI / deployed-model terms (cross-cutting + pset)

- **TCM diagnostic AI.** Computer-vision/sensor systems automating traditional diagnosis — **tongue diagnosis (舌诊)**, pulse diagnosis (脉诊), facial diagnosis. The corner of the intersection with the most *actual clinical deployment*, largely in China.
- **TCM-specific LLM.** Large language models fine-tuned on TCM corpora for syndrome differentiation (辨证) and prescription suggestion (e.g., the HuatuoGPT / Zhongjing / BianQue family). The other main deployed-AI surface.
- **Syndrome differentiation (辨证论治, biànzhèng lùnzhì).** The core TCM diagnostic reasoning step (pattern → treatment) that TCM CDSS and TCM-LLMs try to automate.
- **CDSS (clinical decision support system).** Software assisting clinical decisions; "TCM-CDSS" / herbal-prescription recommenders are deployed in some Chinese hospitals.
- **RAG (retrieval-augmented generation).** Grounding an LLM's output in retrieved source documents — the technique that makes ethnopharmacology triage (project G) and KG extraction (F/H) trustworthy.
