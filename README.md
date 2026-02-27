# **Iris Species Classifier: A Decision Tree Analysis**

## Project Overview
This project implements a Decision Tree Classifier to accurately categorize Iris flower species based on their physical measurements. By exploring various data splitting ratios and manual metric verification, the project demonstrates how model parameters and data distribution affect classification reliability.


## Dataset Description
. The model utilizes the Iris dataset, which includes:
. Sepal Length (cm): Length of the sepal.
. Sepal Width (cm): Width of the sepal.
. Petal Length (cm): Length of the petal.
. Petal Width (cm): Width of the petal.
. Target Species: Setosa, Versicolor, and Virginica.

## Implementation Steps
**Data Loading**: Imported the Iris dataset using sklearn.datasets.
**Split Ratio Analysis**: Experimented with test sizes of 20%, 50%, and 80% to observe changes in accuracy.
**Stratification**: Used stratify=y during the train_test_split to ensure an equal representation of 15 samples per class in the test set.
**Model Training**: Trained a DecisionTreeClassifier with random_state=42 for reproducible results.
**Manual Verification**: Manually calculated Precision, Recall, and F1-score to verify the internal logic of the inbuilt classification report.

Model Results
The model demonstrated high predictive performance across different species:
. **Overall Accuracy**: 0.93 (at 30% test split).
. **Setosa**: Achieved a perfect 1.0000 F1-score.
. **Versicolor**: Precision of 1.0000 and Recall of 0.8000.
. **Virginica**: Precision of 0.8333 and Recall of 1.0000

Key Finding: Larger training sets (80/20 split) generally provided the highest accuracy (1.0000).

## Installation & Usage
. Clone this repository to your local machine.
. Ensure you have the following Python libraries installed:
. Bash
  pip install pandas numpy matplotlib scikit-learn
. Run the Python script or Notebook to see the Decision Tree Visualization, which partitions the feature space based on petal and sepal cuts.

