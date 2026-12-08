# Alzheimer's EEG Analysis and Synthetic Data Generation using GANs

## Project Overview

This project explores EEG (Electroencephalography) signal processing and synthetic EEG data generation using Generative Adversarial Networks (GANs).

The notebook focuses on loading and preprocessing EEG recordings, applying signal filtering, generating synthetic EEG samples, and exploring unsupervised clustering techniques.

The project is an experimental research implementation exploring the potential use of deep learning and generative models in EEG-based Alzheimer's disease research.

## Project Objectives

- Load and process EEG recordings in EEGLAB `.set` format.
- Apply bandpass filtering to EEG signals.
- Normalize and reshape EEG data for deep learning experiments.
- Build Generator and Discriminator neural networks.
- Explore synthetic EEG signal generation using GANs.
- Apply clustering techniques to generated signals.
- Visualize clustering results.

## Dataset

The project uses EEG recordings stored in `.set` format.

The dataset is accessed from Google Drive through Google Colab.

Expected dataset directory:

`/content/drive/MyDrive/EEG_derivatives`

The dataset files are not included in this repository. Users need to provide their own access to the EEG data.

## Methodology

### 1. EEG Signal Processing

- Loading EEG recordings using MNE.
- Applying a bandpass filter between 1 and 50 Hz.
- Flattening EEG signals.
- Padding or truncating signals to a fixed length of 1000 samples.
- Normalizing EEG data.

### 2. GAN Architecture

The notebook implements a GAN consisting of:

**Generator**
- Takes random noise as input.
- Uses fully connected layers.
- Generates synthetic EEG-like data.

**Discriminator**
- Receives real or generated EEG samples.
- Uses fully connected layers.
- Predicts whether an input sample is real or generated.

### 3. Synthetic Data Generation

The notebook includes experiments with GAN training and generation of synthetic EEG samples from random latent vectors.

### 4. Clustering and Visualization

KMeans clustering is applied to generated EEG samples, followed by visualization of the resulting clusters.

The notebook also contains an experimental approach using Transformer embeddings and Agglomerative Clustering. This section requires further implementation and validation.

## Technologies Used

- Python
- Google Colab
- MNE
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- TensorFlow / Keras
- Hugging Face Transformers
- GANs
- PCA
- KMeans
- Agglomerative Clustering

## Project Structure

```text
Alzheimer-EEG-GAN-Analysis/
│
├── Alzheimer's disease.ipynb
└── README.md
```

## How to Run

1. Clone or download this repository.
2. Open the notebook using Google Colab.
3. Mount your Google Drive.
4. Place the EEG `.set` files inside the expected `EEG_derivatives` directory.
5. Install the required dependencies.
6. Run the notebook cells sequentially.

## Current Limitations

- The dataset is stored externally and is not included in this repository.
- The current implementation uses simplified EEG preprocessing and fixed-length signal representations.
- One experiment assigns the same `AD` label to all EEG recordings; therefore, it does not provide valid multi-class disease classification.
- The GAN training implementation requires further debugging and validation. The notebook reports a warning that the GAN model has no trainable weights.
- The Transformer-based EEG representation experiment is incomplete and requires additional implementation.
- Generated signals have not been validated for clinical or physiological relevance.
- No reliable classification metrics or clinical diagnostic evaluation are provided.

## Future Improvements

- Improve EEG preprocessing and feature extraction.
- Correct and validate GAN training.
- Implement reliable patient-level labels.
- Evaluate synthetic EEG signal quality.
- Explore more suitable deep learning architectures for time-series EEG data.
- Perform quantitative evaluation and clustering validation.

## Project Status

**Experimental Research Project**

This project is intended for educational and research exploration. It is not a clinically validated diagnostic system and should not be used for medical diagnosis.

## Author

Developed as a machine learning and deep learning research project.
