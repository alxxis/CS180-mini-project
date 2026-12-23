Submission by Ardi Sevilla and Alexis Geronimo from CS 180 THW

**Instructions for running the program**
Strictly speaking, all that you need to do to run the program and generate results
is to open FAVARpipeline.ipynb and press "Run All". The plots of the CPI and inflation forecasts are
the output of the ninth code block.

If you want to view month-on-month inflation, you can adjust the PERIODS variable in the Global Variables
section. Setting it to 1 will show month-on-month inflation, while leaving it at 12 will show the year-on-year inflation.

You may also remove or add features from being considered in the analysis in the Feature Selection code block.
Note that adding certain features may cause the dataset to be too small. Our code drops all rows where at least one feature has a null value.


**List of required libraries**
- pandas
- scikit-learn
- numPy
- statsmodels
- matplotlib