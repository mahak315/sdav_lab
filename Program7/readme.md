# Program 7 – Student's t-Test and Chi-Square Test

## Aim
To perform Student's t-tests for small sample data and Chi-Square tests for goodness of fit and independence using Python.

## Theory

**1. Student's t-Test**

Student's t-test is a statistical method used to determine whether there is a significant difference between the means of sample data. It is mainly used when the sample size is small and the population standard deviation is unknown.

The three types of t-tests used in this program are:

- **One-Sample t-Test:** Compares the mean of a single sample with a given population mean.
- **Two-Sample t-Test:** Compares the means of two independent groups to determine whether they are significantly different.
- **Paired t-Test:** Compares two related sets of observations, such as measurements taken before and after a treatment.

**2. Chi-Square Test**

The Chi-Square test is a statistical method used to compare observed frequencies with expected frequencies. It helps determine whether the difference between them is statistically significant.

The two types used in this program are:

- **Chi-Square Goodness of Fit Test:** Determines whether observed data follows an expected distribution. It is used here to check whether a dice is fair.
- **Chi-Square Test of Independence:** Determines whether two categorical variables are related or independent. It is used here to examine the relationship between vaccination and infection.

**3. Hypothesis Testing**

Hypothesis testing is used to make decisions based on sample data. The null hypothesis (H₀) represents the assumption that there is no significant difference or association.

The p-value is compared with the significance level (α), which is 0.05 in this program:
- If p-value is less than 0.05, the null hypothesis is rejected.
- If p-value is greater than or equal to 0.05, the null hypothesis is not rejected.

## Lab Program Explanation

The program performs different statistical tests using sample datasets and displays their test statistics and p-values.

1. **Initialization:** NumPy, Matplotlib, SciPy and Pandas are imported. A random seed is set, and a function named `show_result()` is defined to display the test statistic, p-value and hypothesis decision.

2. **One-Sample t-Test:** A set of 12 student scores is created. The `ttest_1samp()` function compares the sample mean with a population mean of 70. The test statistic, p-value, degrees of freedom, sample mean and standard deviation are calculated.

3. **Two-Sample t-Test:** Two independent groups of scores are created. The `ttest_ind()` function compares their means to determine whether a significant difference exists between the groups.

4. **Paired t-Test:** Before-and-after blood pressure measurements are considered for 10 individuals. The `ttest_rel()` function compares the related observations to identify whether there is a significant change after the treatment.

5. **Chi-Square Goodness of Fit:** Observed dice-roll frequencies are compared with expected frequencies for a fair dice using the `chisquare()` function. The p-value and critical value are calculated to determine whether the dice follows a uniform distribution.

6. **Chi-Square Test of Independence:** A contingency table representing vaccination and infection data is created. The `chi2_contingency()` function is used to check whether the two variables are associated. Cramer's V is also calculated to measure the strength of association.

7. **Visualization:** Graphs are generated to compare the t-distribution with the normal distribution, display before-and-after blood pressure measurements, and compare observed and expected dice frequencies.

## Output and Result

The following results were obtained:

- **One-Sample t-Test:** Test statistic = 2.1009, p-value = 0.0595. The null hypothesis is not rejected.
- **Two-Sample t-Test:** Test statistic = 2.8649, p-value = 0.0103. The null hypothesis is rejected.
- **Paired t-Test:** Test statistic = -22.5780, p-value = 0.0000. The null hypothesis is rejected. The mean difference is -7.1000.
- **Chi-Square Goodness of Fit:** Chi-square statistic = 5.1600, p-value = 0.3967. The null hypothesis is not rejected.
- **Critical Value:** 11.0705 for 5 degrees of freedom at a 0.05 significance level.
- **Chi-Square Test of Independence:** Chi-square statistic = 20.2800, p-value = 0.0000. The null hypothesis is rejected.
- **Cramer's V:** 0.2252.

Thus, Student's t-tests and Chi-Square tests were successfully performed, and their results were analysed using hypothesis testing and graphical visualization.
