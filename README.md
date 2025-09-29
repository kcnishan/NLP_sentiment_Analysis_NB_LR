# Sentiment Analysis using Naive Bayes and Logistic Regression

This repository contains a Jupyter Notebook (`Sentiment_Analysis.ipynb`). The objectives are: designing basic features to represent the tweets in the Sentiment140 dataset, building Naive Bayes and Logistic Regression classifier models on the training data using the engineered features and model evaluation and comparison.Visualized results are  saved to the `Results/` folder.

## Repository Structure

- `Sentiment_Analysis.ipynb`: Jupyter Notebook containing the main code.
- `datasets/training.1600000.processed.noemoticon.csv`: Dataset.Unzip before using it
- `Results/`: Folder where output are saved:
  - `Logistic_Regression_BoW_cm.png`: Confusion Matrix with Logistic Regression+BoW.
  - `Logistic_Regression_TF_IDF_cm.png`:  Confusion Matrix with Logistic Regression+TFIDF.
  - `Naive_Bayes_BoW_cm.png`:  Confusion Matrix with Naive Bayes+BoW.
  - `Naive_Bayes_TF_IDF_cm.png`:  Confusion Matrix with Naive bayes+TFIDF.
  - `model_comparison_results.csv`: Comparison results with various metrics.


## Dependencies

To run the Jupyter Notebook, you need at least the following Python packages:
- `python>=3.8`
- `jupyter`
- `pandas>=1.5.0`
- `numpy>=1.23.0`
- `matplotlib>=3.5.0`
- `seaborn>=0.12.0`
- `swifter=1.4.0`
- `nltk=3.9.1`


 ## Setup Instructions

 1. **Clone the Repository**:
   ```bash
   git clone https://github.com/kcnishan/NLP_sentiment_Analysis_NB_LR.git
   cd NLP_sentiment_Analysis_NB_LR
```


 2. Install Python Dependencies: Create a virtual environment or conda environment  and install the required packages.

   ```bash
   conda create --name myenv --file requirements.txt or
   pip install -r requirements.txt
  ```
    

 4. Prepare the Dataset: Ensure the dataset is located at dataset/training.1600000.processed.noemoticon.csv. 

 5. Running the Code

  - Launch Jupyter Notebook

  - Run the Notebook






