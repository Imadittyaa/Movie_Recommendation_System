# Movie_Recommendation_System
A Machine Learning project implementing multiple recommendation techniques using the **MovieLens Latest Dataset**. The project explores how movies can be recommended based on genre similarity, overall popularity, and user rating patterns.

## Project Overview

This project implements three recommendation approaches:

### 1. Content-Based Filtering (TF-IDF)

- Preprocessed movie genres by cleaning pipe-delimited genre strings.
- Applied `TfidfVectorizer` to convert genres into numerical feature vectors.
- Calculated item-item similarity using Cosine Similarity.
- Built a recommendation function to suggest movies with similar genres.
- Tested recommendations using movies such as *The Shawshank Redemption*, *Dead Man Walking*, and *Toy Story*.

### 2. Popularity-Based Recommendation

- Calculated the number of ratings and average rating for each movie.
- Applied a minimum rating threshold to reduce unreliable recommendations.
- Implemented Bayesian Smoothing using the IMDb Weighted Rating formula.
- Ranked movies using their weighted scores.

## Testing & Evaluation

Tested the Content-Based Filtering model using different movie inputs:

| Input Movie | Recommendation Quality |
|---|---|
| The Shawshank Redemption | Highly Logical |
| Dead Man Walking | Logical (self-recommendation bug identified and fixed) |
| Toy Story | Excellent |

Testing helped identify a tie-sorting issue where the input movie could appear in its own recommendation list. This was resolved using explicit index filtering.

## Cold-Start Problem

The cold-start problem occurs when a recommendation system encounters a new user or a new movie without sufficient rating or interaction history.

- **New User:** Collaborative filtering cannot make reliable personalized recommendations without previous ratings. A popularity-based recommendation approach can provide initial suggestions.
- **New Movie:** Collaborative filtering struggles when a movie has no user ratings. Content-based filtering can help recommend it using available movie metadata, such as genres.

## Key Learnings

- Understanding different recommendation system architectures.
- Implementing TF-IDF and Cosine Similarity.
- Understanding Bayesian Smoothing and weighted ratings.
- Working with sparse matrices and collaborative filtering.
- Identifying recommendation bugs through test cases.
- Understanding cold-start limitations.
- Exploring the possibility of building a Hybrid Recommendation System.

## Future Improvements

A potential next step is to develop a Hybrid Recommendation System combining:

- Content-Based Similarity
- Item-Based Collaborative Filtering
- Popularity-Based Weighted Scores

This could improve recommendation quality by combining movie metadata, user preferences, and overall movie popularity.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- SciPy
- Google Colab

## Dataset & License

**Dataset:** [MovieLens Latest Dataset](https://grouplens.org/datasets/movielens/latest/)

**Source:** GroupLens Research, University of Minnesota.

**Usage License:** The dataset's accompanying README specifies research-use conditions. These include acknowledging the dataset, not implying endorsement by GroupLens or the University of Minnesota, and obtaining permission before commercial or revenue-bearing use. Redistribution is permitted under the same conditions.

**Citation:**

Harper, F. Maxwell, and Joseph A. Konstan. (2015). *The MovieLens Datasets: History and Context.* ACM Transactions on Interactive Intelligent Systems, 5(4), 19:1–19:19.

## Author

**Aditya**

Machine Learning
