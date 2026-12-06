
1. **Best model.** `ResSE1DNet (tuned)` has the highest mean macro-F1 (0.9230 ± 0.0029; seed-0 bootstrap 95 % CI
   [0.9101, 0.9321]) among 7 models.
2. **Accuracy hides rare-class errors.** For this model accuracy is 98.59 % but macro-F1 is 0.9230;
   the gap (6.3 points) comes from minority classes.
3. **Tuning – XGBoost.** Tuned vs default macro-F1 difference: -0.0002, which is within seed noise (no reliable difference) (seed SD ≈ 0.0012).
4. **Tuning – ResSE1DNet.** Tuned vs default: +0.0053, which is within seed noise (no reliable difference) (seed SD ≈ 0.0029). Same epoch budget for both; tuning cost 1108 s.
5. **Architecture vs baseline CNN (same budget).** Default ResSE1DNet vs Standard 1D-CNN: +0.1294, which exceeds seed noise (seed SD ≈ 0.0037); paired test: ΔF1 +0.1250, 95 % CI [+0.1129, +0.1369], McNemar p = 4.4e-219.
   The custom net has 564,845 vs 36,293 parameters, so capacity is a confound that this study cannot remove.
6. **Deep vs boosted trees.** Tuned ResSE1DNet vs tuned XGBoost: +0.0346, which exceeds seed noise (seed SD ≈ 0.0029); paired test: ΔF1 +0.0324, 95 % CI [+0.0232, +0.0418], McNemar p = 8e-26.
7. **Hardest class.** In `ResSE1DNet (tuned)` the lowest per-class F1 is for **F (Fusion)**, F1 = 0.815, sensitivity 0.870;
   its most frequent confusion is with **N** (11 of 162 beats).
8. **Ablation (macro-F1 change when a component is removed).** w/o SE attention: +0.0030; w/o multi-scale stem: -0.0040; w/o residual skips: -0.0749; avg-pool only: +0.0025. Treat changes smaller than the seed spread as inconclusive.
9. **Calibration.** ECE of `ResSE1DNet (tuned)` = 0.0093; lowest ECE among models: `ResSE1DNet (tuned)` (0.0093).
10. **Deployment cost.** Inference ≈ 35.2 ms per 1000 beats for `ResSE1DNet (tuned)` on CUDA (fastest: `Logistic Regression`).
