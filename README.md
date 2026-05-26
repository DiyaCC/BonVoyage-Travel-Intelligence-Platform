# BonVoyage – Global Travel Intelligence Platform

## Overview

BonVoyage is a comprehensive analytical suite designed to synthesize complex tourism data into actionable insights. By integrating geospatial mapping, behavioural analytics, unsupervised learning techniques, dynamic filtering, and comparative trend exploration, BonVoyage provides a 360-degree view of the global travel landscape.

Use the following link to access BonVoyage: https://bonvoyage-travel-intelligence-dashboard.onrender.com/

---

# Key Features

### 1. Comparative Global Intelligence
Geospatial Risk & Amenity Mapping: Utilizes interactive choropleth maps to visualize critical indices such as Safety, Climate, and Pollution, allowing for rapid cross-border comparisons.

Longitudinal Trend Analysis: Tracks historical performance data (e.g., South America’s safety vs. pollution trends between 2018 and 2025) to identify emerging regional patterns.


### 2. Behavioral Insights & Traveler Profiling
Regional Pattern Extraction: Analyzes booking behaviors including lead times, preferred accommodation types (City vs. Resort), and traveler segments (e.g., Transient vs. Group).

Automated Summarization: Generates dynamic, natural-language narratives to synthesize regional traveler profiles for immediate interpretation.

### 3. Tourism Economics & Cost Modeling
Affordability Analysis: Uses unsupervised Pattern Recognition to correlate Restaurant and Grocery price indices to determine the relative affordability of global destinations.

Hospitality Pricing Metrics: Monitors Average Daily Rates (ADR) at both the country and continent level to benchmark and compare regional lodging costs.

Travel Volume Trend Analysis: Visualizes seasonal/monthly departure distributions to identify peak travel windows and optimize travel resource allocation.


## Technical Integration
BonVoyage delivers a high-fidelity, responsive user experience optimized for dynamic exploration. By synthesizing complex datasets into an interactive UI, BonVoyage utilizes the following technical drivers for a seamless experience:

Dynamic Filtering: Synchronized continent and country-level selectors that update all four quadrants of the dashboard in real-time, ensuring a consistent context across geospatial and economic views.

On-Demand Contextual Intelligence: To support accurate and intuitive data interpretation, the interface incorporates hover-based analytical tooltips throughout all dashboard modules.

- Index Definitions: Immediate clarity on the methodology behind Climate, Pollution, and Safety scores.

- Metric Explanations: Real-time definitions for technical terms like "Transient Traveler" or "Lead Time."

- Multi-Dimensional Visualization: A sophisticated mix of time-series line charts for historical tracking, bar graphs for seasonal flows, and scatter plots for economic clustering.

- Instantaneous Regional Risk Assessment: Employs a color-coded alert system (Green/Amber/Red) to provide immediate visual cues on regional performance, highlighting quantified tier rankings (e.g. Climate ranks in the top 25%) and/or potential safety or environmental concerns.
---

# Platform Highlights

BonVoyage provides a centralized analytical environment for the following areas of travel intelligence and comparative exploration:

* Comparative global destination analysis through interactive geospatial visualization of Safety, Climate, and Pollution
* Regional travel behaviour exploration, including booking lead times, accommodation preferences, traveler segmentation, and seasonal departure trends
* Dynamic continent and country-level filtering for synchronized exploratory data analysis across all dashboard modules
* Tourism affordability and hospitality benchmarking through restaurant pricing, grocery indices, and Average Daily Rate (ADR) analysis
* Unsupervised machine learning and cluster-based pattern discovery for identifying regional travel and affordability characteristics
* Multi-dimensional analytical visualization integrating choropleth maps, time-series trend analysis, scatter plots, and contextual hover-based intelligence tooltips
* Integrated travel intelligence reporting for comparative regional, environmental, economic, and behavioural analysis

Executive Summary: This platform transforms raw tourism datasets into a strategic tool for stakeholders to assess market risks, understand traveler intent, and evaluate the economic viability of global destinations through an intuitive, self-documenting interface.

---

# Technologies

## Data Science & Machine Learning

* Python
* Pandas
* NumPy
* Scikit-learn

## Visualization & Dashboard Development

* Plotly
* Dash
* Geospatial Visualization Libraries

## Development Environment

* Jupyter Notebook
* Google Colab

## Deployment

* Render

---

# BonVoyage Dashboard Usage Guide

This repository provides two methods for accessing and running the **BonVoyage – Global Travel Intelligence Platform**. Users may either run the dashboard locally via Google Colab or access the hosted deployment via the web application. Access the web application using the following link: https://bonvoyage-travel-intelligence-dashboard.onrender.com/

---

# Option 1 — Local Execution Through Google Colab (Recommended)

Running the dashboard locally provides the highest responsiveness, faster rendering performance, and a more seamless analytical experience.

## Prerequisites

Before starting, ensure the following are installed:

- Python
- Jupyter Notebook
- Firefox Browser

> Firefox is recommended due to browser security restrictions that may interfere with local runtime connections in Chrome or Edge.

---

## Setup Instructions

### 1. Open the Notebook in Google Colab

Launch the provided Jupyter Notebook using Google Colab.

---

### 2. Start the Local Jupyter Backend

Open a terminal or command prompt and navigate to your desired working directory.

Run the following command:

```bash
jupyter notebook --NotebookApp.allow_origin='https://colab.research.google.com' --port=8888 --no-browser
```

---

### 3. Connect the Local Runtime

After executing the command, a backend URL similar to the following will appear in the terminal:

```text
http://localhost:8888/?token=...
```

Copy this URL and paste it into Google Colab when prompted to connect to a local runtime environment.

---

### 4. Configure the Local Project Path

At the top of the notebook, update the `paths` dictionary with the path to your local project directory:

```python
paths = {
    'user1': ""  # Add the local path to the project folder
}
```

Example:

```python
paths = {
    'user1': "C:/Users/username/Desktop/BonVoyage"
}
```

---

### 5. Execute the Notebook

Run all notebook cells:

```text
Runtime → Run All
```

Once execution is complete, scroll to the bottom of the notebook to launch the dashboard interface.

---

# Option 2 — Hosted Dashboard Deployment

The dashboard may also be accessed directly through the hosted deployment: https://bonvoyage-travel-intelligence-dashboard.onrender.com/


This option requires no installation or local configuration.

---

# Performance Recommendation

For the best analytical and interactive experience, local execution through Google Colab is strongly recommended. Running the platform locally provides significantly improved responsiveness and rendering performance compared to the hosted deployment.
