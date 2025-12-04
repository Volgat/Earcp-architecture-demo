🎯 When to Use EARCP
In this notebook, we demonstrated EARCP on the Titanic dataset, which is a classic static classification problem. The data does not change over time.

It's important to understand that EARCP's true specialty is online learning with dynamic data.

EARCP is designed to excel in scenarios where:

Data patterns change over time (concept drift), such as in financial market prediction or user behavior analysis.
You need a model that continuously adapts to new information without being fully retrained.
You want to combine the strengths of multiple expert models while ensuring they remain robust and don't overfit to recent noise.
Despite not being its ideal environment, the results show that EARCP still achieved top-tier performance on this static task. This demonstrates its robustness and general-purpose applicability.

For your own projects, we strongly encourage you to try EARCP, especially if you are working with time-series data, streaming data, or any problem where the world is constantly evolving.

Happy modeling! 🚀

# 🚀 How to Use EARCP in Your Projects

Congratulations! You've seen how EARCP works. Now, here's how you can start using it in your own projects.

## 📦 Installation

You can install EARCP in two ways.
    
You can install EARCP in two ways. The first method is currently recommended as it installs the latest version directly from the source code.

### Method 1: Install from GitHub (Recommended)

This is the best way to get the latest stable version directly from the development repository.

```bash
pip install git+https://github.com/Volgat/earcp.git@earcp-lib

### Method 2: Install from PyPI (Easiest)  

https://pypi.org/search/?q=earcp    

This is the simplest way to install EARCP directly from the Python Package Index (PyPI).

```bash
pip install earcp



Hyperparameter Tuning
# For high-noise scenarios
earcp_robust = EARCP(
    experts=experts,
    beta=0.6,        # More coherence
    alpha_P=0.95,    # More smoothing
    alpha_C=0.90,
    eta_s=3.0        # Less sensitive
)

# For stable environments
earcp_aggressive = EARCP(
    experts=experts,
    beta=0.8,        # More performance
    alpha_P=0.85,    # Less smoothing
    alpha_C=0.80,
    eta_s=7.0        # More sensitive
)
Time Series / Online Learning
# Use partial_fit for streaming data
for X_batch, y_batch in data_stream:
    earcp.partial_fit(X_batch, y_batch)
    predictions = earcp.predict(X_new)

🎯 When to Use EARCP
Perfect For ✅
Diverse Expert Models - You have 3+ models with different strengths
Non-Stationary Data - Distribution changes over time
High-Stakes Predictions - Need robust, stable outputs
Time Series - Sequential prediction tasks
Ensemble Competitions - Combining multiple submissions
Also Works Well ✅
Classification (binary, multi-class)
Regression
Probability calibration
Model selection / AutoML
May Not Be Ideal ❌
Only 1-2 models available (use stacking)
Extremely large ensembles (>50 models)
Real-time inference with <1ms latency
Models already perfectly calibrated

# 1. Install
pip install git+https://github.com/Volgat/earcp.git@earcp-lib # by github
pip install earcp #by pypi

# 2. Define your experts
from earcp import EARCP

experts = [
    your_model_1,
    your_model_2,
    your_model_3
]

# 3. Train and predict
earcp = EARCP(experts=experts, beta=0.7)
earcp.fit(X_train, y_train)
predictions = earcp.predict(X_test)

GitHub Repository: https://github.com/Volgat/earcp
