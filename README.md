<h1> E-Commerce RAG Pipeline with Data Cleaning & Similarity Search</h1>

<h2> Overview</h2>
<p>
This project demonstrates a <strong>complete Retrieval-Augmented Generation (RAG) pipeline</strong> for e-commerce product data — from raw JSON data to semantic similarity search using a vector database. The dataset includes various products with detailed attributes, initially provided in a <strong>nested JSON format</strong>.
</p>
<p>
While the overall project is focused on building a <strong>RAG pipeline</strong>, <strong>data cleaning and normalization</strong> is a crucial part of the workflow. This includes flattening nested JSON data, standardizing inconsistent fields, and cleaning textual descriptions to prepare the data for feature engineering and vectorization.
</p>
<p>
After cleaning, the data is <strong>feature-engineered</strong>, converted into embeddings, and stored in a <strong>vector database</strong> to enable <strong>semantic similarity search</strong> — forming a complete end-to-end RAG pipeline for e-commerce products.
</p>

<h2> Project Workflow</h2>
<ol>
  <li>
    <strong>Data Loading</strong><br>
    Loaded raw nested JSON product data from the e-commerce platform.
  </li>
  <li>
    <strong>Data Flattening & Exploration</strong><br>
    Flattened nested JSON structures into a structured DataFrame. Explored the dataset to identify inconsistencies and irregularities.
  </li>
  <li>
    <strong>Data Cleaning & Normalization</strong><br>
    - Standardized inconsistent text fields across product attributes.<br>
    - Normalized numeric fields such as prices, ratings, and stock quantities.<br>
    - Cleaned textual descriptions and categories to remove inconsistencies and prepare them for embedding.<br>
    - Saved both <strong>raw JSON</strong> and <strong>cleaned structured data</strong> for reference.<br>
    - Although cleaning is an important stage, it is part of the larger RAG pipeline workflow.
  </li>
  <li>
    <strong>Feature Engineering</strong><br>
    Converted cleaned attributes into structured features suitable for embedding generation and similarity search.
  </li>
  <li>
    <strong>Vector Database & Similarity Search</strong><br>
    Generated embeddings from product features, stored them in a <strong>vector database</strong>, and performed semantic similarity search to retrieve related products efficiently.
  </li>
</ol>

<h2> Key Learnings</h2>
<ul>
  <li>Building a RAG pipeline involves more than cleaning — but proper data cleaning is crucial for success.</li>
  <li>Flattening and normalizing nested JSON data ensures that the pipeline can handle real-world e-commerce datasets.</li>
  <li>Once clean, the dataset can be used for embedding generation and semantic search applications.</li>
  <li>Keeping both raw and cleaned datasets ensures reproducibility and comparison.</li>
</ul>

<h2> Repository Structure</h2>
<pre>
E-Commerce-RAG-Pipeline/
├── data/
│   ├── raw/               # Original JSON product data
│   ├── cleaned/           # Flattened and cleaned data (DataFrame)
├── notebooks/
│   ├── data_cleaning.ipynb
│   ├── feature_engineering.ipynb
│   ├── vector_search.ipynb
├── vectorstore/           # Vector database files
├── README.md
</pre>

<h2> Technologies Used</h2>
<ul>
  <li><strong>Python</strong></li>
  <li><strong>Pandas</strong> for data manipulation</li>
  <li>JSON handling and flattening</li>
  <li>Vector database for semantic similarity search</li>
</ul>

<h2> Highlights</h2>
<ul>
  <li>Demonstrates flattening and cleaning nested JSON data from an e-commerce platform.</li>
  <li>Shows normalization, text cleaning, and feature engineering as part of an end-to-end RAG pipeline.</li>
  <li>End-to-end semantic similarity search on product data using vector embeddings.</li>
  <li>Includes both raw JSON and cleaned structured datasets for reproducibility and learning.</li>
</ul>
