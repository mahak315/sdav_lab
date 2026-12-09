## Theory

A probability distribution helps us understand how likely different outcomes of a random experiment are. In this program, I explored three important discrete probability distributions: Binomial, Poisson, and Geometric. These distributions are useful for studying situations where outcomes can be counted.

- **Binomial Distribution:** Used to calculate the probability of getting a specific number of successes in a fixed number of independent trials, where the probability of success remains constant.
- **Poisson Distribution:** Used to find the probability of a certain number of events occurring within a fixed interval, based on an average event rate (\(\lambda\)).
- **Geometric Distribution:** Used to calculate the probability of getting the first success on a particular trial, assuming that each trial is independent and has the same probability of success.

The program uses Python's SciPy library to calculate theoretical probabilities and NumPy to generate random samples. Matplotlib is used to visualize the distributions and understand how their shapes change with different parameters.

## What I Learned

Through this program, I learned how to work with Binomial, Poisson, and Geometric distributions using Python. I calculated statistical measures such as mean, variance, and skewness, and explored PMF and CDF values to understand the probabilities of different outcomes.

I also performed random simulations and compared the simulated mean with the theoretical mean. Using Matplotlib, I plotted the probability distributions and observed how changing parameters affects their shape. This helped me understand how probability distributions can be applied to real-world situations rather than just solving them mathematically.

## Libraries Used

- **NumPy:** For numerical operations, generating random samples, and creating arrays.
- **SciPy:** For calculating probability distributions, statistical measures, PMF, and CDF.
- **Matplotlib:** For plotting and visualizing probability distributions.

## Concepts Implemented

- Binomial Distribution – Mean, variance, second moment, skewness, PMF, and CDF.
- Poisson Distribution – Theoretical and simulated mean for different values of \(\lambda\).
- Geometric Distribution – Mean, PMF, and probability of the first success occurring within or after a given number of trials.
- Random sampling and simulation using NumPy.
- Visualization of probability distributions using bar graphs and line plots.
- Comparison of theoretical and simulated results.

## Visualizations

The program includes the following graphs:

- **Binomial PMF:** A bar graph showing the probability of different numbers of successes, with a reference line indicating the mean.
- **Poisson PMF:** A line graph comparing distributions for \(\lambda = 1, 3, 5,\) and \(10\).
- **Geometric PMF:** A bar graph showing the probability of the first success occurring on different trial numbers.
