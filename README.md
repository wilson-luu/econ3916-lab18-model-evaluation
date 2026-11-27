# Model Evaluation: The Curve, and What It Cannot Tell You

## Objective
I compared ROC curves, precision-recall curves, paired bootstrap intervals, and cost-based thresholds on an imbalanced classification problem to show why summary metrics alone cannot pick a model or an operating point.

## Methodology
* Simulated 8,000 cases of a rare outcome and held out a stratified test set where 11.8% of the rows were positive.
* Fitted a standardized logistic regression and drew both its ROC curve and its precision-recall curve on the test rows.
* Fitted a gradient-boosted tree classifier on the same split, compared ROC AUC, average precision, and precision at four recall targets, and ran a 500-resample paired bootstrap to estimate 95% intervals for the gaps between the two models.
* Built an expected-cost curve with a missed positive costing ten times a false alarm, selected the lowest-cost threshold using cross-validated training probabilities, and evaluated it once on the test rows against the 0.5 default.
* Swept the cost ratio from 2:1 to 50:1 for both models, tuning each threshold on the training rows and pricing it on the test rows to see whether the preferred model changed.
* Wrote a `roc_point()` function to compute the false positive rate and true positive rate directly at any threshold, and evaluated it at my chosen 10:1 threshold.

## Key Findings
* On the test rows, logistic regression achieved a ROC AUC of 0.8468 and an average precision of 0.4651 against the 11.8% positive prevalence.
* Against the boosted-tree model (ROC AUC 0.8431), the full test-set AUC difference was +0.0038 with a 95% paired bootstrap interval of [-0.0020, +0.0094], showing the two models could not be reliably ranked on this test set.
* At a 10:1 error cost ratio, choosing the threshold on the training rows gave 0.0905 and a test-row cost of 0.4692 per case, cutting expected cost roughly in half compared with 0.9437 at the default 0.5 threshold.
* Across cost ratios from 2:1 to 50:1, logistic regression was slightly cheaper at five of the six ratios and the boosted model slightly cheaper only at 5:1, though the gaps stayed small.
* Using `roc_point()` at my chosen 0.0905 threshold gave a false positive rate of 0.296 and a true positive rate of 0.823.
