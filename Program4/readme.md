# Program 4 – Curve Fitting by Method of Least Squares

## Theory

The Method of Least Squares is used to find the best-fitting curve for a given set of data points by minimizing the sum of the squares of the differences between actual and predicted values.

In this program, four types of curve fitting are performed:

1. **Linear Curve Fitting:** Fits a straight-line equation of the form \(y = mx + c\) using the normal equations.
2. **Quadratic Curve Fitting:** Fits a second-degree polynomial using `numpy.polyfit()`.
3. **Exponential Curve Fitting:** Fits an exponential equation by applying logarithmic transformation to the data.
4. **Power Curve Fitting:** Fits a power equation by taking logarithms of both the x and y values.

The goodness of fit is evaluated using the R² (coefficient of determination) value. A higher R² value indicates that the fitted curve explains the data more effectively.

## What I Learned

- How to apply the Method of Least Squares for fitting different types of curves.
- How to calculate the coefficients of linear and polynomial equations.
- How logarithmic transformations help in fitting exponential and power curves.
- How to calculate and interpret the R² value to evaluate a curve's accuracy.
- How to visualize original data points and fitted curves using Matplotlib.
- How residuals help in understanding the difference between actual and predicted values.

## Prompts Used

No AI prompts were recorded in the notebook for this program.
