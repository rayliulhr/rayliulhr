# Hongrui Liu 刘泓睿

I study how proteins assemble at sites of DNA damage and why those assemblies can persist. I'm a biomedical sciences PhD candidate at Johns Hopkins and earned my bachelor's degree at Tsinghua University.

In Anthony Leung's lab, I coordinated microscopy and biochemistry for our [study of FUS](https://doi.org/10.1101/2025.07.03.659157), a protein linked to ALS. One habit from the lab runs through my code. I like to change one assumption and see which conclusions hold up.

[Website](https://hongruiliu.org/) &emsp; [Research](https://hongruiliu.org/research.html) &emsp; [Awards](https://hongruiliu.org/about.html#awards) &emsp; [LinkedIn](https://www.linkedin.com/in/hiddenstoriesatthebench/) &emsp; [中文主页](https://hongruiliu.org/index-zh.html)

## How much does the starting structure matter?

I proposed two alternative starting structures for a search across **110,382 plant protein models**. The three proteins tested in a [published study](https://doi.org/10.15302/vita.2026.10.0078) gave me a way to check the results. In an AI-assisted Foldseek comparison, the longest list missed all three. A slightly shorter list found them all.

What if I could inspect only 20 hits? Two searches each recovered two examples, but only one of those examples appeared in both sets. That's why I check which examples a search recovers alongside the total count.

[Compare the three searches](https://hongruiliu.org/code.html#structure-search) · [Summary data and Python check](https://github.com/rayliulhr/rayliulhr.github.io/tree/main/projects/structure-search) · [中文互动图](https://hongruiliu.org/code-zh.html#structure-search)

I also look at how [input length](https://github.com/rayliulhr/disorder-coverage-audit/tree/main/comparison), [confidence cutoffs](https://github.com/rayliulhr/fus-structure-atlas) and [the choice of representative structures](https://github.com/rayliulhr/ensemble-sketch) affect what we see.

How much can the size of a binding pocket tell us? In [756 published protein and lipid records](https://github.com/rayliulhr/rayliulhr.github.io/tree/main/projects/pocket-volume-audit), 92.6% passed a size check. Shuffling lipid volumes within each screen still gave 91.3% on average. Giving each protein equal weight changed the picture.

## Research and publications

- **First author.** [Transient Poly(ADP-ribose) Primes Sustained FUS Condensation via a Bipartite Mechanism](https://doi.org/10.1101/2025.07.03.659157). Under review at *Nature Communications*.
- **First author, invited review.** [PARPs and ADP-ribosylation-mediated biomolecular condensates: determinants, dynamics, and disease implications](https://doi.org/10.1016/j.tibs.2024.12.013). *Trends in Biochemical Sciences*, 2025.
- **Co-first author.** [Compartmentalization-aided interaction screening reveals extensive high-order complexes within the SARS-CoV-2 proteome](https://doi.org/10.1016/j.celrep.2021.109482). *Cell Reports*, 2021.
- **Coauthor.** [Evidence for improved DNA repair in the long-lived bowhead whale](https://doi.org/10.1038/s41586-025-09694-5). *Nature*, 2025.
- **Coauthor.** [Nuclear poly(A)-binding protein and nucleolin utilize their RNA recognition motifs to read PAR chains](https://doi.org/10.1093/nar/gkaf1090). *Nucleic Acids Research*, 2025.
- **Coauthor.** [Interferon-induced PARP14-mediated ADP-ribosylation in p62 bodies requires the ubiquitin-proteasome system](https://doi.org/10.1038/s44318-025-00421-4). *The EMBO Journal*, 2025.
- **Coauthor.** [Rapid regulations of metabolic reactions in *Escherichia coli* via light-responsive enzyme redistribution](https://doi.org/10.1002/biot.202200129). *Biotechnology Journal*, 2022.

Six peer-reviewed publications in all, plus the first-author manuscript under review. [Google Scholar](https://scholar.google.com/citations?user=hQyCoBwAAAAJ&hl=en) &emsp; [ORCID](https://orcid.org/0000-0002-6274-5951)

## Protein structure

<a href="https://hongruiliu.org/ai.html#function"><img src="https://raw.githubusercontent.com/rayliulhr/rayliulhr.github.io/bf191953c1f637762cccb492b02306dae5b2510c/assets/fus-fold.webp" width="43%" alt="Ribbon view of FUS bound to RNA"></a> <a href="https://hongruiliu.org/ai.html#function"><img src="https://raw.githubusercontent.com/rayliulhr/rayliulhr.github.io/bf191953c1f637762cccb492b02306dae5b2510c/assets/fus-surface.webp" width="43%" alt="Surface view of the same FUS and RNA coordinates"></a>

[Rotate FUS and switch views](https://hongruiliu.org/ai.html#function). Both pictures show the same experimental model from [PDB 6SNJ](https://www.rcsb.org/structure/6SNJ).

How much of FUS can we see? The most complete single chain in the atlas covers 131 of 526 positions. Pooling 23 experimental entries brings the total to 304. Of those, 182 score below 70 for local confidence in the full-length AlphaFold model. A structure of a bound fragment gives us information that is easy to miss in a single prediction.

One predicted RNA base pair caught my attention. RNAfold pairs C101 with G106 in an isolated U1 fragment. In the FUS-bound NMR models, the two central nitrogen atoms are more than 20 Å apart. [Compare all 11 pairs and explore three proteins](https://hongruiliu.org/ai.html#prediction-context) · [Analysis, data and tests](https://github.com/rayliulhr/fus-structure-atlas/tree/main/prediction-context) · [RNAfold on Neurosnap](https://neurosnap.ai/service/RNAfold%20%7C%20ViennaRNA)

[Structure atlas and Python analysis](https://github.com/rayliulhr/fus-structure-atlas) &emsp; [PyMOL renderings](https://github.com/rayliulhr/fus-structure-atlas/tree/main/illustrations) &emsp; [Explore three complexes](https://hongruiliu.org/research.html#structures)

## Does the same residue get the same prediction?

In a [440-protein audit](https://github.com/rayliulhr/disorder-coverage-audit/tree/main/comparison), 60 sequences returned only 1,022 scores. I compared the same 128 positions per protein across four input lengths. With 256 residues of input, 42.1% of those positions scored above 0.5. With 1,022 residues, 3.3% did. [See the paired comparison](https://hongruiliu.org/ai.html#disorder-scores) · [DR-BERT](https://doi.org/10.1016/j.str.2024.04.010) on [Neurosnap Inc. (2022)](https://neurosnap.ai/)

## What counts as a droplet?

<a href="https://hongruiliu.org/code.html#microscopy"><img src="https://raw.githubusercontent.com/rayliulhr/condensate-image-quant/9c7c7f74f5ff6cec97bae117d8abd62707600de3/results/real_data/overlay_CBM_ADF3_CBM.png" width="490" alt="Segmentation outlines on a public image of spider silk protein droplets"></a>

[Change the settings on this image](https://hongruiliu.org/code.html#microscopy). The smallest droplets make a big difference. Across 18 segmentation settings, the median diameter ranged from 1.77 to 4.45 µm. The volume-weighted mean was much steadier, ranging from 9.52 to 9.80 µm.

[Python code](https://github.com/rayliulhr/condensate-image-quant) and [measurements](https://github.com/rayliulhr/condensate-image-quant/blob/main/results/real_data/sensitivity_spread.csv). Image by [Tunn and colleagues](https://doi.org/10.5281/zenodo.8337749), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), with outlines and a histogram added.

## Clinical AI and trial evidence

I led a model evaluation in a collaborative oncology project. In one dataset, a scan date could be mistaken for the date a cancer progressed. I set those cases aside for clinical review. In a separate pancreatic cancer analysis, I defined a prediction that we could check against follow-up. For patients alive on day 84, how well could earlier measurements predict death by day 168?

[Evaluation decisions](https://github.com/rayliulhr/clinical-trial-model-evaluation/blob/main/docs/PROJECT.md) &emsp; [Team contributions](https://github.com/rayliulhr/clinical-trial-model-evaluation/blob/main/docs/CONTRIBUTIONS.md) &emsp; [Try the timing example](https://hongruiliu.org/ai.html#timing)

- [Clinical SQL](https://github.com/rayliulhr/clinical-sql-landmark-checks). A blood draw and a result can fall on opposite sides of a prediction deadline. In the public MIMIC-IV demo, 47 of 948 latest samples drawn by hour 48 had results stored later.
- [ALS trial reporting](https://github.com/rayliulhr/als-trial-evidence). Among 105 studies listing ALS that finished in 2019 through 2023, 28 posted results on ClinicalTrials.gov within two years. By December 4, 2026, 39 had posted.
- [Cancer survival analysis](https://github.com/rayliulhr/igsf8-public-reanalysis). Extending an IGSF8 analysis from six highlighted cohorts to all 17 showed how much the finding depended on cohort selection.

## What changed the result?

In a [public proteomics benchmark](https://github.com/rayliulhr/lfq-proteomics-pipeline/blob/main/docs/benchmark.md), adding a twofold cutoff reduced the number of background proteins flagged from 94 to 21. Both analyses detected 45 of 46 spike-ins. In a [low-signal binding simulation](https://github.com/rayliulhr/bli-kinetics-signal-processing), smoothing helped recover the association rate from the slope, while the global affinity estimate barely changed.

### Explore the code

| Question | Projects |
| --- | --- |
| Which signals survive a change in analysis? | [Motor neuron RNA-seq](https://github.com/rayliulhr/fus-als-motoneuron-rnaseq), [Proteomics benchmark](https://github.com/rayliulhr/lfq-proteomics-pipeline/blob/main/docs/benchmark.md), [Survival statistics](https://github.com/rayliulhr/pbc-clinical-trial-statistics) |
| How well can a fit recover a known value? | [Binding kinetics](https://github.com/rayliulhr/bli-kinetics-signal-processing), [Calorimetry](https://github.com/rayliulhr/itc-binding-thermodynamics), [Thermal shifts](https://github.com/rayliulhr/dsf-thermal-shift-analysis), [Wolfram assay tools](https://github.com/rayliulhr/wolfram-binding-assay-kit) |
| When do two populations look like one? | [Size exclusion](https://github.com/rayliulhr/sec-chromatogram-tools), [HPLC peaks](https://github.com/rayliulhr/hplc-peak-integration), [Mass photometry](https://github.com/rayliulhr/mass-photometry-analysis), [Light scattering](https://github.com/rayliulhr/dls-size-analysis) |
| What does a model or plot tell us? | [Prediction confidence](https://github.com/rayliulhr/afdb-confidence-analysis), [Disorder coverage audit](https://github.com/rayliulhr/disorder-coverage-audit), [Ensemble Sketch](https://github.com/rayliulhr/ensemble-sketch), [Protein design benchmark](https://github.com/rayliulhr/protein-design-starter), [Position uncertainty](https://github.com/rayliulhr/site-effect-plot) |

These public analyses use open datasets, simulations and worked examples. I use AI tools for coding, analysis, testing and writing. The repositories include sources and checks so you can follow the calculations.

## Outside the lab

<a href="https://hongruiliu.org/stories.html#moderating"><img src="https://raw.githubusercontent.com/rayliulhr/rayliulhr.github.io/bf191953c1f637762cccb492b02306dae5b2510c/assets/forum-dialogue.webp" width="490" alt="Moderating a discussion at the SAPA-DC symposium"></a>

I [organize biotech forums](https://hongruiliu.org/about.html#organizing) and [moderate conversations about clinical AI](https://hongruiliu.org/ai.html#health). Leading [BrightCheck](https://hongruiliu.org/about.html#pitch), a student venture, taught me how a simple change in when families use a product can change its value.

I also host and edit [Hidden Stories at the Bench](https://hongruiliu.org/stories.html). One small [Python tool](https://github.com/rayliulhr/subtitle-check) grew out of that work. It catches translated captions that slip out of sync. I write about [what I've learned from people's career choices](https://hongruiliu.org/notes.html).

[Get in touch](mailto:rayliulhr@gmail.com)
