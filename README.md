# 🎬 RNN for Sentiment Analysis

<p align="center">
  An NLP-based Sentiment Analysis project using Recurrent Neural Networks (RNN) and PyTorch to classify IMDB movie reviews into positive and negative sentiments.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch"/>
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas"/>
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy"/>
  <img src="https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-learn"/>
  <img src="https://img.shields.io/badge/NLTK-154F3C?style=for-the-badge&logoColor=white" alt="NLTK"/>
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter"/>
</p>

---

## 📌 Overview

Sentiment Analysis is a Natural Language Processing (NLP) task that identifies the emotional polarity of textual data.

This project implements a **Recurrent Neural Network (RNN)** using PyTorch to analyze IMDB movie reviews and classify them into two categories:

- **Positive (1)**
- **Negative (0)**

The project covers the complete workflow, from text preprocessing and feature extraction to neural network training and evaluation.

## 📊 Dataset

**IMDB Movie Reviews Dataset**

The dataset contains movie reviews along with their corresponding sentiment labels.

- Input: Movie review text.
- Output: Positive or negative sentiment.
- Dataset format: CSV.

## 🛠️ Technologies & Libraries

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| PyTorch | RNN implementation and model training |
| Pandas | Data loading and manipulation |
| NumPy | Numerical operations |
| NLTK | Text preprocessing and stemming |
| Scikit-learn | Label encoding, TF-IDF and dataset splitting |
| Jupyter Notebook | Development and experimentation |

## ⚙️ Project Workflow

### 1. Data Loading
- Load the IMDB dataset using Pandas.
- Inspect dataset dimensions and records.
- Check for missing values.
- Remove duplicate records.

### 2. Text Preprocessing

The following NLP preprocessing techniques are applied:

- Lowercase Conversion
- URL Removal
- Punctuation Removal
- HTML Tag Removal
- Stopword Processing
- Porter Stemming

### 3. Label Encoding

Convert categorical sentiment labels into numerical representations using `LabelEncoder`.

- Positive → 1
- Negative → 0

### 4. Feature Extraction

Use `TfidfVectorizer` to transform textual reviews into numerical feature vectors.

Configuration:

- Maximum Features: 5000

### 5. Dataset Splitting

Split the dataset into training and testing sets using Scikit-learn.

- Training Data: 80%
- Testing Data: 20%
- Random State: 42

### 6. Tensor Conversion & DataLoaders

- Convert feature matrices into PyTorch tensors.
- Create `TensorDataset` objects.
- Use `DataLoader` for batch processing.

### 7. RNN Architecture

Implement a Recurrent Neural Network using PyTorch.

The architecture consists of:

- Input Layer
- RNN Layer
- Fully Connected Layer
- Sigmoid Activation Function

### 8. Model Training

Train the RNN model using:

- Optimizer: Adam
- Loss Function: Binary Cross Entropy (`BCELoss`)
- Epochs: 10
- Batch Size: 64
- Hidden Size: 128
- Number of RNN Layers: 1

### 9. Model Evaluation

Evaluate the trained model on the testing dataset.

- Generate predictions using sigmoid activation.
- Apply a classification threshold of 0.5.
- Calculate classification accuracy.

## 🧠 RNN Model Architecture

| Parameter | Configuration |
|---|---|
| Model | Recurrent Neural Network |
| Framework | PyTorch |
| Input Features | 5000 |
| Hidden Size | 128 |
| Number of Layers | 1 |
| Output Size | 1 |
| Activation | Sigmoid |
| Optimizer | Adam |
| Loss Function | BCELoss |
| Epochs | 10 |
| Batch Size | 64 |

## 📂 Project Structure

```text
RNN-Sentiment-Analysis/
│
├── IMDB Dataset.csv
│
├── RNN_for_sentimentanalysis.ipynb
│
└── README.md
```

## 📦 Installation

Clone the repository:

```bash
git clone https://github.com/your-username/RNN-Sentiment-Analysis.git

cd RNN-Sentiment-Analysis
```

Install the required dependencies:

```bash
pip install pandas numpy torch scikit-learn nltk jupyter
```

## 🚀 Run the Project

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open the notebook:

`RNN_for_sentimentanalysis.ipynb`

Execute the cells sequentially.

Make sure the `IMDB Dataset.csv` file is present in the project directory.

## 📈 Results

The model evaluates sentiment classification performance on the test dataset and reports the final classification accuracy.

The prediction process uses a sigmoid activation function and a threshold of 0.5 to determine the sentiment class.

## 🎯 Learning Objectives

- Understand Natural Language Processing fundamentals.
- Learn text cleaning and preprocessing techniques.
- Understand TF-IDF vectorization.
- Explore Recurrent Neural Networks.
- Implement deep learning models using PyTorch.
- Understand forward propagation and backpropagation.
- Learn model training and evaluation.

---

<p align="center">
  ⭐ If you find this project interesting, consider giving the repository a star!
</p>
