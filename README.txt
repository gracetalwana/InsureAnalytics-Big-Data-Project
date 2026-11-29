# INSUREANALYTICS
### Medical Insurance Cost Prediction, Customer Segmentation and Risk Analysis Using R

![Language](https://img.shields.io/badge/Language-R-blue)
![Project](https://img.shields.io/badge/Project-Big%20Data%20Analytics-green)
![Course](https://img.shields.io/badge/Course-DSC2104-orange)
![University](https://img.shields.io/badge/University-Uganda%20Christian%20University-maroon)

## 1. Project Overview

**INSUREANALYTICS** is a data analytics and machine learning project developed using R as part of the DSC2104 Big Data Analytics (R) & Technologies course at Uganda Christian University.

The project explores medical insurance data to understand how individual characteristics influence annual insurance charges. It applies data analytics and machine learning techniques to identify important cost drivers, discover customer patterns, and develop predictive models that can estimate insurance costs.

Beyond traditional statistical analysis, the project incorporates customer segmentation, text mining, and ensemble learning to provide a broader understanding of medical insurance data.

## 2. Project Objectives

The main objectives are to:

- Clean, validate, and explore the medical insurance dataset.
- Identify relationships between customer characteristics and annual insurance charges.
- Develop regression models to predict medical insurance costs.
- Build classification models to distinguish between high-cost and low-cost policyholders.
- Apply clustering techniques to discover customer segments with similar characteristics.
- Generate and analyse simulated customer intake notes using text mining.
- Extract numerical features from generated text and evaluate their contribution to predictive performance.
- Build and compare bagging and boosting ensemble models against individual predictive models.

## 3. Dataset Description

The project uses the **Medical Insurance Dataset**, which contains information about individuals and their corresponding annual medical insurance charges.

| Variable | Description |
|---|---|
| Age | Age of the individual in years |
| Gender | Gender of the individual |
| BMI | Body Mass Index |
| No of Children | Number of children |
| Smoker | Smoking status (0 or 1) |
| Region | Geographical region |
| Charges | Annual medical insurance charges in USD |

The dataset provides the foundation for exploring the factors associated with variations in insurance costs.

## 4. Project Milestones

The project is organised into five major milestones.

### Milestone 1: Data Cleaning and Exploratory Data Analysis

- Import and inspect the dataset.
- Identify and handle missing or invalid values.
- Transform and validate the data.
- Analyse the relationship between BMI and insurance charges.
- Compare insurance charges between smokers and non-smokers.
- Conduct correlation analysis.
- Visualise important patterns and relationships.

### Milestone 2: Regression and Classification

- Develop simple and multiple linear regression models.
- Apply feature scaling and polynomial transformations.
- Split the dataset into training and testing sets.
- Implement Ridge regression.
- Develop a high-cost versus low-cost classification model.
- Evaluate and compare model performance.

### Milestone 3: Customer Segmentation Using Clustering

- Select and scale appropriate customer attributes.
- Determine the optimal number of clusters.
- Apply clustering techniques such as K-Means.
- Profile customer segments based on age, BMI, smoking status, and insurance charges.
- Visualise and interpret the identified customer segments.

### Milestone 4: Text Mining and Feature Engineering

- Generate simulated customer intake notes from structured dataset attributes.
- Clean and preprocess the generated text.
- Apply text mining techniques.
- Generate word clouds to compare patterns among different customer groups.
- Extract numerical features from the generated notes.
- Evaluate whether text-derived features improve predictive performance.

### Milestone 5: Ensemble Learning

- Develop a bagging ensemble model.
- Develop a boosting ensemble model.
- Evaluate both models using appropriate performance metrics.
- Compare ensemble performance against the best individual model from Milestone 2.
- Identify whether ensemble techniques improve predictive performance.

## 5. Technologies and Tools

The project uses the following technologies and analytical tools:

- **R Programming Language** – Data analysis and machine learning implementation.
- **RStudio** – Development environment.
- **R Markdown** – Reproducible analysis and documentation.
- **Data Visualisation** – Graphical exploration and presentation of findings.
- **Machine Learning** – Regression, classification, clustering, bagging, and boosting.
- **Text Mining** – Text preprocessing, word frequency analysis, and feature extraction.
- **GitHub** – Version control and project documentation.

## 6. Repository Structure

The repository is organised to keep the analysis, datasets, saved models, and documentation easy to locate.

```text
INSUREANALYTICS/
│
├── data/
│   ├── medical insurance dataset.csv
│   ├── [Cleaned dataset].rds
│   ├── [Clustered dataset].rds
│   ├── [Dataset with notes].rds
│   └── [Final dataset].rds
│
├── models/
│   ├── [Regression model].rds
│   ├── [Classification model].rds
│   ├── [Clustering model].rds
│   └── [Ensemble model].rds
│
├── visualisations/
│   └── [Project plots and charts]
│
├── InsureAnalytics.Rmd
├── InsureAnalytics.html
├── Project_Report.pdf
└── README.md
```

*Note: Replace the example filenames with the actual filenames used in your project. Ensure all required `.rds` files are included.*

## 7. Running the Project

To reproduce the analysis:

1. Install R and RStudio.
2. Clone or download this repository.
3. Open the `InsureAnalytics.Rmd` file in RStudio.
4. Ensure the required dataset and saved files are available in their respective folders.
5. Install any R packages required by the notebook.
6. Run the notebook sequentially, following the five project milestones.
7. Knit the R Markdown file to generate the HTML output.

## 8. Expected Outcomes

The project aims to produce:

- A cleaned and validated medical insurance dataset.
- Statistical and visual insights into insurance cost drivers.
- Regression and classification models for insurance cost analysis.
- Customer segments identified through clustering.
- Generated and processed customer intake notes.
- Text-derived features and their predictive performance evaluation.
- Bagging and boosting ensemble models.
- A comparison of predictive model performance across the project milestones.

Actual findings and model performance results will be documented after completing the analysis.

## 9. Academic Information

**Institution:** Uganda Christian University  
**Faculty:** Faculty of Engineering, Design and Technology  
**Department:** Department of Computing and Technology  
**Programme:** Bachelor of Science in Data Science  
**Course Code:** DSC2104  
**Course Name:** Big Data Analytics (R) & Technologies  
**Academic Year:** Year 2  
**Semester:** Semester 1  
**Examination:** Advent 2026

## 10. Project Purpose

INSUREANALYTICS demonstrates how data analytics and machine learning can be applied to medical insurance data to support better understanding of customer risk profiles and insurance cost patterns.

By combining statistical analysis, predictive modelling, customer segmentation, text mining, and ensemble learning, the project provides a structured approach to exploring medical insurance data and evaluating the usefulness of different analytical techniques.

---

**Developed as part of the DSC2104 Big Data Analytics (R) & Technologies project-based examination.**

*Uganda Christian University | Advent 2026*
