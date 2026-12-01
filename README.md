# 🧠 NeuroVoice AI
### AI-Based Real-Time Voice Analysis System for Early Detection of Parkinson's Disease

NeuroVoice AI is an AI-powered voice analysis system designed to support the preliminary screening of Parkinson's disease using speech signal processing, Machine Learning, and Deep Learning techniques.

The system analyzes voice recordings and extracts important acoustic features to identify voice patterns associated with Parkinson's disease. It provides prediction results to support early awareness and further clinical evaluation.

---

## 🚀 Project Overview

Parkinson's disease is a progressive neurological disorder that can affect speech and voice characteristics. Changes in pitch, voice stability, and vocal quality may occur even during the early stages.

NeuroVoice AI uses artificial intelligence to analyze voice recordings and identify potential patterns associated with Parkinson's disease.

**Key objectives:**
- Analyze voice recordings in real time.
- Extract acoustic and speech-related features.
- Apply Machine Learning and Deep Learning algorithms.
- Predict potential Parkinson's-related voice patterns.
- Provide an easy-to-use interface for voice analysis.

---

## ✨ Key Features

- 🎤 Real-time voice recording and analysis.
- 🔊 Speech signal processing and feature extraction.
- 📊 Acoustic feature analysis.
- 🤖 Traditional Machine Learning models.
- 🧠 Deep Learning-based voice classification.
- 📈 Prediction results and model evaluation.
- 🌐 Web-based application using Flask.

---

## 🛠️ Technologies Used

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Backend | Flask |
| Frontend | HTML, CSS, JavaScript |
| Machine Learning | Scikit-learn, XGBoost |
| Deep Learning | PyTorch |
| Audio Processing | Librosa, NumPy |
| Data Processing | Pandas, NumPy |
| Model Storage | Joblib, PyTorch |

---

## 🧪 Machine Learning Algorithms

The system implements the following traditional Machine Learning algorithms:

1. Support Vector Machine (SVM)
2. Random Forest
3. XGBoost
4. Linear Discriminant Analysis (LDA)
5. K-Nearest Neighbors (KNN)

## 🧠 Deep Learning Algorithms

The Deep Learning module includes:

1. Convolutional Neural Network (CNN)
2. Long Short-Term Memory (LSTM)

These models are used to learn patterns from extracted voice features and audio representations.

---

## 🎵 Voice Feature Extraction

The system analyzes different acoustic characteristics of voice recordings.

| Feature | Description |
|---|---|
| Pitch | Measures the fundamental frequency of voice |
| Jitter | Measures variations in pitch frequency |
| Shimmer | Measures variations in voice amplitude |
| MFCC | Represents important spectral characteristics of speech |
| Mel Spectrogram | Represents audio frequency information over time |

---

## 📂 Project Structure

```text
NeuroVoice-AI/
│
├── app/
│   ├── server.py
│   └── static/
│       └── index.html
│
├── data_processed/
│   ├── feature_names.csv
│   ├── libri_spk.csv
│   └── windows_meta.csv
│
├── models/
│   ├── KNN.joblib
│   ├── LDA.joblib
│   ├── RandomForest.joblib
│   ├── SVM.joblib
│   ├── XGBoost.joblib
│   ├── cnn.pt
│   ├── lstm.pt
│   ├── config.json
│   ├── features.json
│   └── lstm_norm.npz
│
├── results/
│   ├── cnn_results.csv
│   ├── lstm_results.csv
│   ├── ml_results.csv
│   └── other evaluation results
│
├── src/
│   ├── extract.py
│   ├── features.py
│   ├── train_dl.py
│   ├── train_ml.py
│   ├── train_uci.py
│   ├── eval_external.py
│   ├── experiment_robust.py
│   └── manifest.py
│
├── run_training.sh
├── .gitignore
└── README.md
```

---

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/vijayalaxmimarennavar3-hub/NeuroVoice-AI.git
```

### 2. Navigate to the Project Directory

```bash
cd NeuroVoice-AI
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

### 4. Activate the Virtual Environment

**Windows:**

```bash
.venv\Scripts\activate
```

### 5. Install Dependencies

Install the required Python packages:

```bash
pip install flask numpy pandas scikit-learn joblib torch librosa xgboost
```

### 6. Run the Application

```bash
python app/server.py
```

Open your browser and navigate to the local address displayed in the Flask terminal.

---

## 📊 Model Evaluation

The project includes evaluation outputs for Machine Learning and Deep Learning experiments.

Evaluation results are stored in the `results/` directory.

The experiments include:
- Model performance comparison.
- Cross-validation results.
- External dataset evaluation.
- Robustness experiments.
- CNN and LSTM evaluation.

---

## 🎯 Applications

- Preliminary voice-based Parkinson's screening research.
- AI-assisted healthcare research.
- Speech signal analysis.
- Neurological disorder research.
- Academic and educational purposes.

---

## 🔮 Future Enhancements

- Improve prediction accuracy using larger and diverse datasets.
- Enhance real-time voice analysis.
- Add explainable AI techniques.
- Develop a patient monitoring dashboard.
- Integrate additional speech biomarkers.
- Conduct further clinical validation.

---

## ⚠️ Disclaimer

NeuroVoice AI is an academic and research project. It is intended for preliminary research and screening support only. It is not a medical diagnostic tool and must not replace professional medical advice, diagnosis, or treatment.

---

## 👩‍💻 Developed By

**Vijayalaxmi Marennavar**

Final-Year Computer Science and Engineering Student

Jain Institute of Technology, Davangere

**GitHub:** [vijayalaxmimarennavar3-hub](https://github.com/vijayalaxmimarennavar3-hub)

**Project Repository:** [NeuroVoice AI](https://github.com/vijayalaxmimarennavar3-hub/NeuroVoice-AI)

---

⭐ If you find this project interesting, consider giving the repository a star!
