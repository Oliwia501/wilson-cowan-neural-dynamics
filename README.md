# Wilson-Cowan Neural Dynamics

Computational neuroscience project exploring excitation-inhibition balance in the Wilson-Cowan model through numerical simulation, parameter sweeps, oscillation analysis, and regime mapping.

The project investigates how changes in coupling strengths between excitatory and inhibitory neural populations influence the qualitative dynamics of the system, including transitions between stable and oscillatory regimes.

## Objective

The goal of this project is to analyze how the balance between excitation and inhibition shapes the behavior of the Wilson-Cowan model.

The main research question is:

**How does the balance between excitation and inhibition influence the qualitative dynamics of the Wilson-Cowan model, particularly the transition between stable and oscillatory regimes?**

## Project Overview

The Wilson-Cowan model describes the interaction between excitatory and inhibitory neural populations using a system of coupled nonlinear differential equations.

This project extends a basic implementation of the model into a structured simulation and analysis pipeline. Instead of analyzing a single parameter configuration, the notebook explores how neural population dynamics change across one-dimensional and two-dimensional parameter spaces.

## Workflow

* **Model Implementation**
  Implemented the Wilson-Cowan excitatory-inhibitory system and simulated its temporal evolution using numerical integration.

* **Reusable Simulation Pipeline**
  Refactored the model into reusable simulation functions to enable repeated experiments under different parameter configurations.

* **Activity Metrics**
  Computed summary metrics such as mean excitatory activity, variance, and oscillation amplitude after removing the transient phase.

* **1D Parameter Sweep**
  Explored the effect of inhibitory coupling on excitatory activity by varying `w_EI` across a selected range.

* **Oscillation Detection**
  Defined oscillation amplitude as the peak-to-peak difference in excitatory activity and used it to classify system behavior into stable and oscillatory regimes.

* **2D Parameter Exploration**
  Investigated the joint effect of inhibitory and excitatory coupling by varying `w_EI` and `w_IE` across a parameter grid.

* **Regime Mapping**
  Visualized oscillation amplitude using heatmaps and created a regime map separating stable and oscillatory regions.

* **Transition Boundary Estimation**
  Estimated a qualitative transition boundary between stable and oscillatory regimes based on changes in regime classification.

## Key Insight

The model remains stable across most of the explored parameter space, while oscillatory behavior appears only in localized regions requiring a specific balance between excitation and inhibition.

Increasing inhibitory coupling generally suppresses excitatory activity, shifting the system from a high-activity regime toward a low-activity steady state. However, around a narrow transition region, the system becomes more dynamically sensitive, showing increased variance and signs of qualitative behavioral change.

## Tech Stack

Python · NumPy · SciPy · matplotlib · ipywidgets

## Repository Structure

```text
wilson-cowan-neural-dynamics/
│
├── wilson_cowan_neural_dynamics.ipynb
├── requirements.txt
├── README.md
└── report/
    └── report.pdf
```

## Report

A short project report describing the research question, mathematical framework, methodology, parameter exploration, and main findings is available in the `report/` folder.

## How to Run

Open the notebook in Google Colab or Jupyter Notebook.

Install the required Python libraries with:

```bash
pip install -r requirements.txt
```

Then run the notebook cells from top to bottom.

## Author

Oliwia Iwańska & Zofia Pempera

