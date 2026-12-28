# Final Project, Phase 2: Spoken Language Identification

A machine learning pipeline that identifies the language of audiobook clips in German, Italian, Korean, and Spanish. This was a group project by three students, listed on the report cover.

## Dataset

720 clips of about one minute each (180 per language), collected by the class in [Phase 1](../Final%20Project%20Phase%201). The audio files are not included.

## Method

1. **Data cleaning:** conversion to 16 kHz mono, amplitude normalization, and silence trimming.
2. **Feature extraction:** 126 features per clip, from the mean and standard deviation of MFCCs (with first and second deltas), spectral features, RMS energy, zero-crossing rate, and chroma.
3. **Classification:** SVM (RBF), Random Forest, Logistic Regression, and KNN on standardized features. The split (560 train, 160 test) is grouped by the ID in each filename.
4. **Clustering:** K-Means, Gaussian Mixture Model, and Agglomerative Clustering, visualized with PCA.

## Results

- **Classification:** all four models reached 100% test accuracy.
- **Clustering:** the silhouette score was highest at *k* = 8, the largest value tested. Cluster purity was 0.89 for K-Means, 0.83 for GMM, and 0.90 for Agglomerative Clustering.

**Limitation:** the filename IDs identify the student who collected each clip, not the narrator. The same narrator may therefore appear in both sets, and the perfect accuracy may partly reflect voice or recording characteristics. Testing on unseen narrators is needed to confirm generalization.

## Contents

- `Data_Cleaning_and_Feature_Extraction.ipynb`: audio cleaning and feature extraction
- `Classification.ipynb`: data split, leakage checks, and classifier training
- `Clustering.ipynb`: choice of *k*, clustering, and visualization
- `Evaluation.ipynb`: summary of all metrics
- `src/config.py`: paths and constants
- `src/data.py`: audio loading, cleaning, and feature extraction
- `src/modeling.py`: models, data splitting, metrics, and plots
- `Phase_2_ML_Project.pdf`: full report (in Persian)
- `Phase_2_ML_Project.zip`: LaTeX source of the report
- `ML2025FinalProject.pdf`: project brief
- `requirements.txt`: Python dependencies

## How to run

1. Install the dependencies: `pip install -r requirements.txt`
2. Place the dataset in `data/raw/ML Dataset/`, with one folder per language.
3. Create the output folder: `mkdir -p reports/figures`
4. Run the notebooks in the order listed above.
