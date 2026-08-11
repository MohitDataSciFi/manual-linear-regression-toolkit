# manual-linear-regression-toolkit

A from-scratch linear regression implementation with numpy, featuring manual gradient descent, OLS closed-form solution, and visualization tools for educational and practical use.

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)

## Overview

This project provides a transparent, from-scratch implementation of linear regression using only numpy for core computations. It includes both manual gradient descent and ordinary least squares (OLS) closed-form solution, allowing users to compare and understand the underlying mathematics. The toolkit is designed for educational purposes, with extensive visualization capabilities to illustrate model fitting and convergence behavior, while remaining practical enough for real-world regression tasks.

## Tech Stack

- **numpy** — Core numerical computations and linear algebra operations
- **matplotlib** — Visualization of regression lines, cost convergence, and data distributions
- **scikit-learn** — For benchmarking against established implementations and dataset utilities
- **statsmodels** — For statistical inference and comparison with traditional regression outputs

## Multi-Phase Roadmap

### Phase 1: Core Implementation and Visualization
Build a complete linear regression package from scratch: implement the `LinearRegression` class with `fit` (gradient descent and OLS closed-form), `predict`, `score` (R²), and cost history; add data generation and plotting utilities; create a demo script that loads a sample dataset, fits the model, and visualizes the regression line and cost convergence.

## Getting Started

### Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/manual-linear-regression-toolkit.git
cd manual-linear-regression-toolkit

# Install dependencies
pip install numpy matplotlib scikit-learn statsmodels
```

### Usage

```python
# Example: Fit a linear regression model
from linear_regression import LinearRegression
from data_utils import generate_data, plot_results

# Generate sample data
X, y = generate_data(n_samples=100, noise=0.1)

# Initialize and fit model
model = LinearRegression(method='gradient_descent', learning_rate=0.01, n_iterations=1000)
model.fit(X, y)

# Make predictions
predictions = model.predict(X)

# Evaluate performance
r2_score = model.score(X, y)
print(f"R² Score: {r2_score:.4f}")

# Visualize results
plot_results(X, y, model)
```

### Running the Demo

```bash
python demo.py
```

This will load a sample dataset, fit the model using both gradient descent and OLS, and display visualizations of the regression line and cost convergence curves.

## Contributing

Contributions are welcome! If you'd like to contribute to this project, please follow these steps:

1. Fork the repository
2. Create a new branch (`git checkout -b feature/improvement`)
3. Make your changes and commit them (`git commit -am 'Add new feature'`)
4. Push to the branch (`git push origin feature/improvement`)
5. Open a Pull Request

Please ensure your code follows the existing style, includes appropriate tests, and updates documentation as needed.

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.