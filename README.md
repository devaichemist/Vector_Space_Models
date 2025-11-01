# Vector Space Models – Word Embeddings and Semantic Relationships

In this notebook, I explored vector space models for representing words numerically and understanding semantic relationships between them. The objective was to utilize pre-trained word embeddings to perform linguistic reasoning tasks such as word analogy prediction, similarity measurement, and visualization through dimensionality reduction.

I focused on leveraging pre-trained embeddings rather than training from scratch, demonstrating how NLP systems can infer meaning from numerical vector representations of words.

### Core Objectives

Predict Word Analogies: Implemented models capable of answering analogy questions like “Athens is to Greece as Bangkok is to ___?” by performing vector arithmetic on word embeddings.

Measure Semantic Similarity: Computed the similarity between words using both cosine similarity and Euclidean distance, quantifying how closely related two words are in semantic space.

Evaluate Model Accuracy: Applied the analogy prediction model to a dataset of capital-city and country pairs and achieved a prediction accuracy of approximately 92%, demonstrating the effectiveness of vector-based reasoning.

Dimensionality Reduction with PCA: Implemented Principal Component Analysis (PCA) to project 300-dimensional word vectors into a 2D space. This enabled visualization of semantic clusters — for example, “oil”, “gas”, and “petroleum” appearing near each other, as did “happy”, “sad”, and “joyful”.

## Results

Achieved an accuracy of 0.92 in predicting countries from their capitals.

PCA visualization showed clear semantic clustering:

<img width="413" height="253" alt="Screenshot 2025-11-01 at 17 23 51" src="https://github.com/user-attachments/assets/7c48da19-abd8-411d-85fe-887de5a58396" />
