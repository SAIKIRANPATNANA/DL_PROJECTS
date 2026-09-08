# 🧠 Deep Learning Projects

This repository groups together my deep learning projects in one place for cleaner portfolio management, easier exploration, and reproducible machine learning workflows.

It covers computer vision, sequence modeling, convolutional architectures, digital signal processing (DSP), and end-to-end Audio AI systems.

---

## 🚀 Featured Audio AI Highlights

Recent additions and major upgrades in this repository spotlight modern audio digital signal processing (DSP) and deep convolutional architectures:

- **[`speech-noise-suppression`](./speech-noise-suppression)**:
  - **Speech Enhancement from Scratch**: End-to-end deep learning noise suppression in PyTorch without relying on pre-trained black-box models.
  - **DSP meets 2D U-Nets**: Converts 1D audio to 2D time-frequency representations via STFT, predicts an Ideal Ratio Mask (IRM) using a 6.2M parameter 2D Convolutional U-Net with skip connections, and reconstructs clean audio via iSTFT.
  - **Interactive Streamlit Studio**: Live audio player with dynamic noise injection (White, Pink, 60Hz Hum, Babble) and real-time SNR/SI-SDR improvement metric scorecards.
  - **Educational & Tested**: Includes automated unit tests asserting mathematical STFT roundtrip (< 10⁻⁴ error) and 4 Google Colab notebooks.

- **[`voice-based-gender-detection`](./voice-based-gender-detection)**:
  - **Modern Audio AI Pipeline (v2)**: Rebuilt from an internship baseline into a full 12-step Audio AI educational curriculum.
  - **Spectral Representations & 2D CNNs**: Replaces naive 1D temporal flattening with STFT, 80-band Log-Mel Spectrograms, and a 2D CNN with Global Average Pooling (GAP).
  - **Feature Engineering & Leakage Prevention**: 360-dim multi-moment statistical acoustic features and strict `GroupKFold` cross-validation preventing cross-utterance speaker leakage.
  - **Cybernetic Streamlit Studio**: Live browser microphone recording (`st.audio_input`), real-time acoustic scorecard ($F_0$ pitch tracking, VAD speech boundaries), Prediction Arena (CNN vs Random Forest vs baseline MLP), and Chaos Noise Lab.

---

## 📁 Included Projects

| Project | Domain / Focus | Key Tech & Architecture | Highlights |
|---|---|---|---|
| **[`speech-noise-suppression`](./speech-noise-suppression)** | Audio Enhancement | PyTorch, 2D U-Net, STFT / iSTFT, IRM, Streamlit | Real-time speech denoising with Ideal Ratio Masking & interactive player |
| **[`voice-based-gender-detection`](./voice-based-gender-detection)** | Audio Classification v2 | PyTorch, 2D CNN, Mel Spectrograms, DSP, Streamlit | Modern Audio AI pipeline, pitch $F_0$ tracking, VAD, and live studio |
| **[`bald-classification`](./bald-classification)** | Visual Classification | CNNs, Transfer Learning, Image Processing | Supervised deep learning for hair & baldness pattern categorization |
| **[`chicken-disease-classification`](./chicken-disease-classification)** | Veterinary Vision | CNNs, Image Classification, Deep Learning | End-to-end pipeline for poultry disease detection from fecal imagery |
| **[`child-classification`](./child-classification)** | Visual Categorization | CNNs, Supervised Deep Learning | Age group visual classification using convolutional networks |
| **[`gender-age-detector`](./gender-age-detector)** | Facial Attribute Estimation | Computer Vision, Multi-Task CNNs, OpenCV | Simultaneous facial age and gender prediction from image inputs |
| **[`pedestrian-detection`](./pedestrian-detection)** | Scene Understanding | Object Detection, Vision, Deep Learning | Bounding-box detection of pedestrians across complex visual scenes |
| **[`sign-language-recognition`](./sign-language-recognition)** | Gesture Sequence Modeling | CNN / RNN, Sequence Processing, Vision | Dynamic hand sign and gesture interpretation for accessibility |

---

## 🛠️ Tech Stack & Foundations

- **Deep Learning Frameworks**: PyTorch, TensorFlow, Keras
- **Audio & Digital Signal Processing**: librosa, soundfile, SciPy, torchaudio, STFT / iSTFT, Mel Spectrograms, MFCCs
- **Computer Vision**: OpenCV, PIL, Scikit-Image, Convolutional Neural Networks (CNNs), U-Nets
- **Interactive Apps & Deployment**: Streamlit, Python 3.10+
- **Evaluation & Validation**: scikit-learn, GroupKFold, SNR, SI-SDR, confusion matrices

---

## 📝 Notes

- Nested Git repositories have been removed so this repository can be pushed cleanly as a single grouped project hub.
- Large datasets and models are kept lightweight, cached, or bundled with Colab download scripts for reproducible workflows.
- Project folders continue to be actively maintained and updated with modern architectures and interactive demos.
