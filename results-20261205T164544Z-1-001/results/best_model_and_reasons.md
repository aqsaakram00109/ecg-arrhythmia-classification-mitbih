
## 🏆 Best model: **ResSE1DNet (tuned)**

Selection rule: highest mean macro-F1 across seeds (0.9230 ± 0.0029).
Accuracy 98.59 % · macro-precision 0.9196 · macro-recall 0.9273 · macro-F1 0.9230.

**Five reasons (all measured on the held-out test set of this run):**

1. **Highest overall class-balanced score.** Macro-F1 rank: **#1 of 7** (leader). It leads the runner-up `ResSE1DNet (default)` by +0.0064 macro-F1 (paired-bootstrap 95 % CI [+0.0002, +0.0128], McNemar p = 0.061); the interval excludes zero, so the lead is statistically supported.
2. **Precision and recall are both strong, not just accuracy.** Macro-precision rank **#1 of 7** (leader); macro-recall rank #2 of 7 (not the leader – a trade-off). High precision means few false alarms; high recall means few missed arrhythmias.
3. **Best protection of its weakest class.** Its lowest per-class F1 is 0.815 (class F); rank of this worst-class F1 among models: **#1 of 7** (leader). A model that rescues the rare classes is more useful clinically than one that only wins on N.
4. **Training stability.** Seed standard deviation of macro-F1 is 0.0029; stability rank (lower SD is better): #4 of 6 (not the leader – a trade-off).
5. **Trustworthy probabilities.** Macro-AUPRC rank **#1 of 7** (leader); calibration error ECE = 0.0093, ECE rank **#1 of 7** (leader). Good ranking quality and calibration let a clinician threshold or triage predictions safely.

*How to read this:* a reason marked "not the leader" is an honest trade-off, not a win. If several reasons say "not the leader", the choice of best model rests on macro-F1 alone and should be described that way in the paper.
