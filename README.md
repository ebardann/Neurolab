# Geometry of a Mental Task

Topological data analysis (TDA) for EEG: can the *shape* of functional connectivity tell rest apart from mental arithmetic?

The topological descriptor does not use electrode identity, so relabeling the electrodes gives the same features. On 36 unseen subjects it classifies recordings with **0.89 accuracy** (95% CI 0.79–0.97). This matches a band-power baseline (0.90) and a raw-connectivity baseline (0.88), all run through the same classifier.

## Contents

- `Geometry_of_a_Mental_Task.pdf`: the paper. It builds up the algebraic topology (simplicial and persistent homology), then gives the method, results and limitations.
- `TDA.ipynb`: the full pipeline, from data download to statistics and figures.

## Pipeline

1. **Data**: [EEGMAT](https://physionet.org/content/eegmat/1.0.0/) from PhysioNet. 36 subjects, eyes-closed rest and serial subtraction, 19 electrodes in the 10-20 montage.
2. **Preprocess**: resample to 160 Hz and take the first 15 non-overlapping 4 s windows of each recording, for 1080 windows in total.
3. **Connectivity**: alpha (8–13 Hz) and beta (13–30 Hz) band-pass, Hilbert transform, then wPLI (phase) and AEC (amplitude) give four 19×19 matrices per window.
4. **Homology**: convert each matrix to a dissimilarity `D = 1 − M` and compute Vietoris–Rips H0/H1 persistence with `ripser`.
5. **Vectorize**: for each block, an H0 death histogram, an H1 persistence image, Betti curves and persistence moments. That is 168 features per block and 672 per window. Each block is first centered on its dataset mean, so that the fixed bins line up.
6. **Classify**: per-subject z-scoring, then an RBF-SVM with nested, subject-grouped 5-fold cross-validation. The window predictions are pooled by majority vote into one label per recording.
7. **Stats**: bootstrap confidence intervals over subjects, and a sensitivity analysis over the persistence-image bandwidth (σ² = 1, 0.1, 0.01).

## Usage

```bash
pip install numpy scipy mne scikit-learn ripser persim matplotlib
jupyter notebook TDA.ipynb
```

Run the cells in order. The first run downloads the EDF files and caches the windows in `eegmat_windows.npz` and the features in `eegmat_features_cache.npz`. Later runs reuse these caches; delete them to recompute.
