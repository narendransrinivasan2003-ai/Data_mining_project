# Data Mining Project (Orange Data Mining)

This repository contains a collection of **Data Mining lab experiments, datasets, and workflows** built using **[Orange Data Mining](https://orangedatamining.com/)**. The project covers end-to-end data mining concepts including data preprocessing, exploratory visualization, classification, rule induction, association rule mining, and clustering.

---

## Repository Structure

```text
Data_mining_project/
├── README.md
└── data mining/
    ├── project 1.ows              # Data Preprocessing & Exploratory Analysis
    ├── project 2.ows              # Decision Tree Classification
    ├── project 3  SL.ows          # Data Preprocessing & Feature Transformation
    ├── project  4.ows             # Decision Tree & CN2 Rule Induction
    ├── project 5.ows              # Frequent Itemsets & Association Rules
    ├── project 6.ows              # kNN, Neural Network (NN) & Evaluation
    ├── project 7.ows              # Clustering (k-Means, Hierarchical, DBSCAN)
    ├── Ex.2 dataset.xlsx          # Dataset for Experiment 2
    ├── Ex.3-7 dataset.xlsx        # Dataset for Experiments 3–7
    ├── Ex.3-7 dataset.xlsx.xlsx   # Additional copy of Experiments 3–7 dataset
    ├── student (1).xlsx           # Student dataset (Excel)
    ├── student (3).csv            # Student dataset (CSV)
    └── lab 6-10 (1).docx          # Lab manual / documentation for Labs 6–10
```

---

## Experiments & Workflows Overview

| Workflow File | Topic | Key Orange Widgets Used |
| :--- | :--- | :--- |
| `project 1.ows` | **Data Preprocessing & Exploration** | `File`, `Data Table`, `Select Columns`, `Select Rows`, `Impute`, `Outliers`, `Distributions`, `Formula`, `Continuize`, `Preprocess`, `Scatter Plot`, `Save Data` |
| `project 2.ows` | **Decision Tree Classification** | `File`, `Data Table`, `Select Columns`, `Tree`, `Tree Viewer`, `Test and Score`, `Predictions` |
| `project 3  SL.ows` | **Data Cleaning & Transformation** | `File`, `Data Table`, `Select Columns`, `Select Rows`, `Impute`, `Outliers`, `Distributions`, `Formula`, `Continuize`, `Preprocess`, `Scatter Plot`, `Save Data` |
| `project  4.ows` | **Decision Tree & CN2 Rule Induction** | `File`, `Select Columns`, `Select Rows`, `Impute`, `Tree`, `Tree Viewer`, `CN2 Rule Induction`, `CN2 Rule Viewer`, `Test and Score`, `Confusion Matrix` |
| `project 5.ows` | **Association Rule Mining** | `File`, `Select Rows`, `Select Columns`, `Impute`, `Discretize`, `Edit Domain`, `Data Table`, `Frequent Itemsets`, `Association Rules` |
| `project 6.ows` | **kNN & Neural Network Classification** | `File`, `Select Columns`, `Select Rows`, `Impute`, `kNN`, `NN`, `Python Script`, `Test and Score`, `Confusion Matrix` |
| `project 7.ows` | **Clustering Analysis** | `File`, `Select Columns`, `Select Rows`, `Impute`, `k-Means`, `Distances`, `Hierarchical Clustering`, `DBSCAN`, `Scatter Plot`, `Silhouette Plot` |

---

## Example Workflow: Decision Tree Classification (`project 2.ows`)

A typical supervised classification workflow in this project follows these steps:

1. **Load Data (`File`)** — Import the dataset (e.g., `Play_Golf.csv` or `Ex.2 dataset.xlsx`) into the Orange canvas.
2. **Inspect Data (`Data Table`)** — View records, check column types, and verify there are no unexpected missing values.
3. **Assign Roles (`Select Columns`)** — Separate columns into **Features** (input attributes), **Target** (class label to predict), and **Meta Attributes** (identifier/label columns such as `Day`).
4. **Train Model (`Tree`)** — Build a Decision Tree classifier (default or multi-branch by unticking *Induce binary tree*).
5. **Visualize Tree (`Tree Viewer`)** — Inspect the root node, branches, decision nodes, and leaf nodes to extract `IF ... THEN ...` decision rules.
6. **Evaluate (`Test and Score`)** — Run **Cross-validation** and review metrics including **CA (Classification Accuracy)**, **AUC**, **F1**, **Precision**, and **Recall**.
7. **Predict (`Predictions`)** — View class probabilities and predicted labels alongside actual target values.

```text
File ──▶ Data Table
  │
  └──▶ Select Columns ──▶ Tree ──▶ Tree Viewer
             │              │
             ├──▶ Test & Score ◀──┘
             │              │
             └──▶ Predictions  ◀──┘
```

---

## Prerequisites & How to Run

1. **Install Orange Data Mining**
   Download and install Orange from [orangedatamining.com](https://orangedatamining.com/download/).
2. **Open a Workflow**
   - Launch **Orange**.
   - Go to **File → Open...** and select any `.ows` file from the `data mining/` folder.
3. **Re-link Dataset (if prompted)**
   - Double-click the **File** widget and browse to the matching dataset in `data mining/` (e.g., `Ex.2 dataset.xlsx`, `Ex.3-7 dataset.xlsx`, `student (1).xlsx`, or `student (3).csv`).
4. **Inspect Results**
   - Double-click downstream widgets (`Tree Viewer`, `Test and Score`, `Confusion Matrix`, `Association Rules`, `Scatter Plot`, `Silhouette Plot`, etc.) to view outputs.

> **Note for `project 5.ows` (Association Rules):** Make sure the **Orange3-Associate** add-on is installed via **Options → Add-ons...** in Orange.
