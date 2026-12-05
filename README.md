# DSMP 1.0 Journey 🚀

Welcome to my **Data Science Mentorship Program (DSMP 1.0)** learning journey! This repository contains all lecture notebooks, hands-on tasks, practice exercises, assignments, and datasets covering core Data Science fundamentals.

---

## 📂 Repository Structure

The repository is organized by modules and weeks according to the mentorship roadmap:

```
DSMP 1.0 Journey/
│
├── 01-Python/             # Python programming fundamentals, control flow, functions, OOP, and weekly tasks
│   ├── week-01/
│   ├── week-02/
│   ├── week-03/
│   ├── week-04/
│   ├── week-05/
│   └── Extra/
│
├── 02-Numpy/              # Numerical computing with NumPy arrays, indexing, vectorization, & linear algebra
│   └── week-05/
│
├── 03-Pandas/             # Data manipulation, analysis, grouping, merging, and time series with Pandas
│   ├── week-06/
│   ├── week-07/
│   └── week-08/
│
├── 04-Data Visualization/ # Data visualization with Matplotlib using sports & classic datasets
│   └── week - 09/
│
├── project/               # End-to-end projects built during the mentorship
│   └── indian-startup/    # Indian Startup Funding Analysis Streamlit dashboard
│
└── College Workshop/      # Practical workshop sessions covering Python basics and string manipulation
```

---

## 🛠️ Tech Stack & Libraries

- **Language:** Python 3.x
- **Development Environment:** Jupyter Notebooks, VS Code / Antigravity
- **Core Libraries:**
  - `numpy` - Vectorized operations and numerical computing
  - `pandas` - Data manipulation and analysis
  - `matplotlib` - Data visualization and plotting
  - `streamlit` - Interactive web dashboards for data science projects

---

## ⚙️ Getting Started

### 1. Clone the repository:
```bash
git clone https://github.com/prokashghosh996-png/DSMP-1.0-JOURNEY.git
cd DSMP-1.0-JOURNEY
```

### 2. Set up a virtual environment:
```bash
# Create virtual environment
python -m venv .venv

# Activate virtual environment
# On Windows (PowerShell):
.venv\Scripts\Activate.ps1
# On Windows (Command Prompt):
.venv\Scripts\activate.bat
# On macOS/Linux:
source .venv/bin/activate
```

### 3. Install dependencies:
```bash
pip install -r requirements.txt
```
*(If you don't have a `requirements.txt` yet, install the core packages directly: `pip install numpy pandas matplotlib ipykernel`)*

### 4. Launch Jupyter Notebook:
```bash
jupyter notebook
```

---

## 🚀 Projects

### Indian Startup Funding Analysis Dashboard
An interactive Streamlit dashboard exploring Indian startup funding data (2015–2020) across **Overall Market Overview**, **StartUp Analysis (Company POV)**, and **Investors Analysis (Investor POV)**.

- **Folder:** [`project/indian-startup/`](project/indian-startup/)
- **Live App:** [Indian Startup Analysis on Streamlit](https://indian-startup-analysis-by-prokash.streamlit.app/)
- **GitHub Repository:** [prokash-ghosh/Indian-Startup-Analysis](https://github.com/prokash-ghosh/Indian-Startup-Analysis)
- **Tech Stack:** Python, Streamlit, Pandas, Matplotlib

---

## 📌 Progress & Highlights

- **Python Basics:** Data structures, loops, conditionals, functions, and problem-solving exercises.
- **NumPy:** Multi-dimensional arrays, mathematical routines, broadcasting, and indexing.
- **Pandas:** Real-world datasets (IPL, Movies, COVID-19 time-series), Series & DataFrame operations, filtering, grouping, aggregation, and task solutions.
- **Data Visualization:** Plotting and visual analysis with Matplotlib using cricket (`batter.csv`, `vk.csv`, `sharma-kohli.csv`, `gayle-175.csv`) and `iris.csv` datasets.

---

## 📝 Notes
- Datasets used in the tasks and exercises are included in their respective weekly folders.
- Large binary files and virtual environment directories (`.venv/`) are excluded via `.gitignore`.
