# ds-time-series

Analyze and forecast time series data using Jupyter Notebooks, with a focus on stock prices and moving averages. This project is designed for data scientists and analysts looking to gain hands-on experience with time series analysis techniques.

## Table of Contents
- [Features](#features)
- [How It Works](#how-it-works)
- [Technology Stack](#technology-stack)
- [Requirements](#requirements)
- [Installation](#installation)
- [Configuration](#configuration)
- [Quick Start](#quick-start)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Development](#development)
- [Limitations](#limitations)
- [License](#license)

## Features
### Time Series Analysis and Forecasting
This project provides a comprehensive guide to time series analysis, focusing on stock price examples and moving averages. It includes visualizations and animations to enhance understanding of the concepts discussed in each notebook.

### Jupyter Notebook Environment for Interactive Data Exploration
The repository is structured around a series of Jupyter Notebooks that guide users through time series analysis. Each notebook covers different aspects of time series, from basic EDA to advanced forecasting techniques.

## How It Works
The project consists of several Jupyter Notebooks that cover various topics in time series analysis. Users can work through the notebooks in sequence to gain a comprehensive understanding of the subject matter.

## Technology Stack

| Technology | Purpose |
|------------|---------|
| **Jupyter Notebook** | Interactive environment for data exploration and visualization. |
| **Matplotlib** | For creating static, animated, and interactive visualizations in Python. |
| **Pandas** | Data manipulation and analysis library. |
| **NumPy** | Fundamental package for scientific computing with Python. |
| **Seaborn** | Statistical data visualization library based on Matplotlib. |
| **Statsmodels** | Provides classes and functions for the estimation of many different statistical models, as well as for conducting statistical tests, and statistical data exploration. |
| **Scikit-learn** | Simple and efficient tools for predictive data analysis. |
| **Altair** | Declarative statistical visualization library for Python. |
| **Pmdarima** | ARIMA modeling in Python with a focus on practical applications. |

## Requirements
To run this project, you need to have the following installed:
- Python 3.11.3 (or later)
- Jupyter Notebook
- FFmpeg (for video generation)

## Installation
### Using Makefile
The repository includes a `Makefile` that simplifies the setup process. To set up your environment, run:

```bash
make setup
```

After running the make command, activate the virtual environment:

```bash
source .venv/bin/activate
```

### Manual Setup
If you prefer manual installation, follow these steps:

1. Install Python 3.11.3 using `pyenv` or any other method.
2. Create a virtual environment and activate it:
    ```bash
    pyenv local 3.11.3
    python -m venv .venv
    source .venv/bin/activate
    ```
3. Install the required packages:
    ```bash
    pip install --upgrade pip
    pip install -r requirements.txt
    ```

### Installing FFmpeg
Ensure you have FFmpeg installed on your system. You can check the version by running:

```sh
ffmpeg -version
```

If not installed, follow the instructions for your operating system:
- **macOS**: Use Homebrew to install FFmpeg.
    ```sh
    brew update
    brew install ffmpeg
    ```
- **Windows**: Use Chocolatey to install FFmpeg.
    ```sh
    choco upgrade chocolatey
    choco install ffmpeg
    ```

## Configuration
No specific configuration is required for this project. The environment setup script handles all necessary configurations.

## Quick Start
To get started, follow these steps:

1. Fork the repository and clone it to your local machine.
2. Set up your environment as described in the [Installation](#installation) section.
3. Open the Jupyter Notebooks in sequence:
    - `01_Intro_EDA_Time_Series.ipynb`
    - `02_Time_Series_Stock_Price.ipynb`
    - `03_Time_Series_Moving_Average.ipynb`
    - `04_Time_Series_Decompose_Smoothing.ipynb`

## Usage
Each Jupyter Notebook provides detailed instructions and examples. You can run the cells in sequence to explore time series data, perform analysis, and visualize results.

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
└── requirements.txt
```

- **.github/workflows/**: Contains GitHub Actions workflows for automation.
- **Makefile**: Automates the setup process.
- **requirements.txt**: Lists all required Python packages.

## Development
The project is designed to be easily extendable and modifiable. Contributions are welcome!

## Limitations
This project focuses on basic time series analysis techniques and may not cover advanced topics in depth.

## License
This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.