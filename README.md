# Product Category Classification using Machine Learning

This project builds a multi-class text classification model to
categorize product descriptions into **Household, Books, Electronics,
and Clothing**.\
The workflow includes **data cleaning, preprocessing, TF-IDF
vectorization, and training a classification model**.

## 📌 Features

-   Text preprocessing (lowercasing, stopword removal, lemmatization)
-   Handling class imbalance
-   TF-IDF vectorization
-   Model training and evaluation
-   Classification report with 97% accuracy
-   Ready-to-run Jupyter Notebook

## 📂 Project Structure

    ├── data/                # Dataset
    ├── notebook.ipynb       # Full code (preprocessing + model)
    ├── README.md            # Project documentation

## 🚀 Model Performance

-   **Accuracy:** 97%
-   **Macro F1-score:** 0.97

The model performs exceptionally well across all four classes.

## 🛠 Tech Stack

-   Python\
-   Scikit-Learn\
-   SpaCy (Lemmatization)\
-   Pandas, NumPy\
-   TF-IDF Vectorizer

## 📦 Installation

``` bash
pip install -r requirements.txt
python -m spacy download en_core_web_sm
```

## ▶️ Running the Project

Open the notebook:

``` bash
jupyter notebook
```

Run all cells to preprocess data, train the model, and view results.

## 📜 License

This project is open-source and free to use.
