# Bearing_RUL

Onset rules, degradation labels and remaining-useful-life (RUL) evaluation in run-to-failure bearing data.

![Status](https://img.shields.io/badge/status-manuscript%20under%20review-orange)
![Datasets](https://img.shields.io/badge/datasets-XJTU--SY%20%7C%20FEMTO%20%7C%20IMS%20%7C%20NSK%206205-blue)
![Bearings](https://img.shields.io/badge/bearings-33-blue)
![Onset rules](https://img.shields.io/badge/onset%20rules-10%20rules%2C%2067%20designs-blue)

This is the project page of the article

> Anh Nguyen Vu Minh, Cao-Phuc Ha, Nguyen Le Thai, Huu-Tho Nguyen and Phu-Nguyen Le, "Effect of Onset Rules and Their Implementation on Degradation Labels and Remaining-Useful-Life Evaluation in Run-to-Failure Bearing Data," manuscript under review, 2026.

The page introduces the study, its framework and its main results. It does not hold the analysis code; see [Materials](#materials).

## Contents

- [Overview](#overview)
- [Framework](#framework)
- [Main findings](#main-findings)
- [Results](#results)
- [Datasets](#datasets)
- [Onset rules and baseline protocols](#onset-rules-and-baseline-protocols)
- [Guide: reporting an onset rule with ORD-4](#guide-reporting-an-onset-rule-with-ord-4)
- [Materials](#materials)
- [Repository structure](#repository-structure)
- [Citation](#citation)
- [Contact](#contact)
- [Acknowledgment](#acknowledgment)
- [Copyright](#copyright)

## Overview

Many data-driven bearing prognostics methods need a degradation label for each vibration record, but run-to-failure datasets do not record when degradation begins. Studies therefore label such data with an onset rule, such as a three-sigma threshold or a control chart, and rarely report how the rule was implemented.

This study treats that implementation as part of the experiment. It varies the implementation of ten onset rules and 67 rule designs under six baseline protocols and matched false-alarm rates, on 33 bearings from four public datasets, and follows the effect from the onsets to the degradation labels and to the evaluation of RUL models. The new analyses followed an internally dated plan written before they were run; post hoc additions are labeled as such.

The study makes three contributions.

1. Onsets. It audits how onset rules are implemented. Whether alarms may start inside the Phase-I window and how false alarms are calibrated changed how onsets scale with test length, and chart-detector contrasts were substantially reduced when the alarm start and the false-alarm rate were matched.
2. Labels. It decomposes what these choices do to the labels: the share of records labeled degraded, the distance between RUL targets, and the treatment and weighting of trajectories on which a rule never fires, of which a Kaplan-Meier summary is one case.
3. RUL evaluation. It scores RUL models trained under different labelers on a common retrospective reference and common records. Model-ranking reversals remained possible, but which comparisons reversed depended on the scored records, the training records, the evaluation measure and the model inputs.

A four-item checklist, ORD-4, lists what a study should report about its onset rule ([Guide](#guide-reporting-an-onset-rule-with-ord-4)).

## Framework

![Framework of the study](assets/fig1_framework.png)

The data, the health indicators and the prediction models are held fixed. Five implementation factors are varied: (1) the onset rule and its design, (2) the baseline protocol, (3) the false-alarm calibration, (4) the treatment and weighting of trajectories on which a rule never fires, and (5) the target and the records on which RUL models are scored.

## Main findings

| Topic | Finding |
|---|---|
| Onset scaling | Whether alarms may start inside the Phase-I window and how false alarms are calibrated changed how onsets scale with test length, although the intervals are wide. Starting the alarm search after Phase I changes the EWMA slope from -1.22 to +0.07. |
| False alarms | At conventional settings, the two control charts raise false alarms on 0.50 to 0.67 of degradation-free XJTU-SY series, and the RMS detectors R1, R4 and R5 on at most 0.046. |
| Matched false-alarm rate | At a common 5% false-alarm rate under a simulated null, chart-detector label disagreement on XJTU-SY fell from 0.70 to 0.20 under a retrospective protocol and from 0.50 to 0.16 under a prospective one. |
| Share labeled degraded | At conventional settings, the charts labeled 0.96 to 0.97 of XJTU-SY records degraded under the retrospective protocol and 0.74 to 0.77 under the prospective one. |
| Non-firing trajectories | The four combinations of treatment and weighting of trajectories on which a rule never fires give positive rates from 0.357 to 0.678 for one rule, and a censored estimate equals one of them. |
| RUL model rankings | On a common retrospective reference, model-ranking conclusions depended on the training and scored records. The reversals observed on FEMTO, where the fixed-fraction labeler's training targets covered approximately the scored relative-life interval, disappeared on a labeler-independent late-life scoring set examined post hoc, while other reversals appeared on XJTU-SY. |

## Results

<table>
  <tr>
    <td width="50%" valign="top"><img src="assets/fig2_protocol_gap.png" alt="Detector-chart gap in onset scaling"></td>
    <td width="50%" valign="top"><img src="assets/fig3_onset_fraction.png" alt="Onset fraction against trajectory length"></td>
  </tr>
  <tr>
    <td valign="top">Detector-chart gap in onset scaling under four baseline protocols: the median β<sub>1</sub> − 1 of the three RMS detectors minus that of the two charts, on the bearings with at least 80 records. Filled markers: conventional settings; open markers: rules calibrated to a 5% false-alarm rate; lines: 95% bearing-bootstrap intervals.</td>
    <td valign="top">Onset fraction against trajectory length on XJTU-SY, by operating condition: P-retro on all bearings (top) and P-prospective on the bearings with at least 80 records (bottom). Both axes are logarithmic, so the slope of a point cloud is β<sub>1</sub> − 1. Dotted line: an alarm at record 20.</td>
  </tr>
</table>

![Consequences of the implementation for the labels](assets/fig4_labels.png)

Consequences of the implementation for the labels. (a) Share of XJTU-SY records labeled degraded under each protocol (dot: family median; line: range). (b) Median chart-detector label disagreement and (c) median RUL-target distance, at conventional settings (filled) and at a matched 5% false-alarm rate (open).

![RUL evaluation on a common reference](assets/fig5_rul.png)

RUL evaluation under four labelers, P-prospective, conventional settings. (a) Targets of three labelers on one bearing, the common reference and the scored records. (b), (c) C-common RMSE over the pre-specified primary scoring set, one marker per model and labeler, in leave-one-bearing-out cross-validation.

## Datasets

Four public run-to-failure datasets, 33 bearings in total. No raw dataset is redistributed here; each keeps the terms of its provider.

| Dataset | Bearings used | Operating conditions | Record | Records per trajectory (total) | Test stopped when | Trajectories with at least 80 records | Source |
|---|---|---|---|---|---|---|---|
| XJTU-SY | 15 of 15 | 35 Hz, 12 kN; 37.5 Hz, 11 kN; 40 Hz, 10 kN | 1.28 s, 2 axes, 25.6 kHz, every minute | 42 to 2538 (9216) | amplitude above ten times its normal-stage maximum, or above 20 g | 13 | [XJTU-SY datasets](https://biaowang.tech/xjtu-sy-bearing-datasets/) |
| FEMTO | 13 of 17 | 1800 rpm, 4.0 kN; 1650 rpm, 4.2 kN; 1500 rpm, 5.0 kN | 0.1 s, 2 axes, 25.6 kHz, every minute | 38 to 466 (3018) | vibration amplitude exceeds 20 g | 11 | [NASA Prognostics Data Repository](https://www.nasa.gov/intelligent-systems-division/discovery-and-systems-health/pcoe/pcoe-data-set-repository/) |
| IMS | 4 failed of 12 | 2000 rpm, 6000 lb, three tests of four bearings | 1.024 s, 1 axis, 20 kHz, about every 30 minutes | 328 to 2108 (3874) | debris on a magnetic plug exceeds a set level | 4 | [NASA Prognostics Data Repository](https://www.nasa.gov/intelligent-systems-division/discovery-and-systems-health/pcoe/pcoe-data-set-repository/) |
| NSK 6205 | 1 | 1770 to 1780 rpm | about 78 s, 2 axes, 25.6 kHz, every hour | 129 (129) | bearing temperature exceeds 85 °C and vibration exceeds 9 m/s² | 1 | [Mendeley Data](https://doi.org/10.17632/5hcdd3tdvb.6) |

The health indicators are the RMS and the kurtosis of each record.

## Onset rules and baseline protocols

Ten onset rules in three families, with their conventional settings:

| ID | Rule | Family | Indicator | Conventional setting |
|---|---|---|---|---|
| R1 | 3sig_rms | detector | RMS | k = 3 |
| R2 | 3sig_kurt | detector | kurtosis | k = 3 |
| R3 | ma2sig | detector | moving average of RMS | k = 2 |
| R4 | ma3sig | detector | moving average of RMS | k = 3 |
| R5 | ma5sig | detector | moving average of RMS | k = 5 |
| R6 | ewma | control chart | RMS | λ = 0.2, L = 3 |
| R7 | cusum | control chart | RMS | κ = 0.5σ, H = 5σ |
| R8 | pct02 | percentile rule | none | p = 0.02 |
| R9 | pct05 | percentile rule | none | p = 0.05 |
| R10 | pct10 | percentile rule | none | p = 0.10 |

The same trajectories are also labeled by 67 designs: 25 EWMA and 20 CUSUM charts, 9 thresholds, 3 moving-average detectors, and 10 charts with autocorrelation-corrected or adaptive limits.

Six baseline protocols set how the in-control statistics are estimated and where the alarm search starts, with n the trajectory length and n_b = max(5, ⌊0.2n⌋):

| Protocol | Phase-I window | Estimator of μ, σ | Phase-I cleaning | Alarm search starts at | Needs n |
|---|---|---|---|---|---|
| P-retro | first n_b records | mean, standard deviation | none | 0 | yes |
| P-II | first n_b records | mean, standard deviation | none | n_b | yes |
| P-robust | first n_b records | median, 1.4826 × MAD | none | 0 | yes |
| P-iter | first n_b records | mean, standard deviation | iterative | n_b | yes |
| P-fixed(N0) | first N0 records | mean, standard deviation | none | N0 | no |
| P-prospective | first 20 records | mean, standard deviation | iterative | 20 | no |

False-alarm calibration. The threshold detector, the moving-average detector, EWMA and CUSUM are calibrated by bisection on simulated null series so that the false-alarm rate is 5%, with 1% and 10% as sensitivity levels.

RUL evaluation. Four rules serve as labelers: 3sig_rms, ma5sig, ewma and pct05. Nine models are trained under each labeler: linear regression on RMS, ridge regression, k-nearest neighbors, gradient boosting, extra trees, random forest, a two-stage exponential degradation model, and GRU and TCN sequence models. Cross-validation holds out one bearing at a time, and every model is scored on a common retrospective reference.

## Guide: reporting an onset rule with ORD-4

ORD-4 lists four items to report when run-to-failure data are labeled with an onset rule. It is a disclosure list rather than a quality criterion: each item is computed from quantities that a study already has.

| Item | Report | Why it matters in this study |
|---|---|---|
| 1 | The rule, its parameters and its false-alarm rate (or in-control run length) under the protocol used | At conventional settings, charts raise false alarms on 0.50 to 0.67 of degradation-free XJTU-SY series, RMS detectors R1, R4 and R5 on at most 0.046; at a matched rate, their label disagreement falls from 0.70 to 0.20. |
| 2 | The baseline protocol: the Phase-I window, its cleaning, where the alarm search starts, and the confirmation count | Starting the alarm search after Phase I changes the EWMA slope from -1.22 to +0.07. |
| 3 | The label set: firing coverage, the treatment and weighting of non-firing trajectories, and the positive rate per trajectory with the list of bearings | The four combinations of treatment and weighting give rates from 0.357 to 0.678 for one rule, and a censored estimate equals one of them. |
| 4 | The RUL target on which each model is scored, and the scored records relative to every labeler's onset and training records | Over the primary scoring set, every reversal in RUL error involved the labeler whose training targets covered approximately the scored relative-life interval; other sets reversed other comparisons. |

How to use it:

1. Copy the template in [docs/ORD-4_template.md](docs/ORD-4_template.md) into the methods section or the supplementary material of a study.
2. Fill in one block for each onset rule used to label data.
3. Report the values under the same protocol and on the same bearings as the results they accompany.

## Materials

This repository is a project page: it holds an overview of the study and the figures of the article, not the analysis code. The configurations, model settings and full results are in the supplementary material of the article. The code, the derived labels and the dated analysis plan are available from the authors on request; please write to the address under [Contact](#contact).

## Repository structure

```
Bearing_RUL/
  README.md              this page
  CITATION.cff           citation metadata
  assets/                figures of the article (PNG)
  docs/ORD-4_template.md fill-in template of the ORD-4 reporting checklist
```

## Citation

If this work is useful to you, please cite the article:

```bibtex
@unpublished{nguyenvuminh2026onset,
  author = {{Anh Nguyen Vu Minh} and {Cao-Phuc Ha} and {Nguyen Le Thai} and {Huu-Tho Nguyen} and {Phu-Nguyen Le}},
  title  = {Effect of Onset Rules and Their Implementation on Degradation Labels and Remaining-Useful-Life Evaluation in Run-to-Failure Bearing Data},
  note   = {Manuscript under review},
  year   = {2026}
}
```

The citation metadata are also in [CITATION.cff](CITATION.cff).

## Contact

Anh Nguyen Vu Minh<br>
Department of Artificial Intelligence, FPT University, Ho Chi Minh City, Vietnam<br>
Email: [anhnvmse203412@gmail.com](mailto:anhnvmse203412@gmail.com)

## Acknowledgment

The authors thank Vietnam Aerospace University for supporting this research during the 2026-2027 academic year, and the research groups that collected and released the XJTU-SY, FEMTO, IMS and NSK 6205 run-to-failure datasets.

## Copyright

Copyright (c) 2026 the authors. The text and figures on this page present the article under review; please cite the article when referring to them.
