# ORD-4 reporting template

ORD-4 lists four items to report when run-to-failure data are labeled with an onset rule. Copy the block below into the methods section or the supplementary material of a study and fill in one block for each onset rule used to label data. Each item is computed from quantities that a study already has.

ORD-4 is a disclosure list rather than a quality criterion: it makes the implementation of the rule visible, so that labels and RUL results can be compared across studies.

```text
ORD-4 report

Study / dataset(s):
Onset rule (labeler):

1. Rule and false-alarm rate
   Rule and health indicator:
   Parameters (for example k, lambda and L, kappa and H, or p):
   False-alarm rate (or in-control run length) under the protocol used:
   How the false-alarm rate was obtained (simulated null, held-out healthy data, other):

2. Baseline protocol
   Phase-I window (records used to estimate the in-control statistics):
   Estimator of the mean and the standard deviation:
   Cleaning of the Phase-I window (none, iterative, other):
   First record at which an alarm may start:
   Confirmation count (consecutive alarms needed to declare an onset):
   Does the protocol need the trajectory length (yes/no):

3. Label set
   Firing coverage (trajectories on which the rule fires / all trajectories):
   Treatment of non-firing trajectories (excluded, labeled healthy, censored):
   Weighting (per record or per bearing):
   Positive rate per trajectory, with the list of bearings:

4. RUL target and scored records
   RUL target on which each model is scored (the labeler's own target or a common reference):
   Scored records relative to every labeler's onset:
   Scored records relative to every labeler's training records:
   Evaluation measure(s):
```

## Why each item matters

| Item | Finding of the study |
|---|---|
| 1 | At conventional settings, control charts raised false alarms on 0.50 to 0.67 of degradation-free XJTU-SY series, and the RMS detectors 3sig_rms, ma3sig and ma5sig on at most 0.046; at a matched rate, their label disagreement fell from 0.70 to 0.20. |
| 2 | Starting the alarm search after Phase I changed the EWMA onset scaling from -1.22 to +0.07. |
| 3 | The four combinations of treatment and weighting of non-firing trajectories gave positive rates from 0.357 to 0.678 for one rule. |
| 4 | Over the primary scoring set, every reversal in RUL error involved the labeler whose training targets covered approximately the scored relative-life interval; other scoring sets reversed other comparisons. |

See the [project page](../README.md) for the study and its citation.
