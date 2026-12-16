# DNA Sequence Classification Using Machine Learning

A Computational Biology project that investigates whether classical machine learning models can distinguish human non-TATA promoter DNA sequences from non-promoter sequences using k-mer features.

The project is implemented in Python as a Google Colab notebook. It compares eight classification algorithms, explores hyperparameter optimization, and evaluates the models' predictive performance and computational efficiency.

## Dataset

The project uses the `human_nontata_promoters` dataset (version 0) from [Genomic Benchmarks](https://github.com/ML-Bioinfo-CEITEC/genomic_benchmarks).

| Dataset characteristic | Value |
| --- | ---: |
| Total sequences | 36,131 |
| Sequence length | 251 nucleotides |
| Training sequences | 27,097 |
| Testing sequences | 9,034 |
| Number of classes | 2 |

The notebook uses the dataset's official training and testing splits and intends to encode promoters as class 1 and non-promoters as class 0. The dataset is loaded programmatically using `HumanNontataPromoters`; no manual dataset upload is required.

## Methodology

1. **Dataset loading and validation:** inspect sequence lengths, missing values, nucleotide characters, duplicate sequences, class distribution and train-test overlap.
2. **Feature extraction:** convert DNA sequences into numerical k-mer count vectors with `CountVectorizer`. The baseline uses 4-mers, while the tuning procedure explores alternative k-mer lengths.
3. **Model training:** train classical classifiers on the official training split, using count or normalized features as appropriate.
4. **Hyperparameter optimization:** use `RandomizedSearchCV` with stratified five-fold cross-validation, F1 scoring, and a fixed random seed of 42. The search evaluates up to five parameter combinations per model.
5. **Evaluation:** assess model performance on the held-out test split using accuracy, precision, recall, F1-score, ROC curves, precision-recall curves and confusion matrices.
6. **Additional analysis:** examine training and prediction time, linear SVM k-mer coefficients, and GC content among correctly and incorrectly classified sequences.
7. **Export:** save the tuned search objects with Joblib and optionally copy the model artifact to Google Drive.

## Models

- Support Vector Machine (LinearSVC)
- Random Forest
- Multinomial Naive Bayes
- Logistic Regression
- K-Nearest Neighbors (KNN)
- Decision Tree
- Gradient Boosting
- AdaBoost

## Preliminary Results

The following figures are transcribed from the notebook's saved baseline and optimized test-set results tables.

| Model | Baseline F1-score | Tuned test accuracy | Tuned test F1-score |
| --- | ---: | ---: | ---: |
| SVM | 0.8206 | 0.8813 | 0.8880 |
| Random Forest | 0.8898 | 0.8862 | 0.8865 |
| Naive Bayes | 0.7757 | 0.7799 | 0.7837 |
| Logistic Regression | 0.8026 | 0.8882 | 0.8940 |
| KNN | 0.8576 | 0.9799 | 0.9815 |
| Decision Tree | 0.8477 | 0.8262 | 0.8361 |
| Gradient Boosting | 0.8446 | 0.8889 | 0.8941 |
| AdaBoost | 0.8113 | 0.7925 | 0.7989 |

Random Forest achieved the highest baseline F1-score in the saved results. Tuned KNN achieved the highest recorded cross-validation F1-score (0.9710) and the highest reported test accuracy and F1-score. Its sampled best configuration used 6-mers and five neighbors. The tuned Random Forest used a smaller, 50-tree configuration than the 200-tree baseline.

**Reproducibility note:** These figures describe saved notebook outputs, not an independently verified rerun. Some saved confusion matrices have class totals inconsistent with the recorded label distribution. Re-execute the notebook from a fresh runtime and reconcile label mapping, confusion matrices and metrics before treating these results as final. Computational performance also varies with hardware and package versions.

## Getting Started

### Option 1: Google Colab (recommended)

1. Open [Google Colab](https://colab.research.google.com/).
2. Select **File > Open notebook > GitHub**, choose this repository, and open `Copy_of_CompBio_Project.ipynb`.
3. Download `requirements.txt` from the repository and upload it through Colab's Files sidebar.
4. Add and run the following cell before the imports:

   ```python
   %pip install -r /content/requirements.txt
   ```

5. Run the notebook from top to bottom. Restart the runtime if requested after installing dependencies.
6. When prompted at the final cell, authorize Google Drive only if you want to copy the trained model to your Drive. Otherwise, skip that cell.

An internet connection is required to install dependencies and retrieve the genomic dataset. Hyperparameter tuning took roughly 54 minutes in the recorded run and may take longer or shorter on another runtime.

### Option 2: Local Jupyter Notebook

From a terminal in a downloaded or cloned copy of this repository:

```bash
python -m venv .venv
```

Activate the environment:

- Windows PowerShell: `.\.venv\Scripts\Activate.ps1`
- Linux/macOS: `source .venv/bin/activate`

Install dependencies and Jupyter:

```bash
python -m pip install -r requirements.txt
python -m pip install jupyter
jupyter notebook
```

Open the project notebook and run its cells in order. Skip the final Google Drive mounting and copying cell, which is specific to Colab.

## Project Structure

```text
.
├── Copy_of_CompBio_Project.ipynb  # Main research notebook
├── requirements.txt              # Python dependencies
├── README.md                     # Project documentation
└── .gitignore                    # Excludes temporary and large artifacts
```

The notebook generates `best_fast_models.joblib` after tuning. Keep this file outside Git unless it is intentionally distributed using an appropriate large-file or artifact storage service. Only load Joblib artifacts from trusted sources.

## Dependencies

- NumPy and pandas
- Matplotlib and seaborn
- Scikit-learn
- Genomic Benchmarks and PyTorch
- Joblib and Jinja2

The requirements file lists the project dependencies, but does not pin every package to a specific version. For exact experimental replication, record the versions from a successful runtime and retain them alongside the results.

## Limitations

- The study focuses on one benchmark and one sequence length; the results should not be assumed to generalize to other promoter datasets or organisms.
- K-mer counts summarize local sequence composition rather than explicitly preserving all positional or long-range relationships.
- The optimization search is intentionally limited to reduce execution time and may not find globally optimal hyperparameters.
- The saved data validation output flags one test sequence containing an ambiguous nucleotide (N); the notebook does not remove that sequence.
- Baseline k-mer screening fits the vocabulary before cross-validation; the tuned pipelines fit preprocessing within the cross-validation folds.
- Reported classification metrics are experimental benchmark results, not evidence of clinical readiness.

## Reference

Grešová, K., Martinek, V., Čechák, D., Šimeček, P., & Alexiou, P. (2023). Genomic benchmarks: A collection of datasets for genomic sequence classification. *BMC Genomic Data*, 24, 25.

See the [Genomic Benchmarks repository](https://github.com/ML-Bioinfo-CEITEC/genomic_benchmarks) for dataset documentation and citation information.

## Project Context

Developed as a university Computational Biology project for academic and educational purposes.
