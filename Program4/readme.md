# Program 4 – Curve Fitting by Method of Least Squares

## Aim
To fit linear, quadratic, exponential, and power curves to datasets using the **Method of Least Squares** and evaluate how well each curve fits the data using the coefficient of determination (R²).

## Description
This program demonstrates different curve-fitting techniques using Python. It generates sample datasets with some random noise, fits the appropriate mathematical curve to each dataset, and compares the original data with the fitted curves.

The program covers four types of curve fitting:

1. **Linear Curve Fitting:** Fits a straight line using the least-squares normal equations.
2. **Quadratic Curve Fitting:** Fits a second-degree polynomial using `numpy.polyfit()`.
3. **Exponential Curve Fitting:** Uses logarithmic transformation to convert the exponential equation into a linear form before fitting.
4. **Power Curve Fitting:** Uses logarithmic transformation of both variables to estimate the parameters of a power equation.

The R² value is calculated for every fitted curve to measure how well it represents the given data.

## Libraries Used
- NumPy
- Matplotlib

## Visualizations
The program displays a 2×2 subplot containing the original data points and their fitted curves for all four methods. It also shows residual lines for the linear fit.

## Output
- Fitted equations for linear, quadratic, exponential, and power curves.
- R² values for each curve.
- A combined visualization comparing the original datasets with their fitted curves.

## How to Run
1. Open `Lab_Pgm_4(1).ipynb` in Jupyter Notebook or Google Colab.
2. Run the cells in sequence.
3. View the calculated equations, R² values, and plots.

## File
[Lab_Pgm_4(1).ipynb](./Lab_Pgm_4(1).ipynb)
