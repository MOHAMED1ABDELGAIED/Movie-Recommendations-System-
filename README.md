🎬 Movie Recommendation System (Content-Based)
Overview

This project implements a Content-Based Movie Recommender System using the MovieLens / TMDB Kaggle dataset
.
The system recommends movies similar to a given movie based on overview, genres, keywords, cast, and director.

Features

Load and merge movies_metadata, credits, and keywords datasets.

Clean and preprocess JSON-like columns (genres, keywords, cast, crew).

Build a combined feature column tags for each movie.

Convert text into vectors using CountVectorizer.

Compute cosine similarity between movies.

Recommend top 5 similar movies for any input title.

Fully reproducible pipeline with Python + Pandas + scikit-learn.

Dataset

The project uses the following CSV files from Kaggle:

movies_metadata.csv – main movie info

credits.csv – cast & crew info

keywords.csv – keywords for each movie

Note: ratings.csv and links.csv are not used in this content-based recommender.

Installation

Clone the repository:

git clone https://github.com/YOUR_USERNAME/movie-recommender.git

Install required Python packages:

pip install pandas scikit-learn

Download the dataset files from Kaggle
 and place them in the project folder.

Usage

Run the Python notebook or script:

# Example usage
recommend("Avatar")
recommend("The Dark Knight")
recommend("Titanic")

The system will return top 5 movies similar to the input title.

File Structure
movie-recommender/
│
├── movies_metadata.csv
├── credits.csv
├── keywords.csv
├── movie_recommender.ipynb
└── README.md
Example Output
Movies similar to 'Avatar':
['Aliens vs. Predator: Requiem', 'Titan A.E.', 'Star Trek: First Contact', 'Starship Troopers', 'The Abyss']

Movies similar to 'The Dark Knight':
['Batman Begins', 'The Dark Knight Rises', 'Batman', 'Batman Returns', 'Batman & Robin']
Notes

The recommender is content-based, not collaborative, so it does not use user ratings.

Text preprocessing includes tokenization and removing spaces in multi-word names.

System performance can be improved using TF-IDF, NLP embeddings, or full dataset for better recommendations.

License

This project is open source and free to use for educational purposes.
