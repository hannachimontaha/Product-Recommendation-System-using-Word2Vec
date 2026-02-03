🛒 Product Recommendation System
Word2Vec-Based Item Embeddings for Behavioral Recommendation
Overview

This project presents an embedding-based recommendation system built using Word2Vec to model product similarity from user purchase behavior.
Inspired by NLP representation learning, transactional data is transformed into sequential signals to learn latent product embeddings that capture co-purchase patterns.

The system demonstrates end-to-end data science workflow, from data cleaning and exploratory analysis to representation learning and recommendation logic.

Problem Statement

Traditional collaborative filtering approaches often struggle with:

Sparse user–item matrices

Cold-start items

Scalability limitations

This project addresses these challenges by learning dense vector representations of items using distributional semantics, enabling efficient similarity computation and recommendation generation.

Dataset

Transactional data from an online retail platform, containing:

InvoiceNo: Transaction identifier

StockCode: Product identifier

Description: Product description

Quantity: Units purchased

InvoiceDate: Timestamp

CustomerID: User identifier

Country: Customer location

After preprocessing, the dataset includes 4,372 unique customers and thousands of distinct products.

Methodology
1. Data Preparation

Removal of missing and invalid records

Filtering of negative quantities and cancellations

Aggregation of transactions into customer purchase sequences

Conversion of categorical identifiers into model-ready formats

Each customer’s transaction history is treated as a sequence, analogous to a sentence in NLP.

2. Exploratory Data Analysis

Key analytical insights include:

Revenue evolution and monthly growth trends

Customer purchasing behavior by time and geography

Product demand distribution and long-tail effects

RFM (Recency, Frequency, Monetary) analysis

These analyses support feature understanding and modeling decisions.

3. Representation Learning with Word2Vec

A Skip-Gram Word2Vec model is trained on customer purchase sequences to learn product embeddings.

Model configuration:

Architecture: Skip-Gram

Embedding dimension: 100

Context window: 10

Negative sampling: 10

The learned vectors encode semantic similarity between products based on shared purchasing context.

4. Dimensionality Reduction & Visualization

Product embeddings are projected to 2D using UMAP

Visualization reveals coherent product clusters

Similar items naturally group together without explicit labels

This validates the quality of learned representations.

5. Recommendation Strategies
Item-to-Item Recommendation

Computes cosine similarity between product embeddings

Returns top-K similar items

User-Based Recommendation

Aggregates embeddings of items previously purchased by a user

Generates recommendations using:

Full purchase history

Most recent N interactions

This approach supports personalized, behavior-driven recommendations.

Evaluation

The project currently focuses on qualitative validation, including:

Semantic coherence of similar items

Visual inspection of embedding clusters

Manual relevance checks

Future work includes quantitative evaluation using:

Precision@K / Recall@K

MAP and NDCG

Offline train-test split strategies

Technologies & Tools

Python

Pandas, NumPy

Gensim (Word2Vec)

Scikit-learn

UMAP

Matplotlib, Plotly

Jupyter / Google Colab

Key Skills Demonstrated

End-to-end data science pipeline

Feature engineering from raw transactional data

Representation learning and embeddings

Recommender system design

Model interpretability and visualization

Scalable similarity-based inference

Project Scope

This project was developed for learning, experimentation, and portfolio demonstration, emphasizing:

Practical ML system design

Adaptation of NLP techniques to structured data

Reproducible and explainable modeling choices

Future Enhancements

Quantitative offline evaluation metrics

Hybrid recommendation (embeddings + metadata)

Temporal and sequential modeling

Model comparison with matrix factorization

Deployment via REST API

Author

Montaha Hannachi
Data Scientist | Machine Learning Engineer
Focus areas: Recommender Systems, Representation Learning, Applied ML

References

Mikolov et al., Efficient Estimation of Word Representations in Vector Space

McCormick ML, Word2Vec for Recommender Systems
