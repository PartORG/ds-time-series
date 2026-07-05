# ds-time-series

Analyze and visualize time series data using Jupyter Notebooks, with a focus on stock prices and temperature trends. This project provides hands-on experience with essential libraries like pandas, matplotlib, and scikit-learn.

## Table of Contents
1. [Features](#features)
2. [How It Works](#how-it-works)
3. [Technology Stack](#technology-stack)
4. [Requirements](#requirements)
5. [Installation](#installation)
6. [Configuration](#configuration)
7. [Quick Start](#quick-start)
8. [Usage](#usage)
9. [Project Structure](#project-structure)
10. [Development](#development)
11. [Testing](#testing)
12. [Limitations](#limitations)
13. [License](#license)

## Features
### Time Series Analysis and Visualization
- **EDA with Time Series**: Explore time series data using exploratory data analysis techniques.
- **Stock Price Analysis**: Analyze stock prices over time, including trends and anomalies.
- **Moving Average Animation**: Visualize moving average calculations with interactive animations.
- **Time Series Decomposition**: Break down time series into trend, seasonal, and residual components.

## How It Works
This project uses Jupyter Notebooks to guide you through the analysis of time series data. Each notebook focuses on a specific aspect of time series analysis, from basic EDA to advanced decomposition techniques.

## Technology Stack

| Technology | Purpose |
|------------|---------|
| **Jupyter Notebook** | Interactive environment for data analysis and visualization. |
| **Matplotlib** | For creating static, animated, and interactive visualizations in Python. |
| **Pandas** | Data manipulation and analysis library. |
| **NumPy** | Fundamental package for scientific computing with Python. |
| **Seaborn** | Statistical data visualization library based on matplotlib. |
| **Statsmodels** | Provides classes and functions for the estimation of many different statistical models, as well as for conducting statistical tests, and statistical data exploration. |
| **Scikit-learn** | Simple and efficient tools for predictive data analysis. |
| **Altair** | Declarative statistical visualization library. |
| **pmdarima** | Python wrapper around ARIMA modeling with auto-selection of parameters.

## Requirements
- Python 3.11.3
- Jupyter Notebook
- ffmpeg (for video generation)

## Installation
### macOS
```bash
make setup
source .venv/bin/activate
```

### WindowsOS
For PowerShell CLI:
```PowerShell
pyenv local 3.11.3
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install --upgrade pip
pip install -r requirements.txt
```

For Git-bash CLI:
```BASH
pyenv local 3.11.3
python -m venv .venv
source .venv/Scripts/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## Configuration
No specific configuration files are required.

## Quick Start
1. Fork the repository.
2. Clone your fork to your local machine.
3. Run `make setup` to set up the environment.
4. Activate the virtual environment and start Jupyter Notebook:
   ```bash
   source .venv/bin/activate
   jupyter notebook
   ```

## Usage
Open each Jupyter Notebook in sequence to follow along with the time series analysis tasks.

## Project Structure
```
ds-time-series/
├── .github/workflows/
│   ├── REGX_test_import_libraries.sh
│   ├── add_issue_to_done.yml
│   ├── add_issue_todo.yml
│   ├── add_pr_in_progress.yml
│   ├── add_pr_to_done.yml
│   ├── discord-webhook-notify.yml
│   ├── replacement.yml
│   └── workflow-05.yml
├── .gitignore
├── 01_Intro_EDA_Time_Series.ipynb
├── 02_Time_Series_Stock_Price.ipynb
├── 03_Time_Series_Moving_Average.ipynb
├── 04_Time_Series_Decompose_Smoothing.ipynb
├── Makefile
├── README.md
├── data.zip
├── requirements.txt
└── visualisations/
    ├── Basel_Temp_MA_Smoothing.png
    ├── Basel_Temp_TSA_decomp.png
    ├── Basel_Temp_daily.png
    ├── Basel_Temp_hourly.png
    ├── Basel_Temp_polar.png
    ├── Basel_Yearly_Temperature.png
    ├── MA_exp.mp4
    ├── MA_exp_outlier.mp4
    ├── MA_exp_outlier_large.mp4
    └── MA_exp_outlier_small.mp4
```

## Development
This project is open-source and contributions are welcome. Please follow the guidelines in the [CONTRIBUTING.md](https://github.com/PartORG/ds-time-series/blob/main/CONTRIBUTING.md) file.

## Testing
No tests are currently available for this project.

## Limitations
- The project assumes a basic understanding of Python and time series analysis.
- Video generation requires ffmpeg to be installed on your system.

## License
This project is licensed under the MIT License. See the [LICENSE](https://github.com/PartORG/ds-time-series/blob/main/LICENSE) file for details.