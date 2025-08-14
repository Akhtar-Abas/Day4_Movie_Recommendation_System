# 🎬 Day 4 - Movie Recommendation System (Content-Based Filtering)

This project is a **Content-Based Movie Recommendation System** built using **Python**, **Pandas**, **scikit-learn**, and **WordCloud**.  
It suggests similar movies based on **genres, keywords, cast, and director information** using **Count Vectorization** and **Cosine Similarity**.

---

## 📌 Features
- Recommends top 5 similar movies based on a given movie title
- Uses **Natural Language Processing (NLP)** to process movie descriptions & metadata
- Generates a **WordCloud** of popular tags
- Shows **Top 10 most frequent words** in movie tags
- Saves all generated plots in the `images/` folder

---

## 📂 Project Structure
Day4_movie_recommendation/
│
├── data/
│   └── tmdb_movies.csv
├── notebooks/
│   └── movie_recommendation.ipynb       
    images/
│   ├── wordcloud_genres.png
│   ├── wordcloud_keywords.png
│   ├── recommendations_example.png
├── README.md
└── requirements.txt


## 🛠️ Installation
1. Clone this repository:
   ```bash
   git clone https://github.com/Akhtar-Abas/Day4_movie_recommender.git
   cd Day4_movie_recommender
Install dependencies:

pip install pandas numpy matplotlib scikit-learn wordcloud


Download dataset:
TMDB 5000 Dataset on Kaggle
Place both CSV files (tmdb_5000_movies.csv & tmdb_5000_credits.csv) in the project folder.
▶️ Usage

Run the notebook or Python file:

recommend("Avatar")