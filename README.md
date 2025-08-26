#F1 Race Strategy Optimization using MCTS and AutoGluon

This project implements a sophisticated AI to determine the optimal pit stop strategy in a Formula 1 race. It leverages machine learning models trained with Amazon AutoGluon to predict race dynamics and a Monte Carlo Tree Search (MCTS) algorithm to explore the decision space and find the strategy that minimizes total race time.

##Project Overview

The core challenge in F1 strategy is balancing the trade-off between the time lost in a pit stop versus the time gained on track with faster, fresher tires. This system models that trade-off by simulating thousands of potential race futures to identify the optimal moments to pit.

The architecture follows a multi-stage pipeline:

-Data Acquisition: Raw lap-by-lap and high-frequency telemetry data is fetched from the FastF1 library.

-Feature Engineering: The raw data is enriched with critical features like estimated fuel load, tire performance drop-off, rolling pace averages, and track temperature.

-Predictive Modeling: Two powerful regression models are trained using AutoGluon:

-Lap Time Predictor: Estimates a car's ideal pace on a given lap based on fuel load, tire compound, and track conditions.

-Tire Drop-off Predictor: Predicts the time penalty incurred per lap due to tire degradation.

-MCTS Simulation: A Monte Carlo Tree Search engine uses the two trained models to simulate the race. It intelligently explores different pit strategies, respecting F1's mandatory two-compound rule, to find the sequence of actions (PIT or STAY OUT) that results in the fastest possible total race time.

-Analysis & Visualization: The recommended strategy from the MCTS is compared against the actual strategy employed by a driver in a real race, providing a clear visual delta of time gained or lost.

##How to Run the Pipeline

The project is designed to be run in a specific sequence.

###Step 1: Data Preprocessing

First, run the data acquisition and feature engineering pipeline. This only needs to be done once to generate the master dataset.

Open and run all cells in F1_Preprocessing.ipynb.

This script will:

Download raw data for the races defined in RACES_TO_PROCESS.

Cache the data in the f1_cache/ directory for fast re-runs.

Process and merge the data, creating the final RaceData/master_full_race_states.csv file.

###Step 2: Train the Predictive Models

Next, train the two core ML models using the dedicated Python scripts. Run these from your terminal.

Train the Lap Time Predictor:

Generated bash
python train_laptime_model.py
IGNORE_WHEN_COPYING_START
content_copy
download
Use code with caution.
Bash
IGNORE_WHEN_COPYING_END

Train the Tire Drop-off Predictor:

Generated bash
python train_tire_model.py
IGNORE_WHEN_COPYING_START
content_copy
download
Use code with caution.
Bash
IGNORE_WHEN_COPYING_END

These scripts will create a models/ directory and save the trained LapTimePredictor_Optimized and TireDropoffPredictor_Optimized models inside it.

###Step 3: Run a Strategy Analysis

This is the final step where you use the trained models and MCTS engine to generate and visualize a strategy recommendation.

Open and run all cells in F1_analysis.ipynb.

This notebook will:

Load the pre-trained models.

Load the F1_mcts_strategy.ipynb notebook to make its classes available.

Define a race scenario (e.g., Lap 28 at Silverstone).

Run the MCTS simulation to find the optimal strategy from that point.

Generate and display a plot comparing the cumulative race time of the MCTS-recommended strategy against the actual historical strategy.

You can easily change the DRIVER_TO_ANALYZE, START_LAP, and other variables in the second cell of this notebook to analyze different race scenarios.

###NEXT STEP: Add DELTA VISUALIZER