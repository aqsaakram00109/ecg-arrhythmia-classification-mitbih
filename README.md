# ecg-arrhythmia-classification-mitbih
Beat-Level ECG Arrhythmia Classification on MIT-BIH

A reproducible benchmark of classical, deep and custom Residual–Squeeze-and-Excitation 1-D networks (ResSE1DNet) for 5-class (AAMI) heartbeat classification.

Status: research code. All reported numbers are produced by running the notebook; nothing in this repository is hard-coded.

1. Problem statement

Given a single-lead ECG heartbeat segment of 187 samples (125 Hz, about 1.5 s, one beat centred in the window), predict its AAMI class:

Label	Class	Meaning
0	N	Normal and bundle-branch / escape beats
1	S	Supraventricular ectopic beats
2	V	Ventricular ectopic beats
3	F	Fusion beats
4	Q	Unknown / paced beats

The data is strongly imbalanced (class N is more than 80 % of the beats), so accuracy alone is misleading. The primary metric is macro F1, supported by balanced accuracy, MCC, per-class sensitivity / specificity / PPV, macro AUROC / AUPRC and calibration error (ECE).

2. Research questions
ID	Question	Notebook section
RQ1	How do classical models, a standard 1-D CNN and the custom ResSE1DNet compare under an identical training budget?	7 – 8
RQ2	Is the gain from hyper-parameter tuning larger than seed-to-seed noise?	6, 8
RQ3	Which architectural components (SE attention, multi-scale stem, residual skips, dual pooling) actually help?	9
RQ4	Which classes are hardest, what are they confused with, and what does the network look at?	10
3. Dataset
Source: Kaggle shayanfazeli/heartbeat, derived from the MIT-BIH Arrhythmia Database (Moody & Mark, 2001) by Kachuee et al. (2018).
Files: mitbih_train.csv (about 87 k beats) and mitbih_test.csv (about 22 k beats), 188 columns each (187 samples plus the label).
The beats are already segmented, resampled to 125 Hz, zero-padded and min-max normalised by the dataset authors.
The data is not included in this repository (see the dataset licence). The notebook downloads it automatically via kagglehub, the Kaggle CLI, or a manual upload dialog.
4. Repository structure
text
.
├── ECG_Arrhythmia_MITBIH_Publication_Notebook.ipynb   # the full pipeline (run this)
├── README.md
├── figures/                  # created by the notebook: PNG (300 dpi), PDF, interactive HTML
├── results/                  # created by the notebook: CSV / JSON / Markdown tables
├── saved_models/             # model checkpoints (not committed; see .gitignore advice below)
├── processed_data/           # cleaned arrays (not committed)
└── raw_data/                 # Kaggle CSVs (not committed)
5. Pipeline overview
Environment and configuration. One CFG dictionary, per-run seeding, deterministic cuDNN, package versions recorded.
Data acquisition. Local cache, then kagglehub, then the Kaggle CLI, then manual upload.
Data-quality audit. Label integrity, NaN / Inf, amplitude range, exact duplicates, duplicates with conflicting labels, train/test overlap.
Exploratory analysis. Class distribution, mean waveforms, example beats, morphology descriptors, temporal correlation, PCA and t-SNE, interactive beat browser.
Preprocessing. Sanitisation, leakage control on the training set only (the official test set is never modified), idempotent min-max, stratified 85 / 15 train / validation split, class-weighted learning (no SMOTE, by design).
Models. Logistic Regression, Random Forest, XGBoost (default and tuned), Standard 1-D CNN, ResSE1DNet (default and tuned).
Fair tuning. Random search with the default configuration as trial 0, identical epoch budget and early stopping, tuning cost reported.
Evaluation. Multi-seed mean ± SD, bootstrap 95 % confidence intervals, paired bootstrap and exact McNemar tests.
Ablation. Removal of SE attention, multi-scale stem, residual skips and dual pooling.
Diagnostics. ROC / PR curves, reliability diagram, gradient saliency, learned-embedding t-SNE, error analysis, interactive explorers.
Auto-generated conclusions and best-model selection with five evidence-based reasons.
ResSE1DNet in one paragraph

A multi-scale stem (kernels 3 / 7 / 15) feeds three residual blocks with Squeeze-and-Excitation channel attention. Global average and max pooling are concatenated, followed by a small dropout-regularised classifier head. The architectural choices are treated as hypotheses and tested in the ablation study, not assumed to help.

6. How to run
Google Colab (recommended)
Open the notebook in Colab and choose Runtime → Change runtime type → GPU (T4).
First, a smoke test: set SMOKE_TEST = True in the configuration cell and run all. It uses synthetic data and tiny budgets to check that the pipeline runs end to end. Never publish smoke-test figures.
Set SMOKE_TEST = False and Run all. The default of 3 seeds, 25 epochs and the tuning searches takes a while on a T4.
If automatic download fails, the notebook asks you to upload mitbih_train.csv and mitbih_test.csv. If you use kagglehub or the Kaggle CLI you need Kaggle credentials.
Local
bash
git clone https://github.com/<USERNAME>/<REPO>.git
cd <REPO>
python -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install torch scikit-learn xgboost pandas numpy scipy matplotlib seaborn plotly ipywidgets kagglehub jupyter
jupyter lab ECG_Arrhythmia_MITBIH_Publication_Notebook.ipynb

Run a smoke test first with ECG_SMOKE_TEST=1 jupyter lab ... (or edit the flag in the notebook).

7. Outputs
Figures (figures/)
File	Content
fig01_class_distribution	Class counts (log scale) and train / test shares
fig02_mean_waveforms	Class-conditional mean ± SD waveforms
fig03_example_beats	Random example beats per class
fig04_descriptors	R-peak position, energy, active length by class
fig05_correlation_embeddings	Temporal correlation, PCA, t-SNE
fig06_split_stratification	Stratification check of the splits
fig07_tuning_search	Random-search results
fig08_leaderboard	Main metrics with seed error bars
fig09_training_dynamics	Loss and validation macro F1 curves
fig10_confusion_matrices	Row-normalised confusion matrices, all models
fig11_per_class_metrics	Per-class F1 and sensitivity heatmaps
fig12_accuracy_vs_speed	Macro F1 vs inference time
fig12b_metric_comparison_best_model	Accuracy / precision / recall / F1 comparison and per-class scores of the best model
fig13_ablation	Ablation study
fig14_roc_pr	One-vs-rest ROC and precision–recall curves
fig15_calibration	Reliability diagram
fig16_saliency	Gradient saliency on example beats
fig17_embedding_tsne	t-SNE of learned embeddings
fig18_error_analysis	Most confident mistakes per class
interactive_*.html	Interactive Plotly versions (open in a browser, nbviewer or GitHub Pages)

Each static figure exists as .png (300 dpi) and .pdf (vector).

Tables (results/)

leaderboard_mean_std.csv, leaderboard_means_numeric.csv, leaderboard_stds_numeric.csv, metric_comparison.csv, bootstrap_ci_macro_f1.csv, pairwise_comparisons.csv, per_class_best_model.csv, per_class_f1_all_models.csv, ablation.csv, resse_tuning_trials.csv, xgb_search_top.csv, data_audit.csv, cleaning_report.csv, split_table.csv, all_runs.csv, auto_conclusions.md, best_model_and_reasons.md, config.json, environment.json.

8. Results

Fill this section after running the notebook. Copy the numbers from results/leaderboard_mean_std.csv (mean ± SD over seeds). Do not copy numbers from a smoke test.

Model	Accuracy	Macro precision	Macro recall	Macro F1	MCC	Macro AUPRC
Logistic Regression						
Random Forest						
XGBoost (default)						
XGBoost (tuned)						
Standard 1D-CNN						
ResSE1DNet (default)						
ResSE1DNet (tuned)						

Best model (by macro F1): to be filled. See results/best_model_and_reasons.md for the five computed reasons.

Once the figures are committed, you can embed them, for example:

markdown
![Model comparison](figures/fig12b_metric_comparison_best_model.png)
![Confusion matrices](figures/fig10_confusion_matrices.png)
9. Reproducibility
Seeds: [42, 1337, 2024] (ablation: [42, 1337]), set per run, with a seeded batch generator and deterministic cuDNN flags.
Every run writes results/config.json and results/environment.json (library versions, GPU).
Results can still differ slightly across hardware and library versions; compare means and standard deviations, not single numbers.
10. Limitations (please read before citing any number)
No inter-patient protocol. The Kaggle files have no record IDs, so beats from the same patient can appear in training, validation and test. Scores are beat-level and are expected to be higher than patient-independent scores (de Chazal et al., 2004). For clinical claims use the original MIT-BIH records with the DS1 / DS2 split.
Single database, single lead (MLII), already resampled and normalised; no external validation.
Class Q mixes paced and unclassifiable beats and is not a clean physiological category.
Tuning budgets are small, and only XGBoost and ResSE1DNet are tuned; Logistic Regression, Random Forest and the standard CNN are not.
Three seeds give only a coarse estimate of training variance.
ResSE1DNet has more parameters than the baseline CNN (a capacity confound).
Saliency maps are qualitative and do not prove clinically meaningful feature use.
Only the beat waveform is used; rhythm context (RR intervals) is not available in this representation.
11. Suggested .gitignore
gitignore
raw_data/
processed_data/
saved_models/
*.zip
.ipynb_checkpoints/
__pycache__/
12. References
Moody G. B., Mark R. G. (2001). The impact of the MIT-BIH Arrhythmia Database. IEEE Eng. Med. Biol. Mag. 20(3):45–50.
Kachuee M., Fazeli S., Sarrafzadeh M. (2018). ECG heartbeat classification: a deep transferable representation. IEEE ICHI.
ANSI/AAMI EC57 (2012). Testing and reporting performance results of cardiac rhythm and ST segment measurement algorithms.
de Chazal P., O'Dwyer M., Reilly R. B. (2004). Automatic classification of heartbeats using ECG morphology and heartbeat interval features. IEEE Trans. Biomed. Eng. 51(7):1196–1206.
He K. et al. (2016). Deep residual learning for image recognition. CVPR.
Hu J., Shen L., Sun G. (2018). Squeeze-and-excitation networks. CVPR.
Chen T., Guestrin C. (2016). XGBoost: a scalable tree boosting system. KDD.
Bergstra J., Bengio Y. (2012). Random search for hyper-parameter optimization. JMLR 13:281–305.
13. Citation
bibtex
@misc{ecg_mitbih_resse1dnet,
  title  = {Beat-Level ECG Arrhythmia Classification on MIT-BIH: A Reproducible Benchmark with a Residual-SE 1-D Network},
  author = {<YOUR NAME>},
  year   = {2026},
  note   = {GitHub repository: https://github.com/<USERNAME>/<REPO>}
}
14. License and disclaimer


This is research code. It is not a medical device and must not be used for clinical decisions.
