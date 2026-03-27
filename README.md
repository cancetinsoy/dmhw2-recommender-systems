# Data Mining Assignment 2 — Recommender Systems

Built and evaluated two recommender systems on the MovieLens dataset: user-based collaborative filtering (KNN) and matrix factorisation (SVD). SVD was selected as the final model based on better RMSE, Precision@10, and Recall@10. Top-10 personalised movie recommendations were generated for 100 test users; users with no rating history received popularity-based fallback recommendations.

## Contents

- `main.ipynb` — EDA, model training, evaluation, and recommendation generation
- `report.pdf` — written report
- `data/ratings_test.csv` — generated top-10 recommendations for all 100 test users
