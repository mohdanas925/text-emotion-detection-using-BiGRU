# 😊 Text Emotion Detection Using BiGRU

A Deep Learning-based NLP application that detects human emotions from text using a **Bidirectional Gated Recurrent Unit (BiGRU)** model. The application provides real-time emotion classification through a FastAPI backend and an interactive web interface.


## 🌐 Live Demo

**[🚀 Try Text Emotion Detection – Live Application](https://text-emotion-detection-apg3.onrender.com)**

Enter any sentence and get its predicted emotion along with confidence scores and emotion probability distribution.

## 📌 Overview

Understanding emotions in textual communication is an important application of Natural Language Processing (NLP).

This project uses a trained BiGRU neural network to analyze input text and classify it into one of six emotion categories. It combines deep learning, text preprocessing, and REST API integration to provide an interactive emotion detection experience.

## 🎯 Supported Emotion Categories

The model identifies six different emotions:

| Emotion | Description |
|---|---|
| 😢 Sadness | Expressions of sadness or disappointment |
| 😄 Joy | Happiness, excitement, and positivity |
| ❤️ Love | Affection and emotional attachment |
| 😠 Anger | Frustration, irritation, or anger |
| 😨 Fear | Expressions of worry or anxiety |
| 😲 Surprise | Unexpected events or reactions |

## 🧠 Model Architecture – BiGRU

The project uses a **Bidirectional GRU (BiGRU)** architecture for text classification.

Unlike a traditional GRU, which processes sequences in one direction, BiGRU processes text in both forward and backward directions.

This helps the model capture contextual information from both preceding and succeeding words.

### Text Processing Workflow

1. **Text Cleaning:** Converts text to lowercase and removes punctuation, special characters, and unnecessary whitespace.
2. **Tokenization:** Converts words into numerical sequences using a fitted tokenizer.
3. **Padding:** Applies padding and truncation to maintain a fixed sequence length.
4. **BiGRU Prediction:** Processes the numerical sequence to learn contextual relationships.
5. **Emotion Classification:** Predicts the emotion with the highest probability.
6. **Confidence Score:** Returns the prediction confidence and probability distribution.

### Model Configuration

| Parameter | Value |
|---|---|
| Architecture | Bidirectional GRU |
| Framework | TensorFlow / Keras |
| Input Sequence Length | 50 |
| Padding | Post |
| Truncating | Post |
| Output Classes | 6 |
| Prediction Method | Argmax |
| Model Format | Keras |
| Tokenizer | Pickle |

## 🏗️ System Architecture

```text
          User Input Text
                 |
                 v
          Web Interface
                 |
                 v
             FastAPI
                 |
                 v
         Text Preprocessing
                 |
                 v
             Tokenizer
                 |
                 v
          Sequence Padding
                 |
                 v
           BiGRU Model
                 |
                 v
       Emotion Probability
                 |
                 v
       Predicted Emotion
                 |
                 v
       Display Results
```

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Deep Learning | TensorFlow, Keras |
| Neural Network | BiGRU |
| NLP | Text Preprocessing, Tokenization |
| Backend | FastAPI |
| API Server | Uvicorn |
| Data Processing | NumPy |
| Frontend | HTML, CSS, JavaScript |
| Deployment | Render |
| Version Control | Git, GitHub |

## 📂 Project Structure

```text
text-emotion-detection-using-BiGRU/
│
├── Artifacts/
│   ├── BiGRU_Model.keras
│   └── tokenizer.pkl
│
├── static/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── Emotion-Classification.ipynb
├── main.py
├── requirements.txt
├── runtime.txt
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/mohdanas925/text-emotion-detection-using-BiGRU.git
```

### 2. Navigate to the Project

```bash
cd text-emotion-detection-using-BiGRU
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Start the Application

```bash
uvicorn main:app --reload
```

The application will be available at:

```text
http://127.0.0.1:8000
```

## 📈 Model Evaluation

The model can be evaluated using the following classification metrics:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

Actual evaluation results can be added here after testing the trained model on a held-out test dataset.

## ☁️ Deployment

The application is deployed using Render.

**Runtime:** Python 3.12.11

**Build Command:**
```bash
pip install -r requirements.txt
```

**Start Command:**
```bash
uvicorn main:app --host 0.0.0.0 --port $PORT
```

## 🔮 Future Enhancements

- Improve classification performance through hyperparameter tuning.
- Experiment with LSTM and Transformer-based architectures.
- Add graphical visualization of emotion probabilities.
- Support multilingual emotion detection.
- Expand the emotion classification categories.
- Implement automated model evaluation and testing.

## 👨‍💻 Author

**Mohd Anas**

- GitHub: [mohdanas925](https://github.com/mohdanas925)
- Project Repository: [Text Emotion Detection Using BiGRU](https://github.com/mohdanas925/text-emotion-detection-using-BiGRU)
- Live Application: [Try Here](https://text-emotion-detection-apg3.onrender.com)

---

⭐ If you find this project useful, consider giving the repository a star!
