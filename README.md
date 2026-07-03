# Hybrid Traffic Density Prediction using Fuzzy Logic and Greenshields Model

## Overview

This project implements a Hybrid Traffic Density Prediction System by combining the classical Greenshields Traffic Flow Model with a Fuzzy Inference System (FIS). The hybrid approach improves traffic density estimation by utilizing both mathematical traffic modeling and fuzzy rule-based reasoning.

The system predicts traffic density based on **Space Mean Speed** and **Traffic Flow**, evaluates the prediction using regression and classification metrics, visualizes the results, and provides an interactive console-based prediction interface.

---

## Features

- Data preprocessing and cleaning
- Traffic density estimation using the Greenshields model
- Fuzzy Logic-based traffic density prediction
- Hybrid prediction combining mathematical and fuzzy models
- Gaussian membership functions
- Rule-based fuzzy inference system
- Performance evaluation using regression metrics
- Traffic density classification (Low, Medium, High)
- Confusion Matrix and Accuracy calculation
- Interactive user input for real-time prediction
- Data visualization using scatter plots

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-Fuzzy
- Scikit-Learn

---

## Dataset

The project uses a sample traffic dataset containing:

- Space Mean Speed
- Traffic Flow

The dataset is located inside the **dataset/** folder.

---

## Working of the System

### Step 1: Load Dataset

The traffic dataset is loaded using Pandas.

### Step 2: Data Cleaning

The dataset is cleaned by:

- Removing missing values
- Removing invalid speed and flow values
- Calculating the actual traffic density

Formula:

```
Density = Traffic Flow / Space Mean Speed
```

### Step 3: Greenshields Traffic Model

The classical Greenshields model estimates traffic density using:

```
Density = Kj × (1 − Speed / Vf)
```

where:

- **Vf** = Free-flow speed
- **Kj** = Jam density

### Step 4: Fuzzy Inference System

The fuzzy system uses:

**Inputs**

- Speed
- Traffic Flow

**Output**

- Traffic Density

Gaussian Membership Functions are defined for:

**Speed**

- Low
- Medium
- High

**Traffic Flow**

- Low
- Medium
- High

**Traffic Density**

- Low
- Medium
- High

### Step 5: Rule Base

Example fuzzy rules include:

- High Speed + Low Flow → Low Density
- High Speed + High Flow → Medium Density
- Medium Speed + High Flow → High Density
- Low Speed + Medium Flow → High Density
- Low Speed + High Flow → High Density

The system uses a total of **9 fuzzy rules**.

### Step 6: Hybrid Prediction

The final traffic density prediction combines:

- Greenshields Density
- Fuzzy Density

using a ratio-based weighting mechanism.

### Step 7: Performance Evaluation

Regression Metrics

- RMSE
- MAE
- R² Score

Classification Metrics

- Accuracy
- Error Rate
- Confusion Matrix

### Step 8: Visualization

The project compares:

- Actual Density
- Greenshields Density
- Hybrid Density

using scatter plots.

---

## Sample Outputs

### Evaluation Metrics

![Evaluation](screenshots/evaluation.png)

### Prediction

![Prediction](screenshots/prediction.png)

### Graph

![Graph](screenshots/graph.png)

---

## Project Structure

```
Hybrid-Traffic-Density-Prediction
│
├── dataset
│   └── traffic_small.csv
│
├── screenshots
│   ├── evaluation.png
│   ├── prediction.png
│   └── graph.png
│
├── main.py
├── requirements.txt
└── README.md
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/srikarpittala/Hybrid-Traffic-Density-Prediction.git
```

Install the required packages:

```bash
pip install -r requirements.txt
```

Run the project:

```bash
python main.py
```

---

## Future Improvements

- Develop a Streamlit-based web interface
- Integrate real-time traffic data
- Compare with machine learning prediction models
- Optimize fuzzy rules using evolutionary algorithms
- Extend the model for multi-road traffic analysis

---

## Author

**Srikar Pittala**

B.Tech Computer Science Engineering  
VIT-AP University

GitHub: https://github.com/srikarpittala
