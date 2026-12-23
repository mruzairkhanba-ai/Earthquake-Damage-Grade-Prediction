# Earthquake Damage Grade Prediction Using Machine Learning

<p align="center">
  <img src="Earthquake.jpeg" 
       alt="Earthquake Damage Prediction Project"
       width="800">
</p>

## Project Overview

This project uses Machine Learning to predict earthquake-related building damage grades based on building characteristics.

A Random Forest Classifier is used to classify buildings into five damage categories (Grade 1 to Grade 5).

## Objectives

- Analyze earthquake-related building datasets.
- Explore building characteristics and damage patterns.
- Train a Random Forest classification model.
- Evaluate model performance.
- Identify important features influencing predictions.

## Datasets

The project uses five supplied CSV datasets:

- Building Structure
- Building Damage Assessment
- Building Ownership and Use
- Household Demographics
- Household Earthquake Impact

The documented modelling workflow uses building structure, damage assessment for target verification, and building ownership/use data.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook / Google Colab

## Model: Random Forest Classifier

### Final Experiment Results

| Evaluation Metric | Result |
|---|---:|
| Accuracy | 44.15% |
| Macro F1-Score | 0.4020 |
| Balanced Accuracy | 0.4176 |

### Important Features

1. Mud mortar stone superstructure
2. Mud mortar–Stone/Brick foundation
3. Building age
4. Plinth area
5. Building height

## Experiments

Two class-weighting experiments were compared:

- Experiment 1: `balanced_subsample`
- Experiment 2: `balanced`

Experiment 1 achieved a slightly higher accuracy and macro F1-score.

## Project Structure

- `data/` – Dataset files
- `notebooks/` – Jupyter notebooks
- `reports/` – Final PDF report
- `images/` – Exploratory analysis and model evaluation charts
- `src/` – Python source code

## Results and Limitations

The model achieved 44.15% accuracy. It performs better on some damage grades than others, particularly struggling to distinguish Grades 2 and 3.

The model is an educational and analytical project and should not be used as a standalone safety-critical building assessment tool.

## Author

Uzair Khan

## License

This project is licensed under the MIT License. See the LICENSE file for details.
