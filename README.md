# Sentiment Analysis using RNN and NLP

## Project Overview

This project focuses on performing sentiment analysis on IMDB movie reviews using Natural Language Processing (NLP) and Deep Learning.

The model analyzes movie reviews and classifies them into two categories:
- Positive Sentiment
- Negative Sentiment

The main objective is to understand how text data can be processed and used to train a deep learning model for sentiment classification.

## Dataset

- **Dataset:** IMDB Movie Reviews Dataset
- **Total Reviews:** 50,000
- **Features:** Review and Sentiment
- **Target Classes:** Positive and Negative

## Technologies & Libraries Used

- Python
- Google Colab
- Pandas
- NumPy
- NLTK
- Scikit-learn
- PyTorch
- Matplotlib

## Project Workflow

1. **Data Loading:** Loaded the IMDB movie reviews dataset using Pandas.
2. **Data Exploration:** Examined the dataset structure, columns and missing values.
3. **Data Cleaning:** Removed duplicate reviews and cleaned the text data.
4. **Text Preprocessing:** Converted text to lowercase and removed URLs, punctuation and unnecessary text.
5. **Label Encoding:** Converted sentiment labels into numerical values.
6. **Text Vectorization:** Used TF-IDF Vectorizer to convert text into numerical features.
7. **Data Splitting:** Divided the dataset into training and testing sets.
8. **Model Building:** Created a Recurrent Neural Network (RNN) using PyTorch.
9. **Model Training:** Trained the model using the Adam optimizer and Binary Cross Entropy Loss.
10. **Model Evaluation:** Evaluated the trained model on test data.

## Model Details

- **Algorithm:** Recurrent Neural Network (RNN)
- **Framework:** PyTorch
- **Hidden Size:** 128
- **Optimizer:** Adam
- **Loss Function:** Binary Cross Entropy Loss
- **Epochs:** 10
- **Vectorization:** TF-IDF (Maximum Features: 5000)

## Project Structure

```text
Sentiment-Analysis/
│
├── Sentiment_Analysis.ipynb
├── README.md
└── IMDB Dataset.csv
```

## How to Run the Project

1. Clone or download this repository.
2. Open the notebook in Google Colab.
3. Upload the IMDB Dataset.csv file.
4. Install the required libraries.
5. Run all notebook cells in sequence.
6. Train and evaluate the sentiment analysis model.

## Learning Outcomes

- Understood the basics of NLP.
- Learned text cleaning and preprocessing techniques.
- Worked with TF-IDF Vectorization.
- Implemented an RNN model using PyTorch.
- Understood model training and evaluation.

## Author

**Saloni Jenekar**

GitHub: https://github.com/Saloni-Jenekar
