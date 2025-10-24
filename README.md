# Fake News Classification with BERT

## Project Overview

In the modern digital age, the spread of misinformation and "fake news" poses a significant challenge. This project aims to address this problem by building a deep learning model that can automatically classify news articles as either real or fake. The model leverages BERT (Bidirectional Encoder Representations from Transformers), a state-of-the-art language representation model, to understand the context and nuances of the text for accurate classification.

## Dataset

The model is trained on a labeled dataset of news articles. An additional **unlabelled dataset** is also used to test the model's performance on new, unseen data, simulating a real-world application.

## Project Workflow

1.  **Data Preprocessing:**
    * The news article text from the labeled dataset is cleaned to remove any noise or irrelevant characters.

2.  **Tokenization:**
    * A pre-trained BERT tokenizer is used to convert the text into tokens that the model can understand, including special tokens like `[CLS]` and `[SEP]`.

3.  **Model Fine-Tuning:**
    * A pre-trained BERT model (e.g., `bert-base-uncased`) is loaded from the Hugging Face Transformers library.
    * A classification layer is added on top of the BERT model.
    * The entire model is then fine-tuned on the fake news dataset to learn the specific task of distinguishing between real and fake news.

4.  **Evaluation on Labeled Data:**
    * The model's performance is evaluated on a separate test set from the labeled data using metrics like **Accuracy**, **Precision**, **Recall**, and **F1-score**.

5.  **Prediction on Unlabelled Data:**
    * The fine-tuned model is then used to predict the class (real or fake) for articles in the separate, **unlabelled dataset**. This demonstrates the model's ability to generalize and perform in a practical scenario. The implementation for this step is in the `News_Classfication_unlabelled.ipynb` notebook.

## Tools and Libraries

* **Python**
* **Hugging Face Transformers:** For the pre-trained BERT model and tokenizer.
* **TensorFlow / PyTorch:** The deep learning framework used to fine-tune the model.
* **Pandas & NumPy:** For data handling and manipulation.
* **Scikit-learn:** For evaluation metrics.
* **Jupyter Notebook:** For interactive development.