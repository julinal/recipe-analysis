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

I think the `avg_rating` column could be NMAR because the other missing columns `name`, `user_id`, and `date` only have one missing value. To test for NMAR, we have to determine if the missingness of the `avg_rating` column depends on other columns. The columns I will be testing are `n_steps` and `protein`. 

### Missingness Depedency ###

For `n_steps`, the hypotheses are as follows: 

**Null Hypothesis:** The distribution of `n_steps` when `avg_rating` is missing is the same as the distribution of `n_steps` when `avg_rating` is not missing. 

**Alternative Hypothesis** The distrubtion of `n_steps` when `avg_rating` is missing is different from the distribution of `n_steps` when `avg_rating` is not missing. 

I ran a permutation test using Kolmogorov–Smirnov (KS) as my test statstic. 

This graph shows the distribution of `n_steps` by the missingness of `avg_rating`.
<iframe
  src="assets/n_steps_avg_rating_dist.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

After running the permutation test, I got a p-value of 0.0 which is less than the alpha level of 0.05, so I reject the null hypothesis. Therefore, the data supports that the distribution of `n_steps` depends on the missingness of `avg_rating`. 

This graph shows the empirical distriution of the K-S statistic I got from running the permutation test.

<iframe
  src="assets/n_steps_avg_rating_perm.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

For `protein`, the hypotheses are as follows:

**Null Hypothesis:** The distribution of `protein` when `avg_rating` is missing is the same as the distribution of `protein` when `avg_rating` is not missing. 

**Alternative Hypothesis** The distrubtion of `protein` when `avg_rating` is missing is different from the distribution of `n_steps` when `avg_rating` is not missing. 

Similarly to `n_steps`, I conducted a permutation test using Kolmogorov–Smirnov (KS) as my test statstic. 

This graph shows the distrubtion of `protein` by the missingness of `avg_rating`.

<iframe
  src="assets/protein_avg_rating_dist.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

After running the permutation test, I got a p-value of 0.332 which is greater than the alpha level of 0.5, so I fail to reject the null hypothesis. Therefore, the data supports that the `protein` column does not depend on the missingness of `avg_rating`.

This graph shows the empirical distriution of the K-S statistic I got from running the permutation test.

<iframe
  src="assets/protein_avg_rating_perm.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

## Hypothesis Testing ##
I want to explore the following hypotheses: 

**Null Hypothesis:** Main dishes have the same amount of calories than desserts

**Alternative Hypothesis:** Main dishes have more calories than desserts

The test statistic I will be using is 
the difference in median calories betwene main dishes and desserts (`median calories of main dishes - median calories of desserts`).

I will be using an significance level of α = 0.05.

After running my hypothesis test, I got a p-value of 0.0 which is less than the significance level α = 0.05, so I reject the null hypothesis. Therefore, the data suggests recipes that are main dishes have more calories than recipes that are desserts. 

## Framing a Prediction Problem ##
Following our hypothesis test, we found that the number of calories in a recipe could be related to the type of dish it is. Therefore, I would like to create model to **predict the number of calories in a recipe**. Since `calories` is a quantitive variable, I will be using a regression model. 

The model will not use the following features: `total fat`, `sugar`, `sodium`, `protein`, `saturated fat`, and `carbohydrates` because they are calculated at the same time as `calories` and we would not know the nutritional information when predicting. 

I will be using RMSE as the main metric to evaluate my model because they are in the same units as my response variable `calories` and large errors will weigh more heavily than small ones. RMSE will tell how many values my model's predictions are off by on average. A smaller RMSE indicates a better model. I will also measure R<sup>2</sup> which will measure how much variance in `calories` is due to the input variables, however RMSE will be the main metric used. 

## Baseline Model ##
For my baseline model, I chose to use linear regression. The features I chose are: 
|Feature|Type|
|:---|:---|
|`n_ingredients`| Quantitive|
|`n_steps`| Quantitive|
|`minutes`|Quantitive|

My model has 3 quantitive features. The `minutes` feature was encoded with log because it is heavily right skewed and has large values. 

My model recieved a RMSE of `577.0110940419629` and a R<sup>2</sup> of `0.03399369415247078`. This means that my predictions vary by `577.0110940419629` calories on average, and `0.03399369415247078` of the variance in `calories` can be explained by the features. This model is not good because the RMSE is very high and R<sup>2</sup> is super low. 

## Final Model ##
In addition to `n_ingredients`, `n_steps`, and `minutes`, I added `is_main` and `steps_length`. 
- `is_main` is true if the recipe is tagged with *main-dish* and false if the recipe is not tagged with *main-dish*.
- 'steps_length` is the number of words in the steps of the recipe. 

I chose to add `is_main` because the results of my hypothesis test is consistent with main dishes having more calories than desserts. I chose to add `steps_length` because length instructions in a recipe could make the recipe more complex and complex recipes could have more calories. 

The list of features in the model are: 
|Feature|Type|
|:---|:---|
|`n_ingredients`| Quantitive|
|`n_steps`| Quantitive|
|`minutes`|Quantitive|
|`is_main`|Nominal|
|`steps_length`|Quantitive|

The modeling algorithm I chose was `HistGradientBoostingRegressor`. 

I used `GridSearchCV` to select the hyperparameters. It tested every combination of the following values:
| Hyperparameter | Values Tested | Best Value |
|:---|:---|:---|
| `learning_rate` | 0.05, 0.1 | 0.05 |
| `max_depth` | 4, 6, 8, None | 4 |
| `min_samples_leaf` | 10, 25, 50 | 25 |

My final model recieved a RMSE of `575.1744502134565` and a R<sup>2</sup> of `0.04013356167614002`. This is a very small increase from my baseline model because RMSE got smaller and R<sup>2</sup> got bigger which means that our predictions vary by a smaller amount, and more variance in `calories` can be explained by the features we chose. The final model is a very small improvement from the baseline model. 

## Fairness Analysis ##
I decided to do my fairness analysis on the following groups
- Group X: Recipes that have *main-dish* in their `tags`
- Group Y: Recipes that do not have *main-dish* in their `tags`

I will be using RMSE as my evaluation metric. I will be testing the following hypotheses:

**Null Hypothesis:** Our model is fair, the difference in RMSE for main dishes and non maindishes are roughly the same and any difference is due to random chance. 

**Alternative Hypothesis:** Our model is unfair, the difference in RMSE for main dishes and non main dishes are not the same

The test statistic I will use is: difference in RMSE between main dishes and non main dishes (`RMSE of main dishes - RMSE of non main dishes`)

I will be using a significance level of α = 0.05.

After performing the permutation test, I recieved a p-value of 1.0, so I fail to reject the null hypothesis. This correlates with my model being fair. My model runs equally on recipes that are main dishes and recipes that are not main dishes.