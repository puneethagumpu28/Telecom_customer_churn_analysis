# Telecom Customer Churn Prediction

Exploratory analysis and classification models in R for predicting which telecom customers cancel their service.

## What it covers

- Cancellation patterns by tenure, monthly charges, cellular service, payment method and senior citizen status
- A preprocessing recipe (Yeo-Johnson, normalisation, dummy encoding)
- Logistic regression, random forest and decision tree, compared by 5-fold cross-validated ROC AUC
- Test-set evaluation of the selected model against a no-cancellation baseline

## Tools

R, tidyverse, tidymodels, ranger, rpart, vip, rpart.plot

## Run it

```r
install.packages(c("tidyverse", "tidymodels", "ranger", "rpart", "vip", "rpart.plot", "rmarkdown"))
rmarkdown::render("telecom_churn_analysis.Rmd")
```

The data is downloaded from a course-hosted URL and is not included here. [View the rendered results](telecom_churn_analysis.md) after knitting.
