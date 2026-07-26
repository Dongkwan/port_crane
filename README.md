# Cargo-Handling-Cycle Synchronous Order Analysis — Supporting Data

Numerical results, digital-twin parameters and run logs supporting the manuscript

> **Cargo-Handling-Cycle Synchronous Order Analysis for Condition Monitoring of
> Port-Crane Hoisting Drivetrains: Admissibility Conditions and Instrumentation
> Requirements from a Digital-Twin Study**
>
> Dong Kwan Kim¹\*, Yeon-Won Kim²
> ¹ Department of Computer Engineering, Mokpo National Maritime University, Mokpo, Republic of Korea
> ² Division of Marine Mechatronics, Mokpo National Maritime University, Mokpo, Republic of Korea
> \* Correspondence: agent4kim@gmail.com
>
> Submitted to *Machines* (MDPI), 2026.

## What this study is

A port-crane hoisting drivetrain runs in cargo-handling cycles a few seconds
long, carries a different container every cycle, and — because a laden container
is hoisted at roughly half the empty-spreader speed — turns at a speed that
differs between cycles by a factor of two. Constant-speed spectral analysis
cannot be accumulated across such cycles, and classical time synchronous
averaging has no tachometer index pulse to lock to on the low-speed stage.

The paper studies averaging synchronously with the **cargo-handling cycle**,
delimited by crane-controller events, and establishes the conditions under which
such averaging is admissible: the required speed-reporting accuracy, the angular
window length, the number of cycles, the minimum gear runout and the admissible
container-mass error. Because no public dataset combines intra-cycle
non-stationarity, inter-cycle speed variation and container-by-container load
variation, the study is conducted on a physics-based digital twin deliberately
built to violate the assumptions the method makes.

## Contents

```
data/
  simulation_parameters.json     complete parameter set of the digital twin,
                                 including the derived characteristic orders
                                 (GMF 20X, BPFO 3.20X, BPFI 4.80X, BSF 2.40X,
                                 FTF 0.40X)
  03_parametric_results.json     design-rule study: order-dependent degradation
                                 under speed-reporting error, angular window
                                 length, detectable severity, jitter tolerance
  04_acceptance_results.json     population-scale study: detection performance
                                 (ROC/AUC with bootstrap intervals, paired
                                 significance tests over 50 independent
                                 drivetrains per class), residual-runout
                                 requirement, container-mass error tolerance,
                                 distance from a perfect tachometer, generality
                                 across fault types and tooth counts, controlled
                                 verification of the coherent-gain law, noise and
                                 slip robustness, computational cost

figures/                         every figure in the manuscript, at full
                                 resolution

logs/                            stdout of each study, so that each number in the
                                 manuscript can be traced to the run that
                                 produced it
```

Each `results.json` is keyed by study; the keys match the section structure of
the manuscript.

## Source code

The source code of the digital twin and of the diagnostic pipeline is **not**
released, because the method is the subject of a pending patent application.

Sections 2.1 and 2.2 of the manuscript specify the twin, the processing chain and
every parameter — gear and bearing geometry, duty-cycle timing, load derating,
disturbance magnitudes, transfer-path resonances, angular resampling, the load
model, the coarse-to-fine alignment and the separated averaging — in sufficient
detail to permit independent reimplementation. `simulation_parameters.json`
mirrors those values in machine-readable form.

## Citation

Please cite the manuscript. A BibTeX entry will be added here once the article
is assigned a DOI.

## License

The contents of this repository are released under the
[Creative Commons Attribution 4.0 International licence (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/),
the same licence under which the article is published. See `LICENSE`.
