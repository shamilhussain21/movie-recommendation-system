# Movie Recommendation System

A **Content-Based Movie Recommendation System** built using Python and machine learning techniques.  
This project recommends movies similar to a given movie by analyzing features such as **genres, keywords, overview, cast, and crew** from the dataset.

---

## 📂 Project Structure

- `Recommendation_System.ipynb` — Jupyter Notebook with complete movie recommendation system code  
- `dataset/`
  - `movies.csv` — Movies dataset containing details such as id, title, genres, overview, keywords, etc.  
  - `credits.csv` — Cast and crew information for each movie  
- `README.md` — Project documentation

---

##  Dataset
The dataset contains information about movies and their credits (cast & crew).  
- **movies.csv** → movie details (id, title, genres, overview, keywords, etc.)  
- **credits.csv** → cast and crew information  

Both datasets are merged on the **title** column for building the recommendation system.

---

## Steps in the Project

1. **Import Libraries**  
   Used `pandas`, `numpy`, `ast`, `nltk`, `sklearn`, and `pickle`.

2. **Load Dataset**  
   Loaded `movies.csv` and `credits.csv`.

3. **Data Preprocessing**  
   - Merged datasets on `title`.  
   - Selected useful features: `movie_id`, `title`, `overview`, `genres`, `keywords`, `cast`, `crew`.  
   - Handled missing values and duplicates.  
   - Converted dictionary-like columns (`genres`, `keywords`, `cast`, `crew`) into lists of strings.  

4. **Feature Engineering**  
   - Extracted top 3 actors from `cast`.  
   - Extracted director from `crew`.  
   - Removed spaces in multi-word values (e.g., *Science Fiction → ScienceFiction*).  
   - Combined all features into a new column `tags`.  
   - Converted text to lowercase and applied stemming with **PorterStemmer**.  

5. **Vectorization**  
   - Used **CountVectorizer** to convert text (`tags`) into vectors.  
   - Represented each movie as a vector of words.

6. **Similarity Calculation**  
   - Calculated **cosine similarity** between movie vectors.  

7. **Recommendation Function**  
   Defined `recommend(movie)` that:  
   - Finds the index of the given movie.  
   - Sorts similarity scores.  
   - Returns the **top 5 similar movies**.  

---

## Example Output

```python
recommendationsystem('Spider-Man 3')

Spider-Man 2
Spider-Man
The Amazing Spider-Man 2
The Amazing Spider-Man
Superman Returns

