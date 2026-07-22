# Android App Analysis Project

## Dataset Overview

The dataset contains information about Android applications from the Google Play Store. It includes app details such as category, rating, reviews, installs, size, price, genres, content rating, and monetization features.

The purpose of this dataset is to analyze app performance and understand factors affecting user ratings and popularity.

## Business Problem(s)

1. Predicting App Ratings  
Developers can predict app ratings based on features like reviews, installs, category, and price.

2. Understanding Factors Affecting App Success  
Businesses can identify factors that improve user engagement and app performance.

## ML Problem Framing

**Problem Type: Regression**

The problem is considered a regression task because the target variable, Rating, is a continuous numerical value ranging from 1 to 5.

## Target Variable & Key Features

**Target Variable:**
- Rating

**Key Features:**
- Reviews
- Installs
- Category
- Size
- Type
- Price
- Content Rating
- Genres
- In-App Purchases
- Ad Supported

## Dataset Exploration Using Pandas

### Dataset Shape

The dataset contains 11,500 rows and 15 columns.

Output:
(11500, 15)

### Data Types

Numerical columns:
- Rating (float64)
- Reviews (int64)
- Price (float64)

Categorical columns:
- App
- Category
- Size
- Installs
- Type
- Content Rating
- Genres
- Last Updated
- Current Ver
- Android Ver
- In-App Purchases
- Ad Supported

### Missing Values

The Rating column contains 5377 missing values, while all other columns have no missing values.

## Three Key Observations

1. The dataset contains information about 11,500 Android applications with 15 features.

2. The average app rating is approximately 4.06, showing generally positive user feedback.

3. Most applications are free, and the reviews column contains some highly popular apps with millions of reviews.