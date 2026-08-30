# OR versus ML for last-mile routing (CVRP)

This repository holds the code and data behind the computational comparison in
Chapter 6 of the dissertation *OR versus ML for last-mile routing*. Last-mile
delivery is modelled as the capacitated vehicle routing problem, and four solvers
are run on the same 24 public benchmark instances under identical conditions:

- OR-Tools, savings construction with guided local search, as the industrial default
- HGS, hybrid genetic search, as the state of the art on the operations research side
- the attention model of Kool, van Hoof and Welling (2019), in greedy and sampling modes
- POMO, its direct successor, in greedy and multi-start modes

Each of the two OR solvers is given a ten second and then a thirty second budget,
and each learned model is run in two decoding modes, so the 24 instances produce
192 runs. They are compared on the four criteria fixed in Section 6.5 of the
dissertation: solution quality, computation time, cross-instance performance
consistency, and scalability.

Everything happens inside one notebook, `comparison.ipynb`, and runs on CPU. No GPU
is needed, and neither learned model is trained here.

## Getting started

Create a clean Python 3.11.5 environment, install the pinned packages listed in
`requirements.txt`, and register the environment as a Jupyter kernel. Then open
`comparison.ipynb`, select that kernel, and run the cells from top to bottom. One
full pass rewrites `results.csv`, `environment.json` and all six figures.

It is worth using a fresh environment rather than an existing one. OR-Tools 9.15
requires NumPy 2, so installing these packages alongside others can force a NumPy
upgrade that breaks whatever was already there.

## What is in the repository

`comparison.ipynb` holds the whole experiment: loading, the four solvers, the
results table and the charts. `requirements.txt` pins the package versions.

The benchmark data sits in three folders: `datasets/augerat` for Set A,
`datasets/xset` for the X set, and `datasets/golden` for the Golden set. Each holds
the instance files (`.vrp`) together with their reference solutions (`.sol`).

The two learned models are included in the repository. `kool/` contains the
attention model with the `pretrained/cvrp_100` checkpoint, and `pomo/` contains
POMO with `checkpoint-30500.pt`.

A run produces `results.csv` with one row per run, `environment.json` recording the
package versions and the platform, and the six PNG figures.

## Reproducing results.csv

Section 5 of the notebook iterates over the 24 instances and runs all eight method
and budget combinations on each one. The file it writes has the columns scale,
instance, method, cost, reference, gap_%, seconds and seed.

Reference values are read automatically from the Cost line of each `.sol` file: the
proven optimum for Set A, and the published best known solution for the X and Golden
sets. The gap is 100 * (cost - reference) / reference.

Two details of the setup are worth knowing when reading the file. Distances follow
the convention of each benchmark family, so Set A and the X set use rounded
Euclidean distances while the Golden set keeps exact ones, because its reference
values are defined that way. And the attention model samples 256 solutions on
instances up to 80 customers, 128 up to 200, and 64 above that, keeping the best;
POMO's multi-start mode uses up to 100 starting points.

Every solution is checked before it is recorded: each customer must be visited
exactly once and no route may exceed the vehicle capacity.

## Reproducing Table 1 and the figures

Table 1 gives the mean gap and the mean time for each method at each scale, with
the smallest and largest gap in brackets. The cell straight after `results.csv`
prints the means; the ranges come from the same file.

The last six cells build the graphs.

- Figure 1, mean gap by method and scale: `fig1_quality.png`
- Figure 2, what the upgrade buys: `fig6_upgrade.png`
- Figure 3, spread per instance: `fig2_robustness.png`
- Figure 4, gap heatmap: `fig5_heatmap.png`
- Figure 5, speed against quality: `fig3_tradeoff.png`
- Figure 6, quality as the instance grows: `fig4_scalability.png`


## Random seed

The master seed is 42. Rather than seeding once at the top, each run derives its own
seed by hashing the master seed together with the instance name and the method name,
so a single row can be reproduced on its own whatever order the runs were executed
in. The seed actually used is stored in the seed column of `results.csv`.

Sampling in the attention model is the main source of randomness and is seeded with
`torch.manual_seed`. HGS is a genetic algorithm and takes its seed through
`AlgorithmParameters`. Attention greedy and both POMO modes are deterministic
already, since POMO decodes with argmax from fixed starting points, but they are
seeded as well so that no path is left unseeded. OR-Tools is the exception: its
guided local search is deterministic and exposes no seed at all, which is why the
seed column is empty for those rows.

One caveat belongs with this. Both OR solvers stop on a wall-clock budget, so the
amount of search they complete depends on how fast the machine is rather than on any
random draw. The learned methods reproduce exactly, while the OR results reproduce
only to within that hardware variation.

## Runtime and the recorded environment

A full run takes roughly 35 minutes.

The run behind the reported results used Python 3.11.5 with PyTorch 2.10.0, NumPy
2.4.6, OR-Tools 9.15.6755, hygese 0.1.0, vrplib 2.2.0 and matplotlib 3.11.1, on an
Apple Silicon Mac running macOS 26.5.1 (arm64) and all computation on the CPU. 
The notebook writes these values to `environment.json` on
every run, so the environment behind any given `results.csv` can always be checked.

## Benchmark instances

Every `.vrp` and `.sol` file is an unmodified copy from the CVRPLIB mirror at
[zhu-he/cvrp-data](https://github.com/zhu-he/cvrp-data). Three sets are used, eight
instances each: Set A from Augerat et al. (1995), 31 to 79 customers, with proven
optima; the X set from Uchoa et al. (2017), 100 to 279 customers; and the Golden set
from Golden et al. (1998), 240 to 480 customers. References for the X and Golden
sets are best known solutions rather than proven optima.

As Section 6.6 of the dissertation notes, the three scales come from three different
benchmark families, so moving from small to large changes the spatial layout, demand
pattern and depot placement as well as the number of customers. Results across
scales should be read with that in mind.

## Models and checkpoints

Both learned models are used for inference only, and neither was trained here. The
attention model comes from Kool, van Hoof and Welling (2019), at
[wouterkool/attention-learn-to-route](https://github.com/wouterkool/attention-learn-to-route),
loaded from the authors' `pretrained/cvrp_100` checkpoint. POMO comes from Kwon et
al. (2020), loaded from the `checkpoint-30500.pt` file released by the authors. Both
were trained on uniformly random 100-customer instances and are applied here
unchanged, which is itself one of the things the comparison sets out to measure.

## Attribution

`comparison.ipynb` is the code written for this dissertation. It covers instance
loading and the two distance conventions, the feasibility check and route costing,
the wrappers that drive all four solvers, the rescaling that adapts both pretrained
networks to CVRPLIB instances, the seeding scheme, the experiment loop and the six
charts.

None of the four methods themselves was created here. OR-Tools (Google) and HGS
(Vidal, 2022, through the hygese binding) are installed as libraries. The attention
model and POMO sit in `kool/` and `pomo/` as their authors' original code and
released weights. Nothing inside those two folders was edited.

All third-party code and data remain under their original licences.
