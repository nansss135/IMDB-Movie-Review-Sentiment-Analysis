# 🎬 IMDB Movie Review Sentiment Analysis Using Deep Learning

## 📌 Project Overview

This project focuses on analyzing movie reviews and classifying them into two sentiment categories:

- **Positive**
- **Negative**

Different Deep Learning models are implemented and compared to understand their performance in sentiment classification.

## 🎯 Objectives

- Perform text preprocessing and cleaning.
- Convert text reviews into numerical sequences.
- Apply tokenization and padding.
- Build and train different Deep Learning models.
- Evaluate and compare model performance.

## 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow / Keras
- Jupyter Notebook

## 🧠 Models Implemented

The following models are implemented:

1. Artificial Neural Network (ANN)
2. Simple Recurrent Neural Network (SimpleRNN)
3. Long Short-Term Memory (LSTM)
4. Stacked LSTM
5. Gated Recurrent Unit (GRU)

## 📂 Project Structure

```text
IMDB-Movie-Review-Sentiment-Analysis/
│
├── deeplearningp5.ipynb
├── IMDB Dataset.csv
├── requirements.txt
├── Documentation.pdf
└── README.md
```

## ⚙️ Installation

**1. Clone the repository**

```bash
git clone https://github.com/your-username/IMDB-Movie-Review-Sentiment-Analysis.git
```

**2. Navigate to the project folder**

```bash
cd IMDB-Movie-Review-Sentiment-Analysis
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Run the Jupyter Notebook**

```bash
jupyter notebook
```

Open `deeplearningp5.ipynb` to explore the implementation.

## 📊 Model Evaluation

Models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC Score
- Training Time

The notebook also includes ROC curve analysis, hidden-unit sensitivity experiments, review-length analysis, and false-positive/false-negative inspection.

## 🔍 Prediction

A custom prediction function is implemented to classify new movie reviews as positive or negative.

## 📌 Results

The recorded notebook results show **53.70% test accuracy** for the evaluated models.

The project includes performance comparisons to understand the behavior of different neural network architectures.

## 🚀 Future Improvements

- Use a larger and more balanced dataset.
- Improve text preprocessing.
- Experiment with hyperparameter tuning.
- Improve model accuracy.
- Explore advanced NLP architectures.

## 👩‍💻 Author

**Nandani Rajput**

Deep Learning Project
