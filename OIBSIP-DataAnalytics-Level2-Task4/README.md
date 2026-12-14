# Google Play Store Analysis

## Oasis Infobyte Data Analytics Internship
**Level 2 – Task 4: Unveiling the Android App Market**

## Project Overview
This project analyzes Google Play Store apps and user reviews to understand app categories, ratings, installations, pricing patterns, and customer sentiment.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- TextBlob
- Plotly
- Google Colab

## Dataset
- Google Play Store Apps Dataset
- Google Play Store User Reviews Dataset

## Data Cleaning
- Removed duplicate records.
- Handled missing values.
- Corrected data types for Reviews, Installs, Price, and Size.
- Removed one malformed dataset row.
- Converted app sizes into MB.

## Analysis Performed
- App distribution by category.
- Rating distribution and average ratings.
- App size vs installations and correlation.
- Free vs paid app analysis.
- Paid app price distribution.
- Estimated revenue by category.
- Sentiment analysis using TextBlob.
- Category-wise positive, negative, and neutral sentiment.
- Interactive sentiment visualization using Plotly.

## Key Insights
1. Free apps dominate the dataset, with 9,592 free apps compared to 765 paid apps.
2. App size and installations have a very weak positive correlation of approximately 0.05.
3. Positive reviews are the highest, with 17,872 positive reviews.
4. FAMILY, GAME, and TOOLS are the most saturated categories.
5. COMICS has the highest positive sentiment percentage, while GAME has the highest negative sentiment percentage.

## Conclusion
This analysis helps developers understand market competition, user preferences, app ratings, pricing trends, and opportunities to improve app experiences.

**Note:** Estimated revenue is a rough calculation based on installations multiplied by listed price. It does not represent actual developer earnings.
