# Synent Task 2: Iris Dataset Data Visualization

## Problem Statement
Visualize patterns in the Iris dataset and find which flower measurements best distinguish the three species.

## Dataset Details
- Source: Iris dataset (UCI / scikit-learn)
- 150 rows x 5 columns: `sepal_length`, `sepal_width`, `petal_length`, `petal_width` (cm) and `species` (setosa, versicolor, virginica)
- 50 samples per species, no missing values

## Approach
1. Loaded and inspected the data (shape, summary statistics, class balance)
2. **Bar charts:** samples per species, average feature values per species
3. **Histograms:** distribution of each feature, coloured by species
4. **Scatter plots:** sepal length vs width, petal length vs width
5. **Feature comparison:** box plots, correlation heatmap and pair plot

## Results
- The dataset is balanced: 50 samples per species
- Petal length and petal width separate the species best, and are strongly correlated (about 0.96)
- Setosa is clearly separate from the other two species
- Versicolor and virginica overlap slightly, mostly on sepal measurements
- Sepal width is the least useful feature for telling species apart

## Files
- `task2_iris_visualization.ipynb`: full notebook with charts
- `iris.csv`: dataset

## Tools
Python, pandas, Matplotlib, Seaborn, scikit-learn (for loading the data)
