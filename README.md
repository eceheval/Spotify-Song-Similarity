# Spotify Song Similarity — Autoencoder + Cosine Similarity



A deep-learning based music similarity system that uses an autoencoder to generate latent song embeddings and identifies similar songs using cosine similarity.

## 1. Overview

 

This project uses a Spotify dataset containing audio features of thousands of tracks.  
The goal is to build a **song recommendation / similarity system** by:

*   Normalizing audio features
    
*   Compressing them into a **latent vector** with an autoencoder
    
*   Measuring similarity using **cosine similarity**
    

Users can search by **song name**, **artist**, or **custom feature ranges**, and the system returns the most similar tracks.

* * *

## 2. Technologies Used

 

*   Python
    
*   Pandas / NumPy
    
*   Scikit-learn (MinMaxScaler, Cosine Similarity)
    
*   TensorFlow / Keras (Autoencoder)
    
*   Matplotlib
    
*   Google Colab
    

* * *

## 3. Features

 

✔ Min–Max feature normalization  
✔ Deep-learning autoencoder (dimensionality reduction)  
✔ Latent space similarity computation  
✔ Search by song name, artist, or audio features  
✔ Custom filtering logic for dynamic recommendations  
✔ Fully reproducible on Google Colab

* * *

## 4. Project Workflow (The Process)



1.  **Dataset loaded**  
    Spotify audio features (danceability, energy, tempo, valence, etc.)
    
2.  **Preprocessing**
    
    *   Null values removed
        
    *   Feature selection
        
    *   Min–Max normalization
        
3.  **Autoencoder training**
    
    *   16→8 dimensional compression
        
    *   Adam optimizer
        
    *   MSE loss
        
    *   50 epochs
        
4.  **Latent feature extraction**  
    Encoder output used as compact representation of each track.
    
5.  **Similarity computation**  
    Cosine similarity matrix generated from latent vectors.
    
6.  **User interaction module**  
    Users can query the system by:
    
    *   Song name
        
    *   Artist name
        
    *   Feature ranges (e.g. energy: 0.3–0.7)
        

* * *

## 5. What I Learned

 

*   Designing a simple deep-learning based recommendation system
    
*   Working with Spotify audio features
    
*   Dimensionality reduction using autoencoders
    
*   Cosine similarity for high-dimensional comparisons
    
*   Normalization strategies for ML models
    
*   Building an interactive filtering pipeline
    

* * *

## 6. What Could Be Improved

 

*   Add a larger dataset for better generalization
    
*   Train a deeper autoencoder for richer latent space
    
*   Implement PCA or UMAP comparison
    
*   Provide a web UI or integrate with Spotify API
    
*   Add evaluation metrics (reconstruction loss curves, feature variance)
    

* * *

## 7. How to Run the Project

### Install dependencies

# 

`pip install pandas numpy scikit-learn tensorflow matplotlib`

### Upload dataset 

# 
 
### Run the script

# 

`python spotify_similarity.py`

* * *

## 8. Sample Outputs
<img width="444" height="296" alt="image" src="https://github.com/user-attachments/assets/806586e2-3afa-48b8-ac67-f288cfa8a08b" />
<img width="467" height="290" alt="image" src="https://github.com/user-attachments/assets/1ed6b362-eab1-4904-8c2d-68ea09714a7f" />
