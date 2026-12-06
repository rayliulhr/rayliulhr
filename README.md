# Hongrui Liu | 刘泓睿

I'm a biomedical sciences PhD candidate in Anthony Leung's lab at Johns Hopkins. I study how proteins assemble and why some assemblies persist. This matters to me because proteins such as FUS can accumulate in neurons in amyotrophic lateral sclerosis (ALS). My [first-author preprint](https://doi.org/10.1101/2025.07.03.659157) asks why the protein FUS can stay assembled long after the signal that brought it together has faded.

I also host a science podcast and [organize biotech forums](https://hongruiliu.org/#forum). At SAPA-DC, I asked five panelists which experiment they would fund first. I also led [BrightCheck](https://hongruiliu.org/about.html#pitch), a three-person student venture project. Talking to potential users made us rethink a simple question. Would it help more to see dental plaque before brushing or after?

[Personal website](https://hongruiliu.org/) · [Research](https://hongruiliu.org/research.html) · [LinkedIn](https://www.linkedin.com/in/hiddenstoriesatthebench/) · [中文主页](https://hongruiliu.org/index-zh.html)

## How much of FUS can we see?

[Explore three RNA-bound structures](https://hongruiliu.org/research.html#structures). The FUS image shows 131 of its 526 amino acid positions. Pooling 23 experimental structures brings that to 304. Of those, 182 score below 70 in the full-length AlphaFold model. Experimental coverage and confidence in a local prediction answer different questions.

One question I want to pursue is when a predicted structure helps us infer what a protein does. For two similar enzymes, for example, can structure tell us more than sequence alone about which molecules each will modify?

[Structure atlas, code and data](https://github.com/rayliulhr/fus-structure-atlas) · [Rendering the molecules](https://github.com/rayliulhr/fus-structure-atlas/tree/main/illustrations) · [My review on condensates and disease](https://doi.org/10.1016/j.tibs.2024.12.013)

## When can people see ALS trial results?

Among 105 interventional studies listing ALS that finished in 2019 through 2023, 28 had results on ClinicalTrials.gov by two years after completion. By December 4, 2026, the count was 39. A study may also have reported results elsewhere.

[Registry analysis](https://github.com/rayliulhr/als-trial-evidence) · [Which studies counted](https://github.com/rayliulhr/als-trial-evidence/blob/main/results/classification.csv)

The structure atlas and the registry project are independent analyses of public data. I used AI assistance for the code, analysis, checks and writing.

## What could we predict on day 84?

I led the evaluation of a risk model in a collaborative oncology project. Some records told us when a patient had a scan but left it unclear when the cancer had progressed. I set those cases aside for clinical review and turned to a question we could answer with survival follow-up.

Among patients alive on day 84, could earlier blood tests help predict death by day 168? I defined who qualified, which results were available in time and what the model had to beat. We kept patients with missing lab results in the comparison and examined their prediction errors separately.

[Clinical case study](https://github.com/rayliulhr/clinical-trial-model-evaluation/blob/main/docs/PROJECT.md) · [My role and the team's work](https://github.com/rayliulhr/clinical-trial-model-evaluation/blob/main/docs/CONTRIBUTIONS.md)

## How big is a protein droplet?

[Try measuring the same droplets yourself](https://hongruiliu.org/code.html#microscopy). Change the background filter or how round an object has to be to count as a droplet. Watch which outlines disappear.

In one public image of spider silk protein droplets from Tunn and colleagues, the median diameter ranged from 1.77 to 4.45 µm across 18 settings. The Otsu thresholding method stayed the same throughout. Much of the difference came from which tiny objects counted.

[Image analysis code](https://github.com/rayliulhr/condensate-image-quant/tree/a59316bb6519641362cb80bdbd81207802ed575c) · [Measurements](https://github.com/rayliulhr/condensate-image-quant/blob/a59316bb6519641362cb80bdbd81207802ed575c/results/real_data/sensitivity_spread.csv) · [Original images](https://doi.org/10.5281/zenodo.8337749)

## More analyses

- [Clinical SQL](https://github.com/rayliulhr/clinical-sql-landmark-checks). Was the result available, or had the blood just been drawn? In the public MIMIC-IV demo, the analysis selected the latest sample for each test and admission by hour 48. For 47 of 948 admission and test pairs, the latest sample still had no recorded result at that point.
- [Label-Free Proteomics](https://github.com/rayliulhr/lfq-proteomics-pipeline/blob/main/docs/benchmark.md). In a public benchmark, requiring at least a twofold change reduced the number of background proteins flagged from 94 to 21. Both analyses detected 45 of the 46 spike-in proteins tested.
- [Binding Kinetics](https://github.com/rayliulhr/bli-kinetics-signal-processing). In a low-signal simulation, smoothing the curves helped estimate the association rate from their slopes. The error in the affinity estimate from a global fit barely changed.
- [FUS Motor Neuron RNA-seq](https://github.com/rayliulhr/fus-als-motoneuron-rnaseq). In six public samples, 236 genes met the 5% false discovery rate cutoff for differential expression between mutant and control neurons. Of these, 204 still met the cutoff when the analysis ignored which experiment each sample came from.

## How I work with AI

I use AI to help turn a question into a test I can run again. In clinical data, that might mean checking when a lab result became available. In a bilingual podcast, it might mean spotting one subtitle that ends late. [Try the timing example](https://hongruiliu.org/ai.html#timing) or [browse my scientific software](https://hongruiliu.org/code.html).

## Behind the microphone

I host and edit [Hidden Stories at the Bench](https://hongruiliu.org/stories.html). I like asking scientists about the moment an unexpected result changed their plans. Editing translated captions also gave me a practical problem. How could I spot a subtitle that had slipped by a quarter of a second? [Subtitle Check](https://github.com/rayliulhr/subtitle-check) compares the timing of every line.

I also write [short notes about moving from academic research into industry](https://hongruiliu.org/notes.html).

I welcome conversations about protein science, assay development and quantitative biology. Get in touch if you have a story for the podcast or a panel in mind. You can reach me at [rayliulhr@gmail.com](mailto:rayliulhr@gmail.com).
