# KNN Glass Type Classification

## Overview
This project implements a **K-Nearest Neighbors (KNN)** classification model to predict glass types using the Glass Dataset.

The main objective is to train a KNN model and identify the best number of neighbors (`n_neighbors`) by comparing classification accuracy across different K values.

## Dataset
- Dataset: Glass Type Dataset
- Total Records: 213 (after removing duplicates)
- Input Features: 9
- Target Variable: `Type`
- File: `glass.csv`

### Features
- RI
- Na
- Mg
- Al
- Si
- K
- Ca
- Ba
- Fe

## Technologies Used
- Python
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## Algorithm
**K-Nearest Neighbors (KNN)**

KNN is a supervised machine learning algorithm that classifies a data point based on the majority class among its nearest neighbors.

## Project Workflow
1. Import the required Python libraries.
2. Load the Glass Dataset using Pandas.
3. Remove duplicate records.
4. Separate input features and target variable.
5. Split the dataset into training and testing sets (80:20).
6. Apply MinMaxScaler for feature scaling.
7. Train KNN models using different K values.
8. Evaluate each model using accuracy score.
9. Visualize accuracy against different K values.

## Model Optimization
- K values tested: 1 to 15.
- Maximum K estimated using the square root of the dataset size.
- Best number of neighbors identified: **K = 3**.

## Results
The notebook compares model accuracy for different K values using an Accuracy vs K graph.

The best K value reported in the notebook is **3**.

## How to Run

### 1. Clone the repository
```bash
git clone https://github.com/RAHUL4155/KNN-Glass-Type-Classification.git
```

### 2. Navigate to the project folder
```bash
cd KNN-Glass-Type-Classification
```

### 3. Install dependencies
```bash
pip install pandas matplotlib seaborn scikit-learn jupyter
```

### 4. Run the notebook
Open `KNN-Glass-Type-Classification.ipynb` using Jupyter Notebook.

**Note:** Update the dataset path in the notebook if you are running it outside Google Colab. Keep `glass.csv` in the project directory.

## Key Learning Outcomes
- Understanding the KNN classification algorithm.
- Data preprocessing and duplicate removal.
- Feature scaling using MinMaxScaler.
- Training and testing classification models.
- Selecting an appropriate K value.
- Evaluating model accuracy using Scikit-learn.

## Author
**Rahul**

GitHub: [RAHUL4155](https://github.com/RAHUL4155)
