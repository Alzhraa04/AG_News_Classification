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

You can run news topic predictions directly using the pre-trained models without:

1. **Download and prepare the saved model files:**
   * **TF-IDF + Logistic Regression:** Download `tfidf_logistic_regression_model.joblib` into the same directory as the notebook.
   * **DistilBERT:** Download `distilbert_agnews_model.zip` (from the repository or Releases) and extract it so the `distilbert_agnews_model/` folder is in the same directory as the notebook (or update `MODEL_DIR` in the notebook to match your local path).

2. **Run the "Try it" blocks:**
   * Open `News topic classification.ipynb` and run the **Setup** cells first (to load required libraries and set `device`).
   * Jump to the **Try it** section at the bottom of the notebook:
     * Run **Try method 1** (`predict_news_category`) to test the `.joblib` baseline model on sample text or your own headline.
     * Run **Try method 2** (`predict_news_topic`) to test the fine-tuned DistilBERT model on sample text or your own headline.
