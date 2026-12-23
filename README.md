# Neuroscientist

Neuroscientist is an experimental Jupyter notebook for exploring neuroscience data and machine-learning workflows. It combines EEG/MEG processing, fMRI and MRI visualization, synthetic EEG data generation, statistical testing, and supervised-learning examples.

> **Research notebook:** This project is for learning and experimentation. It is not a clinically validated diagnostic or treatment system.

## What the notebook covers

- **EEG/MEG processing with MNE**
  - Loads the MNE sample auditory/visual dataset.
  - Applies a 1–40 Hz band-pass filter.
  - Finds events and creates epochs.
  - Builds evoked responses for auditory and visual events.
  - Demonstrates forward solutions and dSPM source localization.
- **fMRI and MRI visualization with Nilearn and NiBabel**
  - Downloads and preprocesses sample OpenNeuro and Nilearn datasets.
  - Extracts a 3D volume from a 4D fMRI image.
  - Displays statistical maps, glass-brain views, and MNI152 anatomy.
  - Demonstrates loading and visualizing custom NIfTI (`.nii`/`.nii.gz`) files.
- **Synthetic EEG data**
  - Generates alpha, beta, delta, and theta band values.
  - Creates stress-level and sleep-quality labels for classification experiments.
- **Statistical analysis**
  - Runs independent t-tests for EEG frequency bands.
  - Includes missing-value handling and class-imbalance experiments.
- **Machine and deep learning**
  - Compares Random Forest, logistic regression, SVM, MLP, and K-nearest neighbors models.
  - Includes cross-validation, grid search, SMOTE, feature scaling, and a TensorFlow/Keras neural network example.

## Repository contents

| File | Purpose |
| --- | --- |
| [`neuroscience.ipynb`](neuroscience.ipynb) | Main notebook containing all examples and saved outputs |
| [`LICENSE`](LICENSE) | MIT license |
| [`.gitignore`](.gitignore) | Git ignore rules |
| [`README.md`](README.md) | Project documentation |

## Requirements

The notebook uses Python 3 and the following libraries:

```text
mne
nilearn
nibabel
numpy
pandas
scipy
scikit-learn
imbalanced-learn
matplotlib
tensorflow
```

MNE and Nilearn download example datasets automatically in some cells, so internet access and sufficient disk space are required for those sections.

## Quick start

### Jupyter

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install mne nilearn nibabel numpy pandas scipy scikit-learn imbalanced-learn matplotlib tensorflow jupyter
jupyter notebook neuroscience.ipynb
```

### Google Colab

1. Open `neuroscience.ipynb` in Google Colab.
2. Run the notebook cells from top to bottom.
3. Install the packages in cells that begin with `pip install` if they are not already available.
4. Update local file paths where noted, especially for CSV and NIfTI inputs.

## Data inputs

### EEG and CSV data

Most model examples expect a CSV file containing the following columns:

| Column | Description |
| --- | --- |
| `alpha` | Alpha frequency-band values |
| `beta` | Beta frequency-band values |
| `delta` | Delta frequency-band values |
| `theta` | Theta frequency-band values |
| `stress_level` | Binary or categorical stress label |
| `sleep_quality` | Target sleep-quality label |

Example CSV structure:

```csv
alpha,beta,delta,theta,stress_level,sleep_quality
10.2,18.4,2.1,6.3,0,1
12.8,15.7,3.4,5.9,1,2
```

Several cells use `/content/large_eeg_data.csv` or `eeg_data.csv`. Replace these paths with the location of your own CSV file before running them. The notebook also creates a generated dataset, but generated data has not been validated against real clinical or research recordings.

### MRI and fMRI data

NIfTI examples expect `.nii` or `.nii.gz` files. Replace placeholders such as `path_to_your_brain_image.nii` and `/path/to/your/brain_image.nii` with a real local image path.

## Running the notebook

The notebook contains multiple independent experiments and repeated implementation attempts. It is recommended to run the relevant section rather than execute every cell automatically.

Known setup considerations:

- MNE sample and `fsaverage` datasets must be downloaded and available to the kernel.
- Some MNE source-localization examples depend on a correctly configured `subjects_dir`.
- Nilearn `fetch_openneuro_dataset` examples may require network access and a specific dataset version.
- Some saved cells are designed for Google Colab paths under `/content`.
- Placeholder NIfTI paths and external CSV paths must be changed for your environment.
- Several saved results contain environment-specific output and may differ from a clean execution.

## Example workflow

1. Install the dependencies.
2. Run the MNE section to load and filter sample EEG data.
3. Run the Nilearn/NiBabel section to explore fMRI or MRI images.
4. Generate the synthetic EEG CSV or load a local EEG CSV.
5. Standardize the EEG features.
6. Run statistical tests and model comparisons.
7. Review confusion matrices, classification reports, feature importance, and cross-validation results.

## Limitations

- The notebook is an exploratory collection rather than a finalized, reproducible pipeline.
- Synthetic data does not represent real physiological measurements.
- Results may vary with package versions and dataset availability.
- Several examples contain placeholder paths or outdated API arguments.
- The machine-learning examples are demonstrations and should not be used for medical diagnosis.
- The saved outputs may include errors from interrupted or incomplete executions.

## Contributing

Contributions are welcome. Good areas for improvement include:

- Adding a `requirements.txt` or `environment.yml`.
- Reorganizing the notebook into clear, independently runnable sections.
- Adding real input validation and tests.
- Replacing Colab-only paths with local or configurable paths.
- Cleaning duplicate experiments and outdated API calls.
- Adding a reproducible example dataset.

## License

This project is licensed under the [MIT License](LICENSE).