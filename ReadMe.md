# Audio Deepfake Detection System

This project implements a complete audio deepfake detection pipeline that leverages **VGGish embeddings**, **classical machine learning models**, and **deep learning architectures** (CNN, LSTM, Transformer, and Hybrid models). The best-performing model is deployed through an interactive **Gradio** web interface for real-time analysis.

---

## 🚀 Overview

The system detects manipulated or synthetic speech from real audio using a hybrid **LSTM + Transformer** model trained on **VGGish 128-D embeddings** derived from the **ASVspoof 2021 Deepfake (DF)** dataset.  
It provides both command-line and graphical (Gradio) interfaces for testing and visualization.


## 📁 Project Structure

```plaintext
AUDIO_DETECTION/
│
├── data/                         
│   └── # Dataset and related files
│
├── models/
│   ├── vggish_code/              # VGGish model code and checkpoints
│   ├── labels.npy                # Label mappings
│   ├── vggish_feat.npy           # Extracted VGGish features
│   └── vggish.ckpt               # Pretrained VGGish checkpoint
│
├── portable_deployment/          # Scripts for deployment
├── results/                      # Evaluation outputs (confusion matrices, ROC, etc.)
├── saved_models/                 # Trained model weights
│
├── main_notebook.ipynb           # Research and experimentation notebook
├── portable_gradio.py            # Gradio web app entry point
└── file.txt                      # Supporting metadata

```

## 🧠 Methodology

1. **Dataset:**  
   - Based on the **ASVspoof 2021 DF** subset.
   - Audio normalized to mono, 16 kHz, 16-bit WAV.

2. **Feature Extraction:**  
   - **Log-Mel spectrograms** for CNN/Transformer input.  
   - **VGGish embeddings (128-D)** for compact representation.

3. **Models Implemented:**  
   - Classical: XGBoost, Random Forest, SVM, Logistic Regression, Gradient Boosting  
   - Deep Learning: CNN, LSTM, Transformer  
   - Hybrid: LSTM + Transformer (Best performing)

4. **Training Strategy:**  
   - Unified evaluation protocol with stratified 70/30 train-test split.  
   - Metrics: Accuracy, Precision, Recall, F1-score, FAR, FRR, AUC.

5. **Deployment:**  
   - Interactive **Gradio interface** (`portable_gradio.py`) for local testing.  
   - Displays real-time probability and decision (`REAL` / `FAKE`) for uploaded audio files.

---

## 🧩 Key Features

- End-to-end **audio preprocessing, embedding, and classification**.
- **Hybrid architecture** combining temporal and contextual modeling.
- Comprehensive **evaluation metrics** and visualizations.
- Lightweight and **portable Gradio interface**.
- Supports WAV, MP3, FLAC, and AAC formats.

---

## ⚙️ How to Run

### 1. Install Dependencies

pip install -r requirements.txt

### 2. Run the Gradio App
python portable_gradio.py


Then open the displayed local URL in your browser to interact with the interface.

### 3. Using the Interface

1. Upload an audio file.

2. Click Analyze.

3. View classification (REAL or FAKE) and confidence score.
