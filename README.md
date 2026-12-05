# Predicting Offshore Wind Turbine Power

Machine Learning for Mechanics — M2 Aerodynamics, Sorbonne Université 2026

## Objective

The objective of this project is to predict the power produced by a downstream wind turbine depending on the incoming wind speed and the relative position of two turbines.

The study focuses on steady wake effects using the Jensen/NOJ model implemented in PyWake.

## Physical configuration

We consider two identical V80 wind turbines with a rotor diameter of 80 m, a hub height of 70 m and a rated power of 2 MW.

The model takes three inputs:

- Incoming wind speed (4–20 m/s)
- Streamwise spacing (4–10 rotor diameters)
- Lateral offset (0–2.5 rotor diameters)

The output is the power produced by the downstream turbine.

## Methodology

A dataset of 100,000 cases is generated with PyWake using Latin Hypercube Sampling.

A fully connected neural network is trained using PyTorch and compared with a linear regression model.

We study the influence of the amount of training data on the accuracy of the model using five dataset sizes: 3,000, 6,000, 18,000, 60,000 and 100,000 samples.

The validation and test datasets are generated from different turbine layouts to evaluate the generalization of the model.

The results are analysed through loss curves, prediction errors and the influence of wind speed and turbine position on downstream power.

## Libraries

Python, PyWake, PyTorch, NumPy, Pandas, SciPy, Scikit-learn and Matplotlib.

