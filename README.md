# synent-task2-irisvisualization-snehaR
Data visualization and feature comparison on the Iris dataset. Synent Data Science Internship, Task 2.

# Iris Data Visualization

Synent Technologies Data Science Internship - Task 2

## Problem Statement
Visualize patterns in the Iris dataset and compare features across the three
flower species to understand which measurements separate them best.

## Dataset
Iris dataset: 150 flowers, 4 numeric features (sepal length, sepal width,
petal length, petal width) and 3 species (setosa, versicolor, virginica),
50 samples each. No missing values.

- Kaggle: https://www.kaggle.com/datasets/uciml/iris
- Original source (UCI): https://archive.ics.uci.edu/dataset/53/iris
- Copy used in the notebook: loaded with scikit-learn's `load_iris()`.
  A CSV copy is included as `iris.csv`.

## Approach
1. Loaded the data and checked shape, missing values and class balance.
2. Created a **bar chart** (average petal length per species).
3. Created a **histogram** (petal length distribution).
4. Created a **scatter plot** (petal length vs petal width).
5. Compared features using a **pairplot**, **boxplots** and a
   **correlation heatmap**.

## Results
- **Setosa is clearly separable.** Its average petal length is about 1.46 cm,
  compared with about 4.26 cm for versicolor and 5.55 cm for virginica.
- **Versicolor and virginica overlap slightly**, but virginica generally has
  larger petals.
- **Petal length and petal width are strongly correlated** (about 0.96).
- **Petal measurements separate species better than sepal measurements.**
  Sepal width shows the most overlap.

## Files
- `task2_iris_visualization.ipynb` - notebook with explanations
- `iris.csv` - dataset
- `images/` - saved charts

## Tech Stack
Python, pandas, Matplotlib, Seaborn, scikit-learn, Google Colab

## Author
[Sneha R] - [www.linkedin.com/in/sneha-achar25]
