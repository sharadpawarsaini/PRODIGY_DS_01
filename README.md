# Prodigy InfoTech: Data Science Internship - Task 01

## 📊 Project Overview: World Bank Population Data Analysis

This repository contains the complete implementation for **Task-01** of the Prodigy InfoTech Data Science Internship. The objective of this task is to create a bar chart or histogram to visualize the distribution of a categorical or continuous variable, using a population dataset.

We utilize the **World Bank Population Dataset**, which contains total populations of countries and regional groups from 1960 to 2025. By combining population metrics with country metadata (geographic regions and income classifications), we analyze both categorical distributions (using bar charts) and continuous distributions (using histograms and density plots).

---

## 📅 4-Day Work Distribution

The development of this project was structured over a 4-day sprint:

| Day | Phase | Completed Tasks |
| :--- | :--- | :--- |
| **Day 1** | **Data Acquisition & Exploration** | <ul><li>Sourced World Bank population records and metadata tables.</li><li>Set up python virtual environment and verified toolchains (`pandas`, `seaborn`, `matplotlib`).</li><li>Completed initial exploratory analysis of data shapes, columns, and types.</li></ul> |
| **Day 2** | **Data Preprocessing & Cleaning** | <ul><li>Cleaned empty columns and handled missing values.</li><li>Identified and separated regional/economic aggregates (e.g., "World", "South Asia") from individual countries.</li><li>Merged country metadata with population totals on `Country Code` to create a unified dataset.</li></ul> |
| **Day 3** | **Visualizations & Core Analysis** | <ul><li>Created categorical bar charts for Geographic Regions and Income Groups.</li><li>Created continuous population histograms on both linear and log10 scales.</li><li>Developed a KDE density comparison plot showing the shift in population distribution between 1960 and 2024.</li></ul> |
| **Day 4** | **Advanced Exploration & Deployment** | <ul><li>Aggregated regional population totals and plotted regional comparisons.</li><li>Constructed box plots of population sizes grouped by income levels.</li><li>Pre-executed and finalized the Jupyter Notebook.</li><li>Published codebase to GitHub repository.</li></ul> |

---

## 📈 Visualizations

The following visualizations were generated during the project:

### 1. Categorical Variable: Countries by Geographic Region
An analysis showing the number of countries represented in each geographic region. Europe & Central Asia and Sub-Saharan Africa lead in coverage.

![Geographic Region Distribution](plots/region_distribution.png)

---

### 2. Categorical Variable: Countries by Income Group
A distribution of countries categorized by their economic income groups (ordered from Low to High income). High-income nations represent the largest category in the dataset.

![Income Group Distribution](plots/income_distribution.png)

---

### 3. Continuous Variable: Global Population in 2024 (Linear vs. Log10 Scale)
* **Linear Scale (Left)**: Demonstrates the extreme positive skewness of country population sizes, dominated by outliers like India and China.
* **Log10 Scale (Right)**: Applies a logarithmic transformation to reveal a symmetric log-normal distribution, allowing small, medium, and large countries to be compared clearly.

![Linear and Log Population Distribution](plots/population_linear_log.png)

---

### 4. Continuous Variable Over Time: 1960 vs. 2024
A Kernel Density Estimate (KDE) comparison demonstrating the shift in global population distribution over the last six decades. The overall log-normal shape remains stable but has shifted clearly to the right.

![Population Shift 1960 vs 2024](plots/population_shift_1960_2024.png)

---

### 5. Aggregated Category: Total Regional Populations in 2024
Aggregated total population sum per region in 2024. East Asia & Pacific and South Asia are the most populated regions globally.

![Regional Total Populations](plots/regional_totals.png)

---

## 🚀 How to Run

### Prerequisites
Ensure Python is installed on your system along with the following packages:
* `pandas`
* `matplotlib`
* `seaborn`
* `jupyter` / `notebook`

### Setup and Running

1. **Clone the repository**:
   ```bash
   git clone https://github.com/sharadpawarsaini/PRODIGY_DS_01.git
   cd PRODIGY_DS_01
   ```

2. **Run with `uv` (Recommended - fast & isolated)**:
   ```bash
   uv run --with pandas --with matplotlib --with seaborn --with notebook jupyter notebook
   ```

3. **Or run with standard `pip`**:
   ```bash
   pip install pandas matplotlib seaborn notebook
   ```
   ```bash
   jupyter notebook
   ```
   Open `population_visualization.ipynb` in the Jupyter interface and run all cells.
