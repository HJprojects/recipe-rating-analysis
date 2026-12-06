---
layout: default
title: Is Good Food Worth the Wait?
---

# Is Good Food Worth the Wait?

### Exploring Recipe Ratings and Cooking Time

**Hayley Jung | UC San Diego | DSC 80**

---

## Introduction

I chose the Recipes and Ratings dataset because I enjoy cooking,
reading recipe books, and trying new restaurants. I am interested
in understanding what makes people give higher ratings to recipes.

**Research Question: Do recipes that take longer to prepare receive higher ratings?**

Cooking time is an important factor when choosing a recipe.
Understanding its relationship with ratings may help people
decide whether spending more time cooking is worthwhile.

The original datasets contain 83,782 recipes and 731,927 interactions.

The following columns are relevant to my analysis:

| Column | Description |
|---|---|
| id | Unique recipe ID |
| recipe_id | Recipe ID in the interactions dataset |
| minutes | Time required to prepare a recipe |
| n_steps | Number of steps in a recipe |
| n_ingredients | Number of ingredients |
| nutrition | Nutritional information |
| rating | Individual user rating |
| avg_rating | Average rating of each recipe |

---

## Data Cleaning and Exploratory Data Analysis

### Data Cleaning

I performed a left merge between the recipes and interactions
datasets using the recipe ID. I replaced ratings of 0 with NaN
because they represent missing ratings.

I then calculated the average rating for each recipe and added
it to the recipes dataset.

After cleaning, there were 83,782 recipes, including 2,609
recipes with missing average ratings.

The mean rating was approximately 4.63, and the median
cooking time was 35 minutes.

### Cleaned DataFrame

The following table shows the first five rows of the cleaned
dataset with the columns most relevant to my analysis.

| id | minutes | n_steps | n_ingredients | avg_rating |
|---:|---:|---:|---:|---:|
| 333281 | 40 | 10 | 9 | 4.0 |
| 453467 | 45 | 12 | 11 | 5.0 |
| 306168 | 40 | 6 | 9 | 5.0 |
| 286009 | 120 | 7 | 7 | 5.0 |
| 475785 | 90 | 17 | 13 | 5.0 |

Each row represents a unique recipe, and avg_rating
represents the average of its non-missing user ratings.

### Univariate Analysis

<iframe src="assets/rating_distribution.html" width="100%" height="450" frameborder="0"></iframe>

The distribution of average ratings is concentrated near 5,
showing that most recipes receive high ratings.

<iframe src="assets/cooking_time_distribution.html" width="100%" height="450" frameborder="0"></iframe>

The cooking time distribution is right-skewed. Most recipes
take relatively little time to prepare.

Because cooking time contains extreme values, I limited this
visualization to recipes with cooking times between 1 and
180 minutes.

### Bivariate Analysis

<iframe src="assets/time_vs_rating.html" width="100%" height="450" frameborder="0"></iframe>

There does not appear to be a strong positive relationship
between cooking time and average ratings.

<iframe src="assets/rating_by_time.html" width="100%" height="450" frameborder="0"></iframe>

Both cooking time groups have a median rating of 5.
Their rating distributions appear similar.

### Interesting Aggregates

| Cooking Time | Mean Rating | Median Rating | Rated Recipes | Mean Steps |
|---|---:|---:|---:|---:|
| 30 minutes or less | 4.645 | 5.0 | 36,419 | 7.642 |
| More than 30 minutes | 4.610 | 5.0 | 44,754 | 12.083 |

Recipes with shorter cooking times have slightly higher
average ratings. Longer recipes also have more steps on average.

I also compared average ratings based on cooking time and
the number of ingredients.

| Cooking Time | 10 or Fewer Ingredients | More Than 10 Ingredients |
|---|---:|---:|
| 30 minutes or less | 4.645 | 4.645 |
| More than 30 minutes | 4.601 | 4.620 |

The number of ingredients does not appear to make a large
difference in average ratings.

---

## Assessment of Missingness

### NMAR Analysis

The missingness of avg_rating could be NMAR
(Not Missing At Random).

Users who are disappointed with a recipe might choose not
to leave a rating. In this case, missingness could depend
on the unobserved rating itself.

Additional information about user satisfaction or why users
choose not to leave ratings might help explain the missingness
and make it MAR.

### Missingness and Number of Steps

**Null Hypothesis:** The missingness of avg_rating does not
depend on the number of steps.

**Alternative Hypothesis:** The missingness of avg_rating
depends on the number of steps.

**Test Statistic:** Absolute difference in mean number of
steps between recipes with and without missing ratings.

**Significance Level:** 0.05

<iframe src="assets/missingness_steps.html" width="100%" height="450" frameborder="0"></iframe>

After 1,000 permutations, the observed statistic was 1.493,
and the simulated p-value was 0.0.

I reject the null hypothesis because the p-value is less
than 0.05. There is evidence that the missingness of
avg_rating depends on the number of steps.

### Missingness and Sodium

**Null Hypothesis:** The missingness of avg_rating does not
depend on sodium content.

**Alternative Hypothesis:** The missingness of avg_rating
depends on sodium content.

**Test Statistic:** Absolute difference in mean sodium content.

**Significance Level:** 0.05

<iframe src="assets/missingness_sodium.html" width="100%" height="450" frameborder="0"></iframe>

The observed statistic was approximately 0.350, and the
p-value was 0.879.

Since the p-value is greater than 0.05, I fail to reject
the null hypothesis. There is not enough evidence that
the missingness of avg_rating depends on sodium content.

---

## Hypothesis Testing

I performed a permutation test to determine whether recipes
with longer cooking times receive higher ratings.

**Null Hypothesis:** Recipes that take 30 minutes or less
and recipes that take longer have the same average rating.

**Alternative Hypothesis:** Recipes that take longer than
30 minutes have higher average ratings.

**Test Statistic:** Difference in mean ratings
(longer recipes minus shorter recipes).

**Significance Level:** 0.05

**Number of Permutations:** 1,000

<iframe src="assets/hypothesis_test.html" width="100%" height="450" frameborder="0"></iframe>

| Result | Value |
|---|---:|
| Observed Difference | -0.035 |
| P-value | 1.0 |

Since the p-value is greater than 0.05, I fail to reject
the null hypothesis.

There is not enough evidence that recipes taking longer
than 30 minutes receive higher ratings.

Although shorter recipes had slightly higher ratings in
this dataset, this does not establish a causal relationship.

---

## Framing a Prediction Problem

My prediction problem is to predict the average rating of
a recipe based on its characteristics.

This is a regression problem because average rating is a
continuous numerical variable.

**Response Variable:** avg_rating

**Evaluation Metric:** Root Mean Squared Error (RMSE)

I chose RMSE because it measures prediction errors in the
same units as ratings and penalizes larger errors more heavily.

At the time of prediction, cooking time, number of steps,
number of ingredients, and nutritional information would
already be available.

I excluded user ratings and reviews from the features to
avoid data leakage.

---

## Baseline Model

For my baseline model, I used Linear Regression with two
quantitative features:

- minutes
- n_steps

There are two quantitative features, zero ordinal features,
and zero nominal features.

I used an sklearn Pipeline and an 80/20 train-test split.

| Metric | RMSE |
|---|---:|
| Training RMSE | 0.642 |
| Testing RMSE | 0.636 |

The baseline model achieved a test RMSE of 0.636.

I do not think this model is particularly strong because
it only uses cooking time and the number of steps.
Other recipe characteristics may help improve its performance.

---

## Final Model

### Feature Engineering

I added six features to improve the baseline model.

| Feature | Reason for Including It |
|---|---|
| n_ingredients | May represent recipe complexity |
| calories | May influence food preferences |
| sugar | May affect taste |
| sodium | May influence flavor |
| protein | May reflect nutritional value |
| minutes_per_step | May represent the time required for each step |

These features provide additional information about recipe
complexity, taste, and nutritional value.

### Model Selection

I selected Random Forest Regression because it can capture
nonlinear relationships between features and average ratings.

I used GridSearchCV with 3-fold cross-validation and RMSE
as the evaluation metric.

The following hyperparameters were tested:

| Hyperparameter | Values Tested | Best Value |
|---|---|---:|
| n_estimators | 50, 100 | 100 |
| max_depth | 5, 10, 15 | 5 |
| min_samples_leaf | 5, 10 | 10 |

### Model Performance

| Model | Training RMSE | Testing RMSE |
|---|---:|---:|
| Linear Regression | 0.642 | 0.636 |
| Random Forest | 0.639 | 0.635 |

<iframe src="assets/model_comparison.html" width="100%" height="450" frameborder="0"></iframe>

The final model performed slightly better than the baseline
model, although the improvement was small.

<iframe src="assets/feature_importance.html" width="100%" height="450" frameborder="0"></iframe>

Recipe characteristics alone may not be enough to accurately
predict average ratings. Personal preferences and cooking
experience may also influence how users rate recipes.

---

## Fairness Analysis

I examined whether the final model performs worse on recipes
with longer cooking times.

**Group A:** Recipes taking 30 minutes or less.

**Group B:** Recipes taking more than 30 minutes.

**Evaluation Metric:** RMSE

**Null Hypothesis:** The model is fair with respect to cooking
time, and its prediction errors are comparable between groups.

**Alternative Hypothesis:** The model performs worse on
recipes taking more than 30 minutes.

**Test Statistic:** Group B RMSE minus Group A RMSE.

**Significance Level:** 0.05

| Group | RMSE |
|---|---:|
| Group A | 0.604 |
| Group B | 0.659 |
| Observed Difference | 0.055 |

<iframe src="assets/fairness_test.html" width="100%" height="450" frameborder="0"></iframe>

After 1,000 permutations, the simulated p-value was 0.0.

Since the p-value is less than 0.05, I reject the null
hypothesis.

There is evidence that the final model performs worse on
recipes with longer cooking times.

Longer recipes may have more complex characteristics that
are not fully captured by the features in my model.

---

## Conclusion

This project explored the relationship between cooking time
and recipe ratings.

The hypothesis test did not provide evidence that longer
recipes receive higher ratings.

Although the Random Forest model slightly improved prediction
performance, predicting recipe ratings remains challenging.

Overall, spending more time cooking does not necessarily
mean that a recipe will receive a higher rating.

---

*Hayley Jung | UC San Diego | DSC 80 | Fall 2026*
