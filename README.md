# DSAI3202
**Maymona Mustafa, 60306027**

---

# Lab 3 — DSAI3202: Data Preprocessing on Azure 

---

## Objective
This lab processes Amazon Electronics reviews data using Azure Databricks following the Medallion architecture (Bronze → Silver → Gold). The goal is to clean, enrich, and transform raw data into a curated dataset ready for analytics and machine learning.

---

## Homework Answers

### Question 1) How do the notebooks map to the ETL process?

The three notebooks map to the Extract, Transform, Load process as:
- 01_load_and_clean_reviews handles Extract and Transform. It reads the raw review data from the Silver layer, cleans it by removing null values and invalid ratings, and saves the cleaned version back to Silver.
- 02_enrich_with_metadata handles Transform. It reads product metadata from the Bronze layer, joins it with the cleaned reviews to add product information like title and brand, and saves the enriched data to Silver.
- 03_write_gold_features_v1 handles Load. It reads the enriched data, selects the final set of features needed for analysis, and writes the curated dataset to the Gold layer.


### Question 2) What other enrichment can you do to the current Gold layer?

Additional Enrichment Ideas:
- Reviewer activity level
- Product popularity
- Review word or character count

Visualisations Created:
- To demonstrate the value of the curated Gold dataset, I created a 04_visualizations notebook in DataBricks:
  - Ratings Over Time
  - Rating Distribution
  - Brands Comparisons


---

## Tools & Technologies
- Azure Databricks
- Apache Spark
- Azure Data Lake Storage Gen2 (ADLS Gen2)
- Parquet
- Python (PySpark)
- Matplotlib / Seaborn 

---

## Azure Storage Structure
``` bash
Storage Account: amazondatalake60306027
├── raw/ (Bronze layer)
│   ├── reviews_Electronics_5.json
│   └── meta_Electronics_fixed.json
├── processed/ (Silver layer)
│   ├── reviews/
│   │   └── review_year=YYYY/
│   ├── clean_reviews/
└── curated/ (Gold layer)
    └── features_v1/
```

---

## Setup Instructions

1. Create Azure Databricks Workspace
  - Resource Group: [your-resource-group]
  - Workspace Name: amazon-dbx-60XXXXXX
  - Region: Same as Storage Account
2. Create Databricks Cluster
  - Cluster Name: amazon-cluster-60XXXXXX
  - Databricks Runtime: 13.3 LTS
  - Min Workers: 2 | Max Workers: 4
  - Auto Termination: 30 minutes
3. Configure Storage Access
  ``` bash
  storage_account_name = "amazon60XXXXXX"
  storage_account_key = "YOUR_STORAGE_ACCOUNT_KEY"
  
  spark.conf.set(
      f"fs.azure.account.key.{storage_account_name}.dfs.core.windows.net",
      storage_account_key
  )
  ```

---

## Notebooks Description

Notebook 1: 01_load_and_clean_reviews.py
  Purpose: Extract and clean review data
  Loads Parquet reviews from Silver layer
  Removes null values in critical fields (asin, reviewerID, overall)
  Filters ratings to valid range (1-5)
  Cleans review text (trim, minimum length)
  Saves cleaned data to: processed/clean_reviews/

Notebook 2: 02_enrich_with_metadata.py
  Purpose: Enrich reviews with product metadata
  Loads cleaned reviews from Silver layer
  Loads product metadata JSON from Bronze layer
  Selects relevant columns: title, brand, price
  Left join on asin field
  Saves enriched data to: processed/enriched_reviews/

Notebook 3: 03_write_gold_features_v1.py
  Purpose: Create curated Gold dataset
  Loads enriched reviews from Silver layer
  Selects final feature set (13 features)
  Performs quality checks
  Writes to Gold layer: curated/features_v1/

Notebook 4: 04_visualizations.py
  Purpose: Generate insights from Gold data
  Loads curated dataset
  Creates visualizations using Matplotlib
  Analyzes rating trends and patterns

---

## Conclusion

This lab demonstrates a complete Azure Databricks data preprocessing workflow:
  - Raw JSON data processed through Medallion architecture (Bronze → Silver → Gold)
  - Data cleaning and validation using Apache Spark DataFrames
  - Data enrichment by joining reviews with product metadata
  - Parquet conversion for optimized storage and query performance
  - Partitioned storage by year for efficient data retrieval
  - Curated Gold dataset creation with 13 selected features
  - Automated ETL pipeline orchestration using Databricks Jobs
  - Data visualization to extract insights from curated dataset
  - Cost management through cluster auto-termination
  - End-to-end pipeline ready for analytics and machine learning

---
