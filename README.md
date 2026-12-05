# Calories in Recipes Analysis
This is a project for DSC80 at UCSD by Julina Liu.

## Introduction ##
The dataset I'm using is Recipes and Ratings by Food.com which has recipes and its reviews posted since 2008. Food is crucial to fueling your body, and the type of food we eat can impact our health. According to the American Psychology Association, the recommended daily calorie amount for adult men is 2000-3000 calories and for adult women, it is 1600-2400 calories. It is important to look at the number of calories a recipe has to ensure you are meeting your calorie goals. This lead me to the question: **What types of recipes tend to have the most calories?**

The dataset `recipe` has 83782 rows and has 12 columns: 
| Column Name | Description |
| :--- | :--- |
| `'name'` | recipe name |
| `'id'` | recipe ID |
| `'minutes'` | minutes to prepare recipe |
| `'contributor_id'` | user ID who submitted this recipe |
| `'submitted'` | date recipe was submitted |
| `'tags'` | Food.com tags for recipe |
| `'nutrition'` | nutrition information in the form [calories (#), total fat (PDV), sugar (PDV), sodium (PDV), protein (PDV), saturated fat (PDV), carbohydrates (PDV)]; PDV stands for “percentage of daily value” |
| `'n_steps'` | number of steps in recipe |
| `'steps'` | text for recipe steps, in order |
| `'description'` | user-provided description |
| `'ingredients'` | text for recipe ingredients |
| `'n_ingredients'` | number of ingredients in recipe |

The dataset `interactions` has 731927 rows and 5 columns:
| Column | Description |
| :--- | :--- |
| `'user_id'` | User ID |
| `'recipe_id'` | Recipe ID |
| `'date'` | Date of interaction |
| `'rating'` | Rating given |
| `'review'` | Review text |


## Data Cleaning and Exploratory Data Analysis ##
### Data Cleaning ###
To use the two datasets, we need to do some data cleaning. These are the following steps I did:
1. Left merged the `recipes` and `iteractions` datasets on *id* and *recipe_id* 
    - This merges the two datasets together combining each recipe with its reviews.
2. Filled all ratings of 0 with `np.nan`
    - Recipes with a rating of 0 will drop the averages because ratings have to be from 1-5, so a rating of 0 means the recipe has not been rated. 
3. Added a `avg_rating` column with the average rating per recipe
    - This creates a single value by getting the mean rating from all the reviews for each recipe.
4. Changed the `submitted` and `date` columns into `pd.DateTime` objects
    - This makes it easier to access the 
5. Changed the values in the `steps`, `tags` and `ingredients` column from strings to a list 
    - Changing the the values from strings to a list allow us to use  the individual element inside each list.

7. Changed the values in the `nutrition` column from strings to a list. Added `calories`, `total fat`, `sugar`, `sodium`, `protein`, `saturated fat`, `carboyhydrates` columns to to the dataframe. 
    - Changing the nutrition column from a string to a list allows us to use the nutritional information inside the list. Seperating the nutritional information into seperate columns is possible because there is set number of values and allows us to access indvidual numerical values.
8. Added `is_main`,`is_dessert`, and `dish_type` columns to indicate if a recipe was tagged 'main-dish' or 'dessert'
    - Seperating the recipes into main and dessert allows me to compare the two and see if there are any differences
8. Dropped the rows with duplicate recipe ids and the `review` column
    - This allows us for a cleaner analysis since most values in the merged dataframe are repeated because they are the same recipe. I dropped the `review` column since I will not be using it.

After cleaning the datasets, we can start the analysis. This is the `head` of the cleaned dataset:
| name                               |     id |   minutes |   contributor_id | submitted   | tags                                                                  |   n_steps | steps                            | description                                 | ingredients                                   |   n_ingredients |   user_id | date       |   rating |   avg_rating | is_main   | is_dessert   | dish_type   |   calories |   total fat |   sugar |   sodium |   protein |   saturated fat |   carbohydrates |
|:-----------------------------------|-------:|----------:|-----------------:|:------------|:----------------------------------------------------------------------|----------:|:---------------------------------|:--------------------------------------------|:----------------------------------------------|----------------:|----------:|:-----------|---------:|-------------:|:----------|:-------------|:------------|-----------:|------------:|--------:|---------:|----------:|----------------:|----------------:|
| 1 brownies in the world best ever  | 333281 |        40 |           985201 | 2008-10-27  | 60-minutes-or-less time-to-make course main-ingredient preparation... |        10 | heat the oven to 350f...         | these are the most; chocolatey, moist, r... | bittersweet chocolate unsalted butter eggs... |               9 |    386585 | 2008-11-19 |        4 |            4 | False     | True         | dessert     |      138.4 |          10 |      50 |        3 |         3 |              19 |               6 |
| 1 in canada chocolate chip cookies | 453467 |        45 |          1848091 | 2011-04-11  | 60-minutes-or-less time-to-make cuisine preparation north-american... |        12 | pre-heat oven the 350 degrees... | this is the recipe that we use at my sch... | white sugar brown sugar salt...               |              11 |    424680 | 2012-01-26 |        5 |            5 | False     | False        | NaN         |      595.1 |          46 |     211 |       22 |        13 |              51 |              26 |
| 412 broccoli casserole             | 306168 |        40 |            50969 | 2008-05-30  | 60-minutes-or-less time-to-make course main-ingredient preparation... |         6 | preheat oven to 350 degrees...   | since there are already 411 recipes for ... | frozen broccoli cuts cream of...              |               9 |     29782 | 2008-12-31 |        5 |            5 | False     | False        | NaN         |      194.8 |          20 |       6 |       32 |        22 |              36 |               3 |
| millionaire pound cake             | 286009 |       120 |           461724 | 2008-02-12  | time-to-make course cuisine preparation occasion...                   |         7 | freheat the oven to 300...       | why a millionaire pound cake?  because i... | butter sugar eggs all-purpose flour...        |               7 |    813055 | 2008-04-09 |        5 |            5 | False     | True         | dessert     |      878.3 |          63 |     326 |       13 |        20 |             123 |              39 |
| 2000 meatloaf                      | 475785 |        90 |          2202916 | 2012-03-06  | time-to-make course main-ingredient preparation main-dish...          |        17 | pan fry bacon , and...           | ready, set, cook! special edition contes... | meatloaf mixture unsmoked bacon goat...       |              13 |   2204364 | 2012-03-07 |        5 |            5 | True      | False        | main        |      267   |          30 |      12 |       12 |        29 |              48 |               2 |

### Univariate Analysis ###
This is the distrubtion of total calories. It is strongly right-skewed. Some recipes may have a large amount of calories because serving size is not accounted for in the dataset. I limited the histogram to display recipes under 4,000 calories for readibility. 

<iframe
  src="assets/calorie_distribution.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

### Bivariate Analysis ###
This is a side by side box plot showing the distributions of calories for main dishes and desserts. Calories have been scaled with log since it is heavily right-skewed. Recipes classfied as a main-dish have a larger median than recipes classified as a dessert. Both distributions have large outliers. 

<iframe
  src="assets/bivariate.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

### Interesting Aggregates ###
This pivot table shows the median calories of recipes grouped by their number of ingredients(
Very few: 1-5, Few: 6-8, Some 9-10
, Several 11-13, Many: 14+
)
and their dish type. It can be seen that recipes that are tagged with `main-dish` have a higher median of calories compared to recipes that are tagged with `dessert`. 


| ingredient_count   |   dessert |   main |
|:-------------------|----------:|-------:|
| Very Few           |    207.2  | 352.2  |
| Few                |    278.95 | 388.6  |
| Some               |    288.4  | 406.05 |
| Several            |    328.2  | 428.6  |
| Many               |    439.4  | 490.5  |

## Assesment of Missingness ##
### NMAR Analysis ###

