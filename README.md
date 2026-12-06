# Hongrui Liu | 刘泓睿

I'm a biomedical sciences PhD candidate in Anthony Leung's lab at Johns Hopkins. I study FUS, a protein linked to amyotrophic lateral sclerosis (ALS). In our [preprint](https://doi.org/10.1101/2025.07.03.659157), we show how FUS can stay assembled after a DNA repair signal fades.

I coordinated the day-to-day research across microscopy, biochemistry and simulation. As figures changed, I kept [four years of measurements tied to the plots](https://hongruiliu.org/about.html#research-team) so collaborators could retrace each result.

I host a science podcast, [organize biotech forums](https://hongruiliu.org/about.html#organizing) and volunteer on a graduate consulting team. I also led [BrightCheck](https://hongruiliu.org/about.html#pitch), a three-person student project. Talking to parents and dentists made us rethink a simple question. Would it help more to see dental plaque before brushing or after?

[Personal website](https://hongruiliu.org/) &emsp; [Awards](https://hongruiliu.org/about.html#awards) &emsp; [Research](https://hongruiliu.org/research.html) &emsp; [LinkedIn](https://www.linkedin.com/in/hiddenstoriesatthebench/) &emsp; [中文主页](https://hongruiliu.org/index-zh.html)

## How much of FUS can we see?

[Explore three RNA-bound structures](https://hongruiliu.org/research.html#structures). The FUS image shows 131 of its 526 amino acid positions. Pooling 23 experimental structures brings that to 304. Of those, 182 score below 70 in the full-length AlphaFold model. Experimental coverage and confidence in a local prediction answer different questions.

[Compare ribbon and surface views of FUS bound to RNA](https://hongruiliu.org/ai.html#function). I want to know when structure helps predict function. For two similar enzymes, for example, can structure tell us more than sequence alone about which molecules each will modify?

[Structure atlas, code and data](https://github.com/rayliulhr/fus-structure-atlas) &emsp; [Rendering the molecules](https://github.com/rayliulhr/fus-structure-atlas/tree/main/illustrations) &emsp; [My review on condensates and disease](https://doi.org/10.1016/j.tibs.2024.12.013)

## When can people see ALS trial results?

Among 105 interventional studies listing ALS that finished in 2019 through 2023, 28 had results on ClinicalTrials.gov by two years after completion. By December 4, 2026, the count was 39. A study may also have reported results elsewhere.

[Registry analysis](https://github.com/rayliulhr/als-trial-evidence) &emsp; [Which studies counted](https://github.com/rayliulhr/als-trial-evidence/blob/main/results/classification.csv)

The structure atlas and the registry project are independent analyses of public data. I used AI assistance for the code, analysis, checks and writing.

## What could we predict on day 84?

I led the evaluation of a risk model in a collaborative oncology project. Some records told us when a patient had a scan but left it unclear when the cancer had progressed. I set those cases aside for clinical review and turned to a question we could answer with survival follow-up.

Among patients alive on day 84, could earlier blood tests help predict death by day 168? I defined who qualified, which results were available in time and what the model had to beat. We kept patients with missing lab results in the comparison and examined their prediction errors separately.

[Clinical case study](https://github.com/rayliulhr/clinical-trial-model-evaluation/blob/main/docs/PROJECT.md) &emsp; [My role and the team's work](https://github.com/rayliulhr/clinical-trial-model-evaluation/blob/main/docs/CONTRIBUTIONS.md)

## How big is a protein droplet?

[Try measuring the same droplets yourself](https://hongruiliu.org/code.html#microscopy). Change the background filter or how round an object has to be to count as a droplet. Watch which outlines disappear.

In one public image of spider silk protein droplets from Tunn and colleagues, the median diameter ranged from 1.77 to 4.45 µm across 18 settings. The Otsu thresholding method stayed the same throughout. Much of the difference came from which tiny objects counted.

[Image analysis code](https://github.com/rayliulhr/condensate-image-quant/tree/a59316bb6519641362cb80bdbd81207802ed575c) &emsp; [Measurements](https://github.com/rayliulhr/condensate-image-quant/blob/a59316bb6519641362cb80bdbd81207802ed575c/results/real_data/sensitivity_spread.csv) &emsp; [Original images](https://doi.org/10.5281/zenodo.8337749)

## More analyses

- [Clinical SQL](https://github.com/rayliulhr/clinical-sql-landmark-checks). Was the result available, or had the blood just been drawn? In the public MIMIC-IV demo, the analysis selected the latest sample for each test and admission by hour 48. For 47 of 948 admission and test pairs, the latest sample still had no recorded result at that point.
- [Label-Free Proteomics](https://github.com/rayliulhr/lfq-proteomics-pipeline/blob/main/docs/benchmark.md). In a public benchmark, requiring at least a twofold change reduced the number of background proteins flagged from 94 to 21. Both analyses detected 45 of the 46 spike-in proteins tested.
- [Binding Kinetics](https://github.com/rayliulhr/bli-kinetics-signal-processing). In a low-signal simulation, smoothing the curves helped estimate the association rate from their slopes. The error in the affinity estimate from a global fit barely changed.
- [FUS Motor Neuron RNA-seq](https://github.com/rayliulhr/fus-als-motoneuron-rnaseq). In six public samples, 236 genes met the 5% false discovery rate cutoff for differential expression between mutant and control neurons. Of these, 204 still met the cutoff when the analysis ignored which experiment each sample came from.

## How I work with AI

In [two drawings of the same fictional patient timeline](https://hongruiliu.org/ai.html#day10), the first AI draft puts a lab value next to the blood draw. The revised drawing shows it on the day the result became available. That small change makes it possible to see what a model could actually know at prediction time. [Try the timing example](https://hongruiliu.org/ai.html#timing) or [browse my scientific software](https://hongruiliu.org/code.html).

## Decisions outside the lab

At our [BrightCheck pitch](https://hongruiliu.org/about.html#pitch), someone asked whether the product might teach people where to brush so well that they would only buy it once. That is the kind of question I like to bring into a room. When I [moderated a clinical AI panel](https://hongruiliu.org/ai.html#health), I asked whether the evidence that persuaded a clinician would also persuade a buyer.

## Behind the microphone

I host and edit [Hidden Stories at the Bench](https://hongruiliu.org/stories.html). I like asking scientists about the moment an unexpected result changed their plans.

In [four short stories about exploring different career paths](https://hongruiliu.org/notes.html), I share choices people described to me and what I learned from them. I leave out names and identifying details.

I welcome conversations about protein science, assay development and quantitative biology. Get in touch if you have a story for the podcast or a panel in mind. You can reach me at [rayliulhr@gmail.com](mailto:rayliulhr@gmail.com).
