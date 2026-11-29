# AG News Topic Classification: Performance vs. Computational Efficiency

**Course:** ARTI 404: Natural Language Processing

## Research Question
> *"How do TF-IDF with Logistic Regression and fine-tuned DistilBERT compare in classification performance (Accuracy, Macro F1) versus computational resource efficiency (training duration and inference latency per 1,000 samples) on the AG News dataset?"*

## Notebook Structure
- **Setup**
- **Data**
- **Method 1: Fine-Tuning TF-IDF + Logistic Regression** 
- **Method 2: Fine-Tuning DistilBERT** 
- **Results** 
- **Try it** 
- **Sources**

## Quick Inference (Without Training)

You can run news topic predictions directly using the pre-trained without retraining the models:

1. **Get the saved model files:**
   - **TF-IDF + Logistic Regression:** Download `tfidf_logistic_regression_model.joblib`.
   - **DistilBERT:** Download the `distilbert_agnews_model` folder (and place it where your script expects it, such as `~/Desktop/distilbert_agnews_model` or update `MODEL_DIR` to match your local path).

2. **Run the "Try it" blocks:**
   - Open `News topic classification.ipynb` and jump to the **Try it** section.
   - Run **Try method 1** (`predict_news_category`) to test the `.joblib` baseline model with text input or your own text.
   - Run **Try method 2** (`predict_news_topic`) to test the saved DistilBERT folder on text input or your own text.
