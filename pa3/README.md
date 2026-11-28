# Yelp Reviews Analysis (PA3)

## Project Goal
The goal of this project is to analyze Yelp reviews to identify patterns in customer feedback, review characteristics, and business ratings. Using PySpark, we aim to explore how review activity and engagement relate to customer experiences and identify meaningful trends across businesses and reviews.

## Research Questions
1. **How do average review ratings and review activity vary over time?**
   - Examine review counts and average star ratings across different years to identify trends in customer feedback
2. **How does review length relate to the number of useful votes a review receives?**
   - Group reviews by text length and compare their average useful votes to explore whether review length is associated with user engagement.

## Dataset Description
**Dataset:** Yelp Academic Dataset - Reviews

**What one rows represents:** One individual Yelp review submitted by a user for a business.

**Primary Key:** 'review_id'

## Important Columns
| Column | Data Type | Description | Unit |
|---|---|---|---|
| `review_id` | String | Unique review identifier | N/A |
| `user_id` | String | Reviewing user's identifier | N/A |
| `business_id` | String | Reviewed business identifier | N/A |
| `stars` | Double | Review rating | Stars (1–5) |
| `date` | Timestamp | Review posting date | Date/time |
| `text` | String | Review content | Text |
| `useful` | Long | Useful votes | Votes |
| `funny` | Long | Funny votes | Votes |
| `cool` | Long | Cool votes | Votes |
