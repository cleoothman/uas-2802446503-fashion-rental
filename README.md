# Customer Feedback Analytics for Fashion Rental
## Prioritizing Catalog Reviews at Rent the Runway

### Student Information
- Name: Cleo Othman
- Student ID: 2802446503
- Class: LA18
- Course: Enterprise Analytics (ISYS6933003)

## Project Overview
This project analyzes historical Rent the Runway customer feedback
to help a catalog management team prioritize rental occasion–category
combinations for review. It combines descriptive analysis,
low-rating prediction, and a simulation of review prioritization
under limited team capacity.

## Dataset
- Dataset: Rent the Runway, part of the Clothing Fit Dataset
  for Size Recommendation.
- Authors: Rishabh Misra, Mengting Wan, and Julian McAuley.
- Original dataset: 192,544 records.
- Records retained after initial cleaning: 192,264.
- Dataset source: https://cseweb.ucsd.edu/~jmcauley/datasets.html
- License: CC BY 4.0, as listed on the dataset author's Kaggle page.
- License reference: https://www.kaggle.com/datasets/rmisra/clothing-fit-dataset-for-size-recommendation

### Dataset Access
The repository includes 100 original records in
`data/raw/rent_the_runway_sample.json` for inspection only.

All analyses use the complete dataset of 192,544 records.

Download the full dataset:
https://mcauleylab.ucsd.edu/public_datasets/data/renttherunway/renttherunway_final_data.json.gz

The notebook downloads the full dataset automatically if it is absent.
Alternatively, place the downloaded file in `data/raw/`.

## Key Questions
1. Descriptive: Which clothing categories have the highest
   proportion of low ratings within each rental occasion?
2. Predictive: Given the rental occasion and clothing category,
   what is the probability that a customer review will receive
   a low rating?
3. Prescriptive: Under limited review capacity, which rental
   occasion–category combinations should the catalog team
   prioritize to cover the most low-rating cases?

## Current Progress
- Dataset profiled and cleaned; 192,264 records retained.
- Descriptive analysis completed with segment comparisons and annual trends.
- Logistic regression evaluated against a dummy baseline.
- Review-priority simulation completed under a five-group capacity.
- Interactive dashboard published through GitHub Pages.
- Final report and presentation preparation remain in progress.

A low rating is defined as a rating of 6 or below.

## Dashboard
[Open the interactive dashboard](https://cleoothman.github.io/uas-2802446503-fashion-rental/dashboard/dashboard.html)

The dashboard includes Overview and Deep Dive pages with interactive
filters, historical feedback patterns, model estimates, and review priorities.

HTML file: [dashboard/dashboard.html](dashboard/dashboard.html)

## Running the Notebook
### Google Colab

1. Open `notebook/2802446503_analysis.ipynb` in Google Colab.
2. Restart the session, then select Run all.
3. The setup cell obtains the public repository files.
4. If the complete raw dataset is absent, the ingestion cell downloads
   it from the research source.
5. Run through Step 5 to generate `dashboard/dashboard.html`.

No personal Google Drive path is required. Internet access is needed
to obtain the repository and dataset. Colab session files are temporary;
save the notebook and download generated files before ending the session.

### Local Python / Jupyter

1. Clone or download the complete repository.
2. Install the dependencies:

   python -m pip install -r requirements.txt

3. Open `notebook/2802446503_analysis.ipynb`.
4. Restart the kernel and run all cells.

Processed outputs are saved in `data/processed/`, the pipeline diagram
in `pipeline/`, and the standalone dashboard in `dashboard/`.

### AI Use Disclosure
ChatGPT has been used to help plan the analysis, draft and explain
Python code, and edit project documentation. A detailed disclosure
with example prompts and the student's revisions will be included
in the final report.
