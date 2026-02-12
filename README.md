# Premier League Match Outcome Prediction using Machine Learning

## Project Overview

This project explores how accurately Premier League football match outcomes (Home Win / Draw / Away Win) can be predicted using machine learning techniques and bookmaker betting odds.

The objective was to evaluate whether engineered team performance features improve predictive performance compared to bookmaker odds alone, and to compare different classification models in a real-world setting.

---

## Dataset

- Source: Football-data.co.uk  
- Seasons: 2022–2025 Premier League
- Features include:
  - Bookmaker odds (home/draw/away)
  - Match statistics
  - Engineered team form features
  - Historical performance indicators

A chronological split was used to prevent data leakage and simulate real-world prediction.

---

## Machine Learning Methods

### Models Implemented
- Logistic Regression (baseline model)
- Random Forest Classifier

### Techniques Used
- Feature engineering (rolling averages, lagged form indicators)
- Chronological train/test split
- Class balancing strategies
- Confusion matrix analysis
- Feature importance analysis
- Model comparison and evaluation

---

## Results

- Best performing model: **Random Forest**
- Test Accuracy: ~52%
- Bookmaker odds were the strongest predictive features
- Draws were the most difficult outcome to predict
- Engineered team form features provided modest additional value

The results demonstrate both the predictive strength of betting markets and the limitations of structured historical data in highly stochastic systems like sports.

---

## Technology Stack

- Python
- pandas
- NumPy
- scikit-learn
- matplotlib / seaborn
- Jupyter Notebook

---

## Full Technical Report

A detailed methodology, experimental setup, evaluation results, and discussion can be found in:

`/_Premier_league_match_result_prediction.pdf`
