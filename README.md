# gradient-descent-from-scratch
Implementation of gradient descent and linear regression from scratch in Python
# Gradient Descent from Scratch

A small educational project where I implemented gradient descent
and linear regression from scratch using Python and NumPy.

## What is implemented

- Gradient descent for a simple mathematical function
- Mean Squared Error (MSE)
- Linear regression: `y = wx + b`
- Manual calculation of gradients
- Training loop
- Visualization of the training process
- Experiment with different learning rates
- Linear regression on noisy data
- Prediction for a new value of `x`

## Experiments

I compared different learning rates:

- `0.001` — slow but stable learning
- `0.01` — faster convergence
- `0.1` — the algorithm diverges because the step is too large

I also tested the model on noisy data. The trained model obtained:

`w ≈ 1.97`

`b ≈ 1.09`

`MSE ≈ 0.11`

## Technologies

- Python
- NumPy
- Matplotlib
- Jupyter Notebook
