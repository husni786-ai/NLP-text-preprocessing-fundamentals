**`nlp-text-preprocessing-fundamentals`**

---

# 📝 NLP Text Preprocessing Fundamentals

This repository contains a Jupyter Notebook that demonstrates essential text preprocessing steps critical for any Natural Language Processing (NLP) task. The notebook covers tokenization, stemming, and lemmatization using the popular **NLTK (Natural Language Toolkit)** library in Python.

## 🎯 Project Goal

The objective of this notebook is to provide a clear, step-by-step example of converting raw text into a standardized, machine-readable format for subsequent analysis or model training.

The core steps demonstrated are:
1.  **Tokenization:** Breaking down a sample sentence into individual words and punctuation.
2.  **Stemming (PorterStemmer):** Reducing words to their crude root or stem (e.g., "happily" to "happi").
3.  **Lemmatization (WordNetLemmatizer):** Reducing words to their meaningful base or dictionary form (lemma), often resulting in a correctly spelled word (e.g., "better" to "good").

## ⚙️ Technology Stack and Dependencies

The project is built entirely on Python and the NLTK library.

| Technology | Role |
| :--- | :--- |
| **Python** | Core language for the project. |
| **NLTK** | Provides the necessary tools for tokenization, stemming, and lemmatization. |

### Installation

To run this project, you will need the NLTK library and its required resources (WordNet and Punkt).

1.  **Install NLTK:**
    ```bash
    pip install nltk
    ```

2.  **Download NLTK Data:** The notebook automatically handles downloading the necessary components (`punkt`, `wordnet`, `omw-1.4`).

## 🚀 How to Run the Notebook

1.  Clone this repository or download the notebook file.
2.  Open the `Untitled14.ipynb` file in a Jupyter environment (Jupyter Lab, VS Code, or Google Colab).
3.  Execute all cells sequentially. The code will install required libraries (if missing), download necessary NLTK packages, and then process the sample text, displaying the results of each preprocessing step.

## 📚 Key Concepts Illustrated

### 1. Tokenization

The raw input sentence is split into tokens. This is the first critical step to structure the data for machine analysis.

### 2. Stemming vs. Lemmatization

| Feature | Stemming (PorterStemmer) | Lemmatization (WordNetLemmatizer) |
| :--- | :--- | :--- |
| **Result** | Crude, linguistic root (stem). | Dictionary form (lemma). |
| **Speed** | Generally faster. | Generally slower (requires checking word context/POS). |
| **Example** | `running` → `run` | `better` → `good` |

This notebook explicitly shows the differences in output between the two techniques, which is a key decision point in any NLP pipeline.

## ✨ Customization and Usage

To use this script for your own data:

1.  Change the input sentence variable in the notebook to your target text.# NLP-text-preprocessing-fundamentals
simple project of nlp-text-preprocessing-fundamentals
