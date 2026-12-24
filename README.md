# Telecom Customer Churn Analysis

An exploratory data analysis and machine learning project using telecom customer data. The analysis examines how customer and service characteristics relate to service cancellation, then develops and compares classification models to explore customer churn prediction.

## Project overview

- **Dataset:** Telecom customer dataset provided through the course
- **Tools:** R, tidyverse, ggplot2, tidymodels, R Markdown
- **Analysis:** Exploratory questions supported by grouped summaries and visualisations, followed by classification model development and evaluation

## Questions explored

1. Does monthly charge amount vary between customers who cancel their service and those who do not?
2. How does customer tenure relate to service cancellation?
3. How does cellular service relate to customer cancellation?
4. Does payment method vary between customers who cancel and those who remain?
5. How does senior citizen status relate to service cancellation?

*Note: These are the initial questions based on the project brief and README draft. We should verify them against the actual R Markdown analysis before publishing.*

## Machine learning models

The project develops and compares three classification algorithms:

1. Logistic Regression
2. Random Forest
3. Decision Tree

Model tuning and comparison use the `tidymodels` framework, with ROC AUC as the evaluation metric.

## Repository structure

```text
├── README.md
├── code/
│   └── Telecom_customer_churn_analysis.Rmd
├── report/
│   └── project_report.pdf
└── data/
    └── README.md
```

## How to run

1. Install R and RStudio.
2. Install the required packages:

   ```r
   install.packages(c(
     "tidyverse",
     "tidymodels",
     "ranger",
     "rpart",
     "rpart.plot",
     "rmarkdown"
   ))
   ```

3. Open `code/machine_learning_project_Puneetha_Gumpu.Rmd` in RStudio.
4. Knit the R Markdown file to pdf. The source retrieves the dataset directly from the course-hosted URL.

## Data

The project source reads `telecom_df.rds` from the following course-hosted URL:

https://gmubusinessanalytics.netlify.app/data/telecom_df.rds

The dataset is not included in this repository.

## Important interpretation notes

- The analysis explores associations between customer characteristics and service cancellation. It does not establish causation.
- Grouped totals, such as total monthly charges, can be affected by the number of customers in each group. They should not be interpreted as average customer charges.
- ROC AUC and other model evaluation metrics measure predictive performance; they do not establish that the models would improve retention in a real-world deployment.
- Model comparisons and conclusions should be interpreted in the context of the dataset and evaluation approach used in the project.

## Files

The R Markdown source is in `code/`. Place the rendered pdf report in `report/` as `project_report.pdf` before publishing if you want both the source and rendered report available in the repository.
