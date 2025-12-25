# IMDB-Movie-Review-Sentiment-Classification
IMDB Movie Review Sentiment Classification using SimpleRNN and Embedding Techniques

# 🎥 IMDB Movie Review Sentiment Analysis using RNN

A **Deep Learning NLP project** that performs **binary sentiment classification** (Positive / Negative) on movie reviews using a **Simple Recurrent Neural Network (RNN)** with an **Embedding layer**, trained on the **IMDB dataset** from TensorFlow.

---

## 📘 Overview

This project demonstrates how **Sequential Neural Networks** can understand sentiment from raw text data.

It involves:

* Loading the IMDB dataset using TensorFlow Datasets
* Padding and preprocessing text sequences
* Learning word representations using an Embedding layer
* Training a Simple RNN for sentiment classification
* Evaluating model performance on unseen data

The model learns contextual patterns in movie reviews to predict whether a review expresses a **positive** or **negative** sentiment.

---

## 📂 Dataset Description

* **Dataset**: IMDB Movie Reviews (TensorFlow built-in)
* **Total Samples**: 50,000 reviews
  * 25,000 training
  * 25,000 testing
* **Classes**:
  * 0 → Negative Review
  * 1 → Positive Review
* **Input**: Movie review text (already tokenized)

The dataset is preprocessed using sequence padding to ensure equal input lengths.

---

## ⚙️ Tech Stack

* **Language**: Python  
* **Framework**: TensorFlow / Keras  
* **Libraries**: NumPy, TensorFlow Datasets  

---

## 🧩 Project Workflow

### 1. Importing Libraries
TensorFlow, Keras layers, and utilities for deep learning and data handling.

### 2. Loading Dataset
* IMDB dataset loaded using `tf.keras.datasets.imdb`
* Vocabulary size limited for efficient training

### 3. Data Preprocessing
* Reviews converted to integer sequences
* Padding applied using `pad_sequences`
* TensorFlow `tf.data.Dataset` used for optimized data pipeline

### 4. Model Architecture
The neural network consists of:

* **Embedding Layer** – Learns word embeddings
* **Simple RNN Layer** – Captures sequential context
* **Dense Output Layer** – Binary classification with sigmoid activation

### 5. Evaluation
Model performance evaluated on the test dataset.

---

## 📊 Results

**Accuracy : ~74%**

The model achieved high accuracy, showing that even a simple RNN can effectively capture sentiment patterns in text data.
