# Linear Regression from Scratch with NumPy

A simple linear regression built using only NumPy and linear algebra
(the normal equations), without scikit-learn.

## The problem
Given points (t, b), find the line `y = C + D·t` that fits them best
(smallest squared error).

## Method
1. Build the matrix `A` with a column of ones and a column of `t`.
2. Solve the normal equations: `AᵀA x̂ = Aᵀb`.
3. The solution `x̂ = [C, D]` gives the line.

## Tests
**1. A small example with a known answer.**
For the points (0, 1), (1, 2), (2, 2), the function returns
`C = 7/6 ≈ 1.1667` and `D = 1/2`, which matches the hand-calculated result.

**2. Generated data with a known line.**
I generated data from `y = 3 + 2t` plus random noise and checked that
the function recovers it:

| Noise (std) | C (true: 3) | D (true: 2) |
|---|---|---|
| 1 | ≈2.55 | ≈2.02 |
| 0.01 | ≈3.00 | ≈2.00 |

With less noise, the result gets closer to the true line.

# Plot1
![Fitted line over noisy data](plot1.png)
# Plot2
![Fitted line over noisy data](plot2.png)

## How to run
Open `linear_regression_from_scratch.ipynb` in Google Colab
(use the "Open in Colab" button) and run all cells.

## What I learned
I learned how a simple model can learn a pattern from data. Given
points, it finds the line that fits them best, and then uses that line
to predict new values. By comparing the predictions with the real
values, I can measure the error and check that the model works.

I also learned that bugs can be silent: a wrong line of code gave a
wrong plot with no error message, so I check results visually and with
data whose answer I already know.

## Next steps
- Try it on real data with pandas
- Compare with `np.linalg.lstsq` and `np.polyfit`
