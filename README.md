# Data analysis on MIT moral machine survey dataset, focusing on Italy
[![nbviewer](https://img.shields.io/badge/nbviewer-view-orange)](https://nbviewer.org/github/niccolopetti/mit-moral-machine-italy/blob/executed-notebooks/notebooks/Data_analysis.ipynb)

## Overview
This project focuses on data analysis techniques applied to a dataset related to the MIT Moral Machine survey, specifically focusing on the responses from Italy. The goal is to inspect how cultural and societal factors influence moral decision-making, and how Italy aligns with global values. This project was developed for the Ethics Privacy and Security exam of the Master's Degree in Computer Science (AI path) at University of Bari Aldo Moro.

## Directory Structure
```bash
.
├── data
│   └── CountriesChangePr.csv
├── docs
│   └── Ethics_PETTI_report.pdf
├── notebooks
│   └── Data_analysis.ipynb
├── pyproject.toml
├── README.md
└── uv.lock
```

## Environment Setup

This project uses `uv` for dependency management. All required packages are installed in the virtual environment.

To run this notebook:
1. **Install uv if not already installed**: 
    ```bash 
    curl -LsSf https://astral.sh/uv/install.sh | sh
    ```
2. Navigate to the project directory
3. **Sync dependencies** (installs all required packages):
   ```bash
   uv sync
   ```

4. **Run Jupyter Lab:**
   ```bash
   uv run jupyter lab
   ```

Dependencies are managed in `pyproject.toml`
## Usage
Explore the dataset using `Data_analysis.ipynb`.

## CI: Execute notebooks on push
A GitHub Actions workflow runs when files under `notebooks/` change. It:
- sets up Python and `uv`, installs deps
- executes all notebooks in-place
- pushes the executed notebooks to a separate branch `executed-notebooks`

You can check results by switching to the `executed-notebooks` branch on GitHub. To customize the target branch, edit `EXECUTED_BRANCH` in `.github/workflows/execute-notebooks.yml`.

## View the notebooks
Static render (read-only): [View on nbviewer](https://nbviewer.org/github/niccolopetti/mit-moral-machine-italy/blob/executed-notebooks/notebooks/Data_analysis.ipynb)



## License
This project is licensed under the MIT License.
