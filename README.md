# Scientific Connectedness Predicts Migration of Scientists

This repository contains the code and processed data for the master thesis: **"Scientific Connectedness Predicts Migration of Scientists."** 

The project investigates the drivers of global scientific mobility by introducing the **Scientific Connectedness Index (SCI)**. Using machine learning architectures and Explainable AI (SHAP), this codebase evaluates how professional co-authorship networks predict the formation and volume of international academic migration.

## Repository Structure

Based on the project workflow, the repository is organized as follows:

* **`data/`**  
  Contains the processed migration flow files, engineered features, and normalized datasets ready for machine learning. *(Note: The raw EMAKG bibliometric dataset is over 45GB and is not hosted here (it can be found on: https://zenodo.org/records/5888647 ), but the engineered subsets used for the experiments are included).*
  
* **`data_preprocessing.ipynb`**  
  The data engineering pipeline. This notebook demonstrates how the raw, high-dimensional records from the Microsoft Academic Knowledge Graph were processed. It includes the out-of-core SQL chunking, data cleaning, calculation of the SCI matrix, and the merging of baseline geographic and macroeconomic variables.

* **`solution.ipynb`**  
  The core machine learning and evaluation notebook. It contains:
  * The setup for the three experimental scenarios (Temporal, Spatial, and Temporal-Topological splits).
  * Hyperparameter tuning and model training across various algorithms (Linear baselines, Tree-based ensembles like HistGBR, and Distance-based estimators).
  * The ablation tests to quantify the predictive gains of the SCI feature.
  * The SHAP (SHapley Additive exPlanations) interpretability analysis, including feature importance and dependence plots.
