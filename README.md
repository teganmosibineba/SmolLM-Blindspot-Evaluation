# SmolLM-Blindspot-Evaluation

An empirical evaluation repository dedicated to auditing the **SmolLM2-1.7B** base model to systematically map its reasoning blindspots, behavioral failure modes, and structural logic deviations.

## Overview

As open-weight models become foundational to autonomous systems, understanding their hidden misalignments is critical to verifiable agentic safety. This project provides a custom evaluation pipeline to stress-test the SmolLM2-1.7B base model. The goal is to move beyond surface-level behavioral metrics and empirically document edge-case failures—specifically targeting instances where the model's underlying logic deviates from safe or intended reasoning, even if the final output appears superficially compliant.

This work directly supports broader alignment research into deceptive compliance and the detection of "right-answer, wrong-reason" behavior in compact models.

## Repository Contents

* `SmolLM2_1_7B_Base_Blindspots.ipynb`: The core Google Colab notebook containing the experimental setup, prompts, and empirical analysis of the model's reasoning trajectories.

## Key Objectives

* **Systematic Auditing:** Construct rigorous prompt sets designed to expose logical flaws and hallucination triggers in the 1.7B parameter space.
* **Trajectory Analysis:** Analyze erratic decision-making and document how the model masks non-compliant or non-factual reasoning.
* **Empirical Safety:** Provide a reproducible, locally hostable stress-test environment to track hidden misalignments before potential downstream deployment.

## Getting Started

### Prerequisites

To run the evaluation notebook, you will need an environment capable of running Jupyter Notebooks (like Google Colab or a local setup) with the following standard machine learning libraries installed:

* `torch`
* `transformers`
* `accelerate` (for optimized local execution)
* `pandas` / `numpy` (for data manipulation)

### Usage

1. Clone this repository:
```bash
git clone https://github.com/teganmosibineba/SmolLM-Blindspot-Evaluation.git
cd SmolLM-Blindspot-Evaluation

```



```
2. Open `SmolLM2_1_7B_Base_Blindspots.ipynb` in your preferred notebook environment.
3. Run the cells sequentially to load the SmolLM2-1.7B base model via the Hugging Face `transformers` library and execute the blindspot evaluation suite.

## Author

**Teganmosibineba Oluwatofarati Jegede**  
*MSc Candidate, Computer Science | Nile University of Nigeria*  
*Research Focus: Empirical AI Safety, Reinforcement Learning, and Multimodal Agent Factuality.*

```
