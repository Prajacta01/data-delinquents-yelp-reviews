# Yelp Reviews Analysis (PA3)

## Project Goal
The goal of this project is to analyze Yelp reviews to identify patterns in customer feedback, review characteristics, and business ratings. Using PySpark, we aim to explore how review activity and engagement relate to customer experiences and identify meaningful trends across businesses and reviews.

## Research Questions
1. **How do average review ratings and review activity vary over time?**
   - Examine review counts and average star ratings across different years to identify trends in customer feedback.
2. **Which businesses have the highest average review ratings within each state?**
   - Identify the top three businesses in each state based on average review ratings, considering only businesses with at least 5 reviews in the prepared dataset.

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
| `useful` | Integer | Useful votes received | Votes |
| `funny` | Integer | Funny votes received | Votes |
| `cool` | Integer | Cool votes received | Votes |
| `review_time` | Timestamp | Date and time the review was posted | Date/time |
| `text` | String | Written review content | Text |
| `review_year` | Integer | Year the review was posted | Calendar year |
| `text_length` | Integer | Number of characters in the review | Characters |
| `positive` | Integer | Indicates whether a review received 4 or 5 stars | Binary (0 or 1) |

## Instructions to Run
## Requirements
Google Colab or Jupyter Notebooks

Python

PySpark

DuckDB
## Running the Notebook
1. Clone or download the project repository from GitHub.
2. Open the 'pa3' project directory.
3. Open 'notebooks/pa3_pyspark.ipynb' using Google Colab or Jupyter Notebook.
4. Make sure the sample dataset files provided with the project are available in the 'data/sample/' directory.
5. Verify that the notebook's file paths point to the correct project directory.
6. Run the notebook cells in order.

## AI Disclosure

Used AI to debug, for placing data in CSV files, how to implement DuckDb in Google Colab, as well as how to get input databytes.
