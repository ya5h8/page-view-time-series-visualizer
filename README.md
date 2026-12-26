# Page View Time Series Visualizer

freeCodeCamp Data Analysis with Python certification project.

This project uses Pandas to clean the daily freeCodeCamp forum page-view
dataset and Matplotlib and Seaborn to visualize the data from May 2016 through
December 2019.

## Setup and testing

Open this folder in VS Code. Run the following commands in the terminal:

```bash
python -m pip install -r requirements.txt
python main.py
```

The program creates:

- `line_plot.png`: daily page views over time
- `bar_plot.png`: average daily page views by month and year
- `box_plot.png`: year-wise and month-wise distributions

The original data has been kept unchanged. The DataFrame is filtered in memory
to remove values below the 2.5th and above the 97.5th percentiles. Each plotting
function uses a copy of the cleaned DataFrame.

The original freeCodeCamp unit tests in `test_module.py` are unchanged.
Dependencies have been updated to support newer Python versions.

## Submission

Create a public GitHub repository, push this project, and submit its repository
URL in freeCodeCamp's Solution Link field.

## Starter project

Original dataset, test module, entry point and reference figures:
https://github.com/freeCodeCamp/boilerplate-page-view-time-series-visualizer
