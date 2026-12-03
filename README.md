# UAS-2802446503-FashionRental
Enterprise Analytics project using Rent the Runway customer feedback to prioritize catalog reviews.

# Customer Feedback Analytics for Fashion Rental
## Prioritizing Catalog Reviews at Rent the Runway

### Student Information
- Name: Cleo Othman
- Student ID: 2802446503
- Class: LA18
- Course: Enterprise Analytics (ISYS6933003)

### Project Overview
This project analyzes historical Rent the Runway customer feedback
to help a catalog management team prioritize rental occasion–category
combinations for review. It combines descriptive analysis,
low-rating prediction, and a simulation of review prioritization
under limited team capacity.

### Dataset
- Dataset: Rent the Runway, part of the Clothing Fit Dataset
  for Size Recommendation.
- Authors: Rishabh Misra, Mengting Wan, and Julian McAuley.
- Original dataset: 192,544 records.
- Records retained after initial cleaning: 192,264.
- Dataset source: https://cseweb.ucsd.edu/~jmcauley/datasets.html
- License: CC BY 4.0, as listed on the dataset author's Kaggle page.
- License reference: https://www.kaggle.com/datasets/rmisra/clothing-fit-dataset-for-size-recommendation

### Key Questions
1. Descriptive: Which clothing categories have the highest
   proportion of low ratings within each rental occasion?
2. Predictive: Given the rental occasion, clothing category,
   and an item's previous rating history, what is the probability
   that a subsequent customer review will receive a low rating?
3. Prescriptive: Under limited review capacity, which rental
   occasion–category combinations should the catalog team
   prioritize to cover the most low-rating cases?

### Current Progress
- Dataset loaded and profiled.
- Initial cleaning completed and processed data saved.
- Descriptive, predictive, and prescriptive analyses are planned.

A low rating is provisionally defined as a rating of 6 or below.

### Dashboard
[Open the interactive dashboard](https://cleoothman.github.io/uas-2802446503-fashion-rental/dashboard/dashboard.html)

The dashboard includes Overview and Deep Dive pages with interactive
filters, historical feedback patterns, model estimates, and review priorities.

HTML file: [dashboard/dashboard.html](dashboard/dashboard.html)

### Running the Notebook
The notebook currently runs in Google Colab with source data
stored in Google Drive. The notebook, dependencies, and complete
reproduction instructions will be added as the project develops.

### AI Use Disclosure
ChatGPT has been used to help plan the analysis, draft and explain
Python code, and edit project documentation. A detailed disclosure
with example prompts and the student's revisions will be included
in the final report.
