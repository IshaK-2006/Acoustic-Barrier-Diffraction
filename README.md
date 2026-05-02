# Acoustic Barrier Diffraction: Wave-Based Validation of the Maekawa Project

This repository contains the computational framework, experimental processing scripts, and comparative analysis used to investigate acoustic barrier diffraction in the low-Fresnel-number regime ($N < 21$). The project reconciles classical energy-summation models (e.g., Kurze-Anderson) with wave-based physics in outdoor environments.

## 📁 Repository Structure



*   **`Simulation/`**:
    *   `simulation.ipynb`: A 2D Finite-Difference Time-Domain (FDTD) model of the acoustic shadow zone. It implements wave-based physics and assumes a rigid ground. 
*   **`Experiment_Extraction/`**:
    *   `experiment.ipynb`: Python scripts for processing experimental recordings, performing spectral analysis, and calculating Insertion Loss (IL).
*   **`data/`**:
    *   **`Raw_data/`**: Contains original `.wav` recordings from the field measurements.
    *   **`Comparative data/`**: Includes `data.csv`, which aggregates the results from the Experimental, Simulation, and Kurze-Anderson datasets.
*   **`Comparison_plots/`**:
    *   `comparison.ipynb`: Notebook for generating comparative visualizations (e.g., `image_ce4526.png`) and statistical analysis.

## 🔬 Project Overview

The core objective was to validate that Insertion Loss is governed by interference driven by Fresnel number differences rather than a smooth monotonic curve.

### Key Features
*   **Phase-Driven Interference**: Unlike empirical models that use energy-summation, this project highlights how phase interactions create the "jagged" peaks and valleys observed in real-world measurements.
*   **Ground Effect Modeling**: Documentation of the 180° phase shift due to grass surfaces is used to mirror experimental results within the FDTD simulation.
*   **Unifying Parameter**: All data is scaled using the Fresnel number ($N$), providing a robust parameter for comparing 2D simulations with 3D field data.

## 📊 Results Summary

The final comparison  demonstrates:
1.  **Mirroring**: The simulation successfully captures the interference-driven oscillations (alternating maxima/minima) found in experimental data.
2.  **Deviations**: The Kurze-Anderson model provides a monotonic baseline but fails to capture the spectral dips (e.g., at $N \approx 11.5$).
3.  **Hierarchy**: Simulation values generally sit above theoretical values, which sit above experimental values, primarily due to the 2D line-source idealization and environmental noise floors.

## 🚀 Getting Started

1.  **Extract Data**: Run `Experiment_Extraction/experiment.ipynb` to process the `.wav` files in the `Raw_data` folder.
2.  **Run Simulation**: Use `Simulation/simulation.ipynb` to generate the wave-based numerical predictions.
3.  **Generate Plots**: Execute `Comparison_plots/comparison.ipynb` to visualize the final comparison between the three models.

