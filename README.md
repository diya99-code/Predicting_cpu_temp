# Server CPU Temperature Prediction Model

## Project Overview
This project, inspired by Google Cloud AI's initiatives, aims to improve the reliability of large-scale computing infrastructure by predicting server CPU temperature under varying workloads. By accurately estimating temperatures, data centers can achieve proactive cooling management and prevent hardware failures.

## Dataset Description
The dataset (`dataset.csv`) contains synthetic telemetry data with the following parameters:
- **CPU Utilization (%)**: Percentage of CPU capacity being used.
- **Memory Usage (GB)**: Amount of RAM currently in use.
- **Clock Speed (GHz)**: Current operating frequency of the CPU.
- **Ambient Temperature (°C)**: The temperature of the surrounding environment.
- **Voltage (V)**: Operating voltage supplied to the CPU.
- **Current Load (A)**: Electrical current drawn by the server.
- **CPU Temperature (°C)**: The target variable for the regression model.

## Objective
Develop a **supervised machine learning regression model** to estimate server temperature based on the input parameters listed above.

## Setup Instructions
1. **Clone the repository** (if applicable).
2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```
3. **Run the analysis**: Open and run the Jupyter notebook `prediction_of_server_temp 2 (1).ipynb` to train and evaluate the model.

## Model Applications
- **Proactive Cooling**: Adjust fan speeds or liquid cooling systems before temperature spikes occur.
- **Failure Prevention**: Identify anomalous temperature patterns that may indicate impending hardware failure.
- **Workload Balancing**: Redistribute tasks across servers to maintain optimal thermal profiles.
