# 🏙️ Airbnb NYC Market Analysis

This project explores the short-term rental market in New York City using Airbnb data in 2019.  
It is inspired by a DataCamp project and expanded to include deeper analysis and machine learning.

---

## 📂 Project Overview
As a consultant working for a real estate start-up, I was tasked with analyzing Airbnb listing data from multiple sources to provide insights on **different room types** and overall market trends in New York.  

The project is divided into three sections:
1. **Data Cleaning & Preparation**  
   - Load and merge datasets from multiple file formats (`CSV`, `TSV`, `Excel`)  
   - Handle missing values and inconsistencies  
   - Extract key summary statistics (earliest/latest reviews, average price, private room counts)

2. **Exploratory Data Analysis (EDA) & Visualization**  
   - Distribution of Airbnb prices  
   - Room type frequency (private, shared, entire homes)  
   - Neighborhood level insights (which areas are most expensive, cheapest, most common room type)  
   - Temporal patterns in reviews

3. **Machine Learning**  
   - Build simple models to predict **Airbnb listing price**  
   - Features may include room type, neighborhood, review recency, etc.  
   - Compare baseline models (Linear Regression & Decision Tree)
   - Analyse descriptive text on the listing

---

## 📊 Data

These files were provided as part of a [DataCamp Exploring Airbnb Market Trends](https://www.datacamp.com/projects/1589) project.  

The project uses three files from Airbnb NYC listings (2019):  

- **`airbnb_price.csv`** → listing prices and locations  
- **`airbnb_room_type.xlsx`** → descriptions and room types  
- **`airbnb_last_review.tsv`** → host names and last review dates  

### Dataset Overview
1. **airbnb_price.csv**  
   Contains listing prices and location details.  
   - `listing_id`: Unique identifier for each listing  
   - `price`: Nightly listing price (string, may include symbols/characters that need cleaning)  
   - `nbhood_full`: Borough and neighborhood name  

2. **airbnb_room_type.xlsx**  
   Contains listing descriptions and room types.  
   - `listing_id`: Unique identifier for each listing  
   - `description`: Text description of the listing  
   - `room_type`: Categorical variable (shared room, private room, entire home/apt)  

3. **airbnb_last_review.tsv**  
   Contains host information and last review dates.  
   - `listing_id`: Unique identifier for each listing  
   - `host_name`: Name of the host  
   - `last_review`: Date of the most recent review  

---

## 🛠️ Approach
- **Data Preparation:** merge datasets on `listing_id`, clean text fields, parse dates, extract numeric price values  
- **Exploratory Analysis:** understand market trends through descriptive statistics and plots  
- **Modeling:** use machine learning to explore price prediction and identify important features  

---

## 📌 Key Questions
- What are the earliest and latest Airbnb review dates in the dataset?  
- How many listings are private rooms?  
- What is the average listing price in NYC?  
- How do prices vary by room type and neighborhood?  
- Can we predict listing prices based on available features? 
   - Which features affect predictions the most?
- What are the most common words used in the description and how are those affected by borough and price? 
- What is the general sentiment in the descriptions used?

---

## 📈 Results & Insights
- The *earliest review date* is 2019-01-01 and the *latest review date* is 2019-07-09 
- *Price Distribution* - After removing outliers, NYC Airbnb prices center around a median of ~$119/night, with most listings between $40–$150. Entire homes/apartments dominate the market, while shared rooms remain rare.
- *Neighborhood Contrast* - The priciest areas (e.g., Manhattan, Staten Island’s Willowbrook) are 6× more expensive than the cheapest neighborhoods. High end markets are dominated by entire homes/apartments, while budget areas almost exclusively offer private rooms.
- *Seasonality* - Review activity shows a clear seasonal trend, peaking in June (~12,000 reviews) and dropping in winter/early spring, indicating higher demand in warmer months.
- *Predictive Modeling* - Using borough + room type, Decision Tree and Lasso Regression models reached MAE ≈ $35 and R² ≈ 0.47, capturing nearly half the variance in prices. Borough level predictions aligned well with real averages (e.g., Manhattan predicted ~$144 vs actual ~$149).
- *NLP Insights* - Text analysis of listing descriptions revealed meaningful patterns: high-priced listings emphasize words like apartment, spacious, loft, luxury, while low-priced ones highlight room, private, cozy. This reflects how hosts frame properties differently depending on price segment.
- *Sentiment distribution* - Most listings are neutral (12k+ with a score of 0), reflecting plain, factual descriptions. A secondary cluster shows positive sentiment (0.25–0.8), peaking at ~2,000 listings, often using words like cozy, spacious, and beautiful. Fewer than 500 listings show negative sentiment.

---

## 🚀 Future Work
- Extend analysis beyond January - July 2019 to capture full year seasonality and multi year trends in pricing and demand.
- Incorporate listing amenities, host rating, and distance to landmarks to improve model accuracy or explore other correlations.
- Explore gradient boosting XGBoost or deep learning approaches for more robust price predictions.
- Use geospatial clustering and distance based features to refine location effects beyond boroughs.

---
## ⚠️ Limitations
- Dataset only spans Jan–Jul 2019, so results may not generalize to other months, years, or post-COVID market shifts.
- Models used limited features (borough, room type); pricing is influenced by many unobserved variables (amenities, demand shocks, regulations).
- Decision Trees and Linear/Lasso Regression are interpretable but limited in capturing complex nonlinear relationships.
- Text analysis focused on word frequencies, which ignores context, sarcasm, or nuanced sentiment.
- Outlier removal reduces skew but may also discard genuine high end properties, slightly biasing results toward mid range listings.

---

## 📎 Repository Structure
```
.
├── data
│   ├── airbnb_last_review.tsv
│   ├── airbnb_price.csv
│   └── airbnb_room_type.xlsx
│   └── cleaned_airbnb.csv
│   └── filtered_airbnb.csv
├── notebooks
│   ├── 01_data_cleaning.ipynb
│   ├── 02_exploratory_analysis.ipynb
│   └── 03_modeling.ipynb
└── README.md
```
---
*Data and project idea provided by [DataCamp Exploring Airbnb Market Trends](https://www.datacamp.com/projects/1589)*
--- 

