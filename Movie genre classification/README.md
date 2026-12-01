# Movie Genre Classification

A machine-learning project that predicts a movie's genre from its plot description. The notebook uses TF-IDF features and a linear Support Vector Classifier (`LinearSVC`).

## Project structure

```text
Data/
  train_data.txt
  test_data.txt
  test_data_solution.txt
models/
  movie_genre_model.pkl
  tfidf_vectorizer.pkl
notebooks/
  Movie_Genre_Classification.ipynb
```

The data files use ` ::: ` as a separator:

- `train_data.txt`: ID, title, genre, description
- `test_data.txt`: ID, title, description
- `test_data_solution.txt`: ID, title, genre, description

## How it works

The notebook cleans the training data, splits it into training and validation sets, converts descriptions to TF-IDF features (unigrams and bigrams), and trains a `LinearSVC` classifier. It reports classification metrics and saves the trained classifier and vectorizer in `models/`.

## Setup

Use Python 3 and install the notebook dependencies:

```bash
python -m pip install pandas numpy scikit-learn matplotlib seaborn joblib jupyter
```

## Run the notebook

From the project root:

```bash
jupyter notebook notebooks/Movie_Genre_Classification.ipynb
```

Before running, update the `train_path` value in the data-loading cell to point to `Data/train_data.txt` on your computer. The confusion-matrix cell also uses Seaborn; make sure the notebook imports it with `import seaborn as sns`.

## Predict a genre

After training, or with the saved model files available, load the classifier and vectorizer and predict from a plot description:

```python
import joblib

model = joblib.load("models/movie_genre_model.pkl")
vectorizer = joblib.load("models/tfidf_vectorizer.pkl")

description = "A detective investigates a series of mysterious crimes."
features = vectorizer.transform([description])
predicted_genre = model.predict(features)[0]
print(predicted_genre)
```

Only load pickle files from sources you trust.
