# Vector Space Models – Word Embeddings and Semantic Relationships

In this notebook, I explored vector space models for representing words numerically and understanding semantic relationships between them. The objective was to utilize pre-trained word embeddings to perform linguistic reasoning tasks such as word analogy prediction, similarity measurement, and visualization through dimensionality reduction.

I focused on leveraging pre-trained embeddings rather than training from scratch, demonstrating how modern NLP systems can infer meaning from numerical vector representations of words.

Core Objectives

Predict Word Analogies:
Implemented models capable of answering analogy questions like
“Athens is to Greece as Bangkok is to ___?”
by performing vector arithmetic on word embeddings.

Measure Semantic Similarity:
Computed the similarity between words using both cosine similarity and Euclidean distance, quantifying how closely related two words are in semantic space.

Evaluate Model Accuracy:
Applied the analogy prediction model to a dataset of capital-city and country pairs and achieved a prediction accuracy of approximately 92%, demonstrating the effectiveness of vector-based reasoning.

Dimensionality Reduction with PCA:
Implemented Principal Component Analysis (PCA) to project 300-dimensional word vectors into a 2D space. This enabled visualization of semantic clusters — for example, “oil”, “gas”, and “petroleum” appearing near each other, as did “happy”, “sad”, and “joyful”.

## Methodology

Cosine Similarity Function:
Calculated as the normalized dot product between two vectors, capturing orientation-based similarity.

Euclidean Distance Function:
Measured straight-line distance between vectors, offering a geometric interpretation of dissimilarity.

Country Prediction Model (get_country):
Predicted the country corresponding to a given capital by computing

vec
=
embedding(country1)
−
embedding(city1)
+
embedding(city2)
vec=embedding(country1)−embedding(city1)+embedding(city2)

and selecting the word with the highest cosine similarity to vec.

Accuracy Evaluation (get_accuracy):
Iterated over all city–country pairs, comparing predictions to true values to compute the overall accuracy score.

PCA Implementation (compute_pca):
Reduced high-dimensional embeddings by:

De-meaning the data

Computing the covariance matrix

Extracting eigenvectors and eigenvalues via np.linalg.eigh

Projecting data onto the top principal components for visualization.

## Results

Achieved an accuracy of 0.92 in predicting countries from their capitals.

PCA visualization showed clear semantic clustering:

Resource-related terms (“oil”, “gas”, “petroleum”) appeared close together.

Emotion-related words (“happy”, “sad”, “joyful”) formed another distinct cluster.

Demonstrated that word embeddings encode rich semantic relationships, allowing vector arithmetic to capture analogical reasoning.

Conclusion

This lab showcased how vector space models can represent meaning through geometry — transforming words into numerical vectors that preserve relationships, similarities, and analogies. By combining cosine similarity, Euclidean metrics, and PCA visualization, we gained insight into how modern NLP systems leverage word embeddings to understand language structure and semantics.
