# Bike Demand Forecasting

## The question
How accurately can historical and calendar signals predict future daily demand?

A bike operator must anticipate demand when planning resources. We compare a previous-day baseline with a random forest on a chronological holdout. The model assumes weather is known in advance and uses actual lagged counts; it is a one-step setting, not a multi-day forecast.

## Data
Source: https://archive.ics.uci.edu/dataset/275/bike-sharing-dataset

The original dataset is included in `data/`. Consult the source for the dataset description, terms, attribution and limitations. Historical records may not represent current conditions.

## Run the project
1. Create and activate a Python environment.
2. Install dependencies: `pip install -r requirements.txt`
3. Run `jupyter notebook` from this folder and open `analysis.ipynb`.
4. Run all cells in order.

## Methods and interpretation
The notebook documents preparation, analysis and evaluation. Results should be interpreted as observations or model estimates, not proof of causation. Check assumptions and limitations before using them for a real decision.

## Next steps
Review the outputs, document the findings in your own words, add screenshots, and explain the work and choices in an interview.
