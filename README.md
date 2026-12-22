# speech-stuttering-detection-correction
End-to-end speech stuttering detection and correction using EfficientNet-B0, Mel-Spectrogram, Whisper ASR and rule-based text correction.
# Speech Stuttering Detection and Correction Using EfficientNet-B0

## 1. Introduction

This project presents an end-to-end deep learning-based system for detecting and correcting speech stuttering. It combines audio processing, EfficientNet-B0-based multilabel classification, automatic speech recognition and text-to-speech technology.

## 2. Objectives

- Detect different types of speech disfluencies.
- Extract meaningful audio features using Mel-Spectrograms.
- Classify stuttering patterns using EfficientNet-B0.
- Transcribe speech using Whisper ASR.
- Apply rule-based text correction.
- Generate corrected speech using Text-to-Speech.

## 3. Technologies Used

- Python
- PyTorch
- EfficientNet-B0
- Librosa
- NumPy
- Scikit-learn
- Whisper ASR
- gTTS
- Google Colab

## 4. Dataset

The project uses a subset of the SEP-28k speech dataset, consisting of 4,712 audio clips.

The data is divided into:
- Training: 3,298 samples
- Validation: 707 samples
- Testing: 707 samples

## 5. Stuttering Categories

The model identifies six categories:
1. Sound Repetition
2. Word Repetition
3. Prolongation
4. Blocking
5. Interjection
6. No Stutter

## 6. Methodology

1. Input audio collection.
2. Audio preprocessing and noise reduction.
3. Mel-Spectrogram feature extraction.
4. Feature classification using EfficientNet-B0.
5. Speech transcription using Whisper.
6. Rule-based text correction.
7. Corrected speech generation using gTTS.

## 7. Model Performance

The proposed EfficientNet-B0 model achieved:

| Metric | Result |
|---|---:|
| Accuracy | 93.16% |
| Macro F1-score | 0.8313 |

## 8. Project Files

- `intreship_project.ipynb` – Main Google Colab implementation.
- `requirements.txt` – Python dependencies.
- `.gitignore` – Files excluded from Git tracking.

## 9. How to Run

1. Download or clone this repository.
2. Open `intreship_project.ipynb` in Google Colab.
3. Install the required Python dependencies.
4. Configure the dataset and audio file paths.
5. Run the notebook cells in sequence.

## 10. Future Scope

- Improve detection across different accents.
- Expand the training dataset.
- Support multiple languages.
- Develop real-time speech assistance.

## 11. Project Team

- Vani Kakhandaki
- Nikhita Mohan Naik
- Sahana G

KLE Technological University, Hubballi, India.
