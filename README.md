# 🎬 Movie Recommender System

A simple **content-based movie recommendation system** built using Python and Machine Learning concepts.

## 📌 About the Project

This project recommends movies based on their similarity to a movie selected by the user. It uses information such as **genres, keywords, overview, cast, and director** to find similar movies.

## ⚙️ How It Works

1. Load and merge the TMDB movies and credits datasets.
2. Clean and preprocess the movie information.
3. Combine relevant movie details into a single **tags** column.
4. Convert the tags into numerical vectors using **Bag of Words**.
5. Calculate similarity between movies using **Cosine Similarity**.
6. Recommend the top 5 movies similar to the selected movie.

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Pickle
* Jupyter Notebook

## 📂 Dataset

The project uses the **TMDB 5000 Movies Dataset**, containing movie details such as genres, cast, crew, keywords, and descriptions.

## 🚀 Example

```python
recommend("Avatar")
```

The system returns 5 movies that are most similar to *Avatar*.

## 📁 Output Files

* `movies_dict.pkl` – Processed movie data
* `similarity.pkl` – Movie similarity matrix

This project was created as a learning project to understand **text vectorization, cosine similarity, and recommendation systems**.
