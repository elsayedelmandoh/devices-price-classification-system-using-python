# Devices Price Classification System using Python

Developed a Devices Price Classification System utilizing a pipeline that incorporates StandardScaler, SelectFromModel, and RandomForestClassifier, achieving an accuracy of approximately 93% in predicting device prices.

The system consists of two main components:

1. **Python Project**: Implements machine learning algorithms to predict device prices based on their characteristics.

## Table of Contents

1. [Project Description](#project-description)
2. [Modeling Steps](#modeling-steps)
    - [Data Preparing](#data-preparing)
    - [Evaluate Your Model](#evaluate-your-model)
    - [Optimize Your Model](#optimize-your-model)
3. [Kaggle Notebook](#kaggle-notebook)
4. [Testing](#testing)
5. [Contributing](#contributing)
6. [Author](#author)

## Project Description

The Python project is designed to predict device prices, allowing sellers to classify device prices based on their characteristics. It includes data preprocessing, exploratory data analysis (EDA), model training, and evaluation.

## Modeling Steps

### Data Preparing

1. **Load the Dataset**: Import the necessary libraries and load the training and testing datasets.
2. **EDA**: Perform exploratory data analysis to gain insights.
3. **Feature Scaling**: Normalize the features to improve model performance.
4. **Train-Test Split**: Split the data into training and validation sets.

### Evaluate Your Model

1. **Model Training**: Use a `RandomForestClassifier` for classification.
2. **Model Evaluation**: Evaluate using metrics like confusion matrix and classification report.

### Optimize Your Model

1. **Feature Selection**: Analyze feature importance and remove less important features.
2. **Hyperparameter Tuning**: Use `GridSearchCV` for hyperparameter tuning to optimize the model.

## Kaggle Notebook

Kaggle notebook: [device-price-band-random-forest](https://www.kaggle.com/code/elsayedelmandoh/device-price-band-random-forest) - the plain forest and the tuned pipeline retrained on one split, with the feature selection and grid search repeated, in a fresh Kaggle run.

## Testing

Perform predictions for 10 devices from the test dataset.

## Results

![Feature importance from the notebook's RandomForest run](images/feature-importance.png)

Feature importance from the notebook's `RandomForestClassifier` run on its own `train.csv` (2,000
devices, 20 features): `ram` carries about 0.47 of the importance, then `battery_power` at 0.08 and
the two pixel dimensions near 0.06 each. Validation accuracy is 0.89 on a 400-row holdout; the tuned
model the notebook reports at the end reaches 0.9275.

## Contributing

Contributions are welcome! If you have suggestions, improvements, or additional content to contribute, feel free to open issues, submit pull requests, or provide feedback. 

## Author

Elsayed Elmandoh - NLP/LLM Engineer - [elsayedelmandoh.github.io](https://elsayedelmandoh.github.io/)
