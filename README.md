# 📈 Python Data Visualization Practice Projects

This repository showcases a collection of practice projects focused on leveraging Python for data visualization. These projects explore a range of techniques, from creating static, publication-quality plots to building fully interactive, web-based dashboards. The goal is to transform raw data into valuable **insights** and compelling visual narratives.

---

## 📊 Project 1: Foundational Visualizations with Matplotlib, Seaborn & Folium

This project, contained in the Jupyter Notebook `Project 1. Practice Project - Creating Visualizations using Matplotlib Seaborn & Folium.ipynb`, serves as an introduction to the fundamentals of data visualization. It focuses on using industry-standard libraries to create a variety of informative plots and maps.

### 📝 Project Overview

The core of this project involves **data manipulation** and **exploratory data analysis (EDA)**. By cleaning and shaping datasets with `pandas` and `numpy`, the notebook then proceeds to generate a diverse set of visualizations, including:

- **Static Plots with Matplotlib & Seaborn:** Creating classic charts like line, bar, scatter, and histogram plots. While `Matplotlib` provides fine-grained control for customization, `Seaborn` is leveraged for its high-level interface to produce more aesthetically pleasing and statistically-focused graphics with minimal code. 

- **Geospatial Visualizations with Folium:** Moving beyond traditional charts, `Folium` is used to create interactive maps. This allows for the visualization of geographical data, such as plotting data points on a map or creating choropleth maps to represent data density across regions.

The key takeaway is the process of translating data into visual forms to uncover patterns, trends, and valuable insights that would be difficult to spot in raw data alone.

### 📚 Libraries Used:
- `numpy`
- `pandas`
- `matplotlib`
- `seaborn`
- `folium`

---

## 📈 Project 2: Interactive Dashboard with Plotly and Dash

This project, found in `Project 2. Dashboard with Plotly and Dash.py`, represents the next level of data visualization: creating dynamic and interactive user interfaces. It demonstrates how to build a web-based dashboard that allows users to interact directly with the data.

### 📝 Project Overview

Using the powerful **Plotly** and **Dash** frameworks, this project constructs a functional dashboard. `pandas` is first used to process and prepare the data, ensuring it's in the right format for visualization.

- **Plotly.express and Plotly.graph_objects:** These libraries are central to creating the interactive plots themselves. `plotly.express` is used for its simplicity, making it easy to create a wide variety of graphs with a single line of code. `plotly.graph_objects` offers more granular control for complex or multi-layered visualizations.

- **Dash Framework:** The **Dashboard with Plotly and Dash** is built using Dash, a framework developed by Plotly that allows data scientists to create analytical web applications without needing front-end development skills. It ties modern UI elements like dropdown menus, sliders, and interactive charts directly to your Python code. 

This project highlights the importance of user interaction, enabling stakeholders to explore data on their own terms and gain deeper, personalized insights.

### 📚 Libraries Used:
- `pandas`
- `plotly.graph_objects`
- `dash`
- `dash.dcc`
- `dash.html`
- `dash.dependencies`
- `plotly.express`

---
