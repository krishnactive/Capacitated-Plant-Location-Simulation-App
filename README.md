# Supply Chain Network Optimization – Streamlit Application

This project provides an interactive Streamlit application for solving a Capacitated Plant Location Problem (CPLM). It determines optimal plant locations and production flows to minimize overall supply chain costs, while meeting demand and capacity constraints. Additionally, the application performs demand uncertainty simulations to evaluate supply chain robustness.

## LIVE DEPLOYED at: 
https://krishnactive-capacitated-plant-location-simulation-a-app-3urbgn.streamlit.app/

## Overview

The application integrates linear programming, data visualization, and scenario simulation to help users understand the behavior of a supply chain network. It supports:

1. Loading data through pre-built dummy datasets or user-uploaded Excel templates.
2. Running optimization using PuLP's mixed-integer linear programming capabilities.
3. Visualizing plant opening decisions, production flows, and cost distribution.
4. Performing multi-scenario demand simulations with statistical summaries.

## Features

### 1. Data Input Options

- Use built-in dummy datasets.
- Download Excel templates for:
  - Freight costs
  - Variable manufacturing costs
  - Fixed plant costs
  - Plant capacities
  - Market demand
- Upload prepared Excel files using the Streamlit sidebar.

### 2. Optimization

The model optimizes:

- Plant opening decisions (binary variables)
- Production flows between plants and markets (continuous variables)

The objective is to minimize:

- Fixed plant opening costs
- Variable production and freight costs

Subject to:

- Capacity constraints
- Demand satisfaction
- Logical constraints on plant operations

### 3. Demand Simulation

- Generates multiple demand scenarios using a normal distribution with a chosen coefficient of variation.
- Runs the optimization for each scenario.
- Captures cost variations and plant opening combinations.
- Produces detailed frequency tables and heatmaps.

### 4. Visualization

The application provides:

- Bar charts for plant opening decisions
- Line charts of simulated demand trajectories
- Heatmaps of plant operations across scenarios
- Histograms of total cost distributions

### 5. Excel Export

- Excel templates can be downloaded from the app.
- Users can export processed DataFrames in Excel format.

## Installation

### Step 1: Clone the Repository

```bash
git clone <repository-url>
cd supply-chain-optimization
```

### Step 2: Create and Activate a Virtual Environment

```bash
python -m venv venv
venv\Scripts\activate          # Windows
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

## Running the Application

Start Streamlit:

```bash
streamlit run app.py
```

The application will run locally at:  
http://localhost:8501

## How It Works

### 1. Data Processing

All uploaded files are aligned using the demand file index as the primary reference. Missing entries are filled with default values (zero or infinity), and warnings are shown when inconsistencies exist.

### 2. Optimization Model

The PuLP mixed-integer linear program includes:

- Binary variables for plant openings
- Continuous variables for production quantities

Costs are computed using:

- Fixed costs per selected capacity level
- Variable manufacturing costs
- Per-unit freight costs

### 3. Simulation Engine

- Demand is perturbed across scenarios.
- The optimization model is rerun for each scenario.
- Outputs are aggregated and analyzed.
- Frequency analysis helps identify stable plant-opening patterns.

## Project Structure

```
.
├── app.py                     # Main Streamlit application
├── README.md                  # Project documentation
├── requirements.txt           # Python dependencies
├── templates/                 # Excel templates (optional)
└── assets/                    # Optional project assets
```

## Technologies Used

- Streamlit – Front-end interface
- PuLP – Linear programming solver
- Pandas and NumPy – Data handling
- Matplotlib – Visualizations
- OpenPyXL – Excel file support
- Google Generative AI (optional)

## Requirements

Example `requirements.txt`:

```
streamlit
pulp
pandas
numpy
openpyxl
matplotlib
google-generativeai
```

