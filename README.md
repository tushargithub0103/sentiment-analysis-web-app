<div align="center">

# 🧠 Sentiment Analysis Web App
### Understand the Emotion Behind Every Word — Instantly.

An intelligent NLP-powered web application that classifies text as **Positive 😊**, **Neutral 😐**, or **Negative 😞** in real time — from raw text, uploaded documents, or entire web pages.

![Python](https://img.shields.io/badge/Python-3.9+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Scikit--learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![NLTK](https://img.shields.io/badge/NLTK-3776AB?style=for-the-badge&logo=python&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

![Stars](https://img.shields.io/github/stars/tushargithub0103/sentiment-analysis-web-app?style=social)
![Forks](https://img.shields.io/github/forks/tushargithub0103/sentiment-analysis-web-app?style=social)
![Last Commit](https://img.shields.io/github/last-commit/tushargithub0103/sentiment-analysis-web-app?color=blue)

[🚀 Live Demo](#) · [📖 Documentation](#-usage) · [🐛 Report Bug](https://github.com/tushargithub0103/sentiment-analysis-web-app/issues) · [✨ Request Feature](https://github.com/tushargithub0103/sentiment-analysis-web-app/issues)

</div>

---

## 📌 Project Overview

**Sentiment Analysis Web App** is an end-to-end NLP application that turns raw, unstructured text into actionable emotional insight. Instead of manually reading through hundreds of customer reviews, support tickets, or articles, this app classifies sentiment automatically and visualizes the results through an interactive dashboard.

It was built on top of a machine learning model trained on **5,000+ real customer reviews**, achieving **82% classification accuracy** using a classic, interpretable NLP pipeline — no black-box models, no unnecessary complexity, just a clean, production-style ML workflow wrapped in a genuinely usable interface.

Whether you're a product manager trying to gauge customer satisfaction, a data analyst exploring churn signals, or a recruiter evaluating this as a portfolio project — this app demonstrates the full lifecycle of an applied ML product: data preprocessing, model training, evaluation, and deployment behind a real UI.

---

## ✨ Features

| | Feature | Description |
|---|---|---|
| 📝 | **Text Sentiment Analysis** | Paste any text and get an instant sentiment prediction |
| 📄 | **Upload Documents** | Supports `.txt`, `.pdf`, and `.docx` files for bulk analysis |
| 🌐 | **URL Sentiment Analysis** | Paste a website URL and analyze the sentiment of its content |
| 🤖 | **Machine Learning Prediction** | Powered by a trained Scikit-learn classifier |
| 📊 | **Confidence Score** | See how confident the model is in each prediction |
| 📈 | **Interactive Dashboard** | Visualize sentiment distribution with dynamic charts |
| 🎨 | **Beautiful Responsive UI** | Clean, modern interface that works on any screen size |
| ⚡ | **Real-Time Prediction** | Get results instantly — no page reloads, no waiting |

---

## 🖼️ Screenshots

<div align="center">

### 📊 Application Overview
![Sentiment Analysis Web App](./Project3.png)

</div>

> 📌 *Add more screenshots as you capture them — e.g. `assets/home.png`, `assets/results.png`, `assets/dashboard.png` — and reference them the same way.*

---

## 🛠️ Tech Stack

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![NLTK](https://img.shields.io/badge/NLTK-306998?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?style=for-the-badge&logo=plotly&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)
![Joblib](https://img.shields.io/badge/Joblib-4B8BBE?style=for-the-badge&logo=python&logoColor=white)

</div>

| Category | Tools |
|---|---|
| **Language** | Python |
| **Web Framework** | Streamlit |
| **Machine Learning** | Scikit-learn |
| **NLP** | NLTK |
| **Data Handling** | Pandas, NumPy |
| **Visualization** | Matplotlib, Plotly |
| **Model Persistence** | Joblib |

---

## 🧬 Machine Learning Pipeline

<details>
<summary><b>Click to expand the full NLP → ML workflow</b></summary>

```
1️⃣ Data Collection
      ↓
2️⃣ Text Cleaning (lowercasing, punctuation & noise removal)
      ↓
3️⃣ Tokenization (splitting text into words using NLTK)
      ↓
4️⃣ Stopword Removal (filtering out non-informative words)
      ↓
5️⃣ Lemmatization (reducing words to their base/dictionary form)
      ↓
6️⃣ Vectorization (TF-IDF — converting text into numerical features)
      ↓
7️⃣ Model Training (Scikit-learn classifier)
      ↓
8️⃣ Prediction (Positive / Neutral / Negative + Confidence Score)
```

**1. Data Collection** — Sourced a dataset of 5,000+ real customer reviews and feedback entries.

**2. Text Cleaning** — Removed HTML tags, special characters, numbers, and extra whitespace; converted all text to lowercase for consistency.

**3. Tokenization** — Split cleaned text into individual tokens (words) using NLTK's tokenizer.

**4. Stopword Removal** — Filtered out common but low-signal words (e.g. "the", "is", "and") to reduce noise.

**5. Lemmatization** — Reduced words to their root form (e.g. "running" → "run") so the model treats variants of a word consistently.

**6. Vectorization (TF-IDF)** — Converted the cleaned, tokenized text into numerical feature vectors using Term Frequency–Inverse Document Frequency, weighting words by how distinctive they are.

**7. Model Training** — Trained and evaluated multiple Scikit-learn classifiers on the vectorized dataset, selecting the best-performing model.

**8. Prediction** — The final model achieved **82% accuracy** on held-out test data, and now powers real-time predictions in the app, complete with a confidence score for each classification.

</details>

---

## 📂 Project Structure

```
sentiment-analysis-web-app/
│
├── assets/
│   ├── home.png
│   ├── results.png
│   └── dashboard.png
│
├── data/
│   └── customer_reviews.csv
│
├── models/
│   ├── sentiment_model.pkl
│   └── tfidf_vectorizer.pkl
│
├── notebooks/
│   └── model_training.ipynb
│
├── src/
│   ├── preprocessing.py
│   ├── train_model.py
│   └── predict.py
│
├── app.py
├── requirements.txt
├── Project3.png
├── LICENSE
└── README.md
```

---

## ⚙️ Installation

<details>
<summary><b>Click to expand step-by-step setup instructions</b></summary>

**1. Clone the repository**
```bash
git clone https://github.com/tushargithub0103/sentiment-analysis-web-app.git
cd sentiment-analysis-web-app
```

**2. Create a virtual environment**
```bash
python -m venv venv
source venv/bin/activate      # On Windows: venv\Scripts\activate
```

**3. Install dependencies**
```bash
pip install -r requirements.txt
```

**4. Download NLTK data**
```bash
python -m nltk.downloader punkt stopwords wordnet
```

**5. Run the app**
```bash
streamlit run app.py
```

The app will open automatically in your browser at `http://localhost:8501`.

</details>

---

## 🚀 Usage

| Action | How To |
|---|---|
| **Analyze typed text** | Paste text into the input box → click **Analyze Sentiment** |
| **Analyze a document** | Upload a `.txt`, `.pdf`, or `.docx` file → view predictions per section |
| **Analyze a website** | Paste a URL → the app scrapes and analyzes the page content |
| **View dashboard** | Navigate to the **Dashboard** tab for sentiment distribution charts |
| **Check confidence** | Every prediction includes a confidence percentage alongside the label |

```bash
# Quick start
streamlit run app.py
```

---

## 🔮 Future Improvements

- [ ] 🎭 **Emotion Detection** — go beyond polarity to detect joy, anger, sadness, etc.
- [ ] 🎯 **Aspect-Based Sentiment Analysis** — identify sentiment toward specific features/topics within text
- [ ] 🤖 **BERT-Based Model** — upgrade from TF-IDF + classical ML to transformer-based embeddings for higher accuracy
- [ ] 🌍 **Multilingual Support** — extend analysis beyond English text
- [ ] 🌙 **Dark Mode** — theme toggle for the UI
- [ ] ☁️ **API Deployment** — expose the model via a REST API (FastAPI/Flask)
- [ ] 🐳 **Docker Support** — containerize the app for consistent, portable deployment

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](./LICENSE) file for details.

---

## 🤝 Connect With Me

<div align="center">

**Tushar More**
Data Analyst | SQL · Python · Power BI · Machine Learning

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/tushargithub0103)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/tushar-more)
[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://tushargithub0103.github.io/MyDataAnalystPortfolio/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:tusharmore1302@gmail.com)

</div>

---

<div align="center">

⭐ **If this project helped you, consider giving it a star — it really helps!** ⭐

</div>
