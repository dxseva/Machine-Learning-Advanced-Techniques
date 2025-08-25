# Machine-Learning-Advanced-Techniques
A comprehensive machine learning project demonstrating advanced Python techniques for data science applications. This project covers regularization, hyperparameter optimization, evaluation metrics, ensemble methods, and production-ready code organization using object-oriented programming principles.

<br>

## What This Project Does

This project implements advanced machine learning workflows to predict weekday patterns from commit data using **user ID**, **lab name**, **trial count**, and **commit hour** features.<br><br>

The implementation progresses from basic regularization techniques to production-ready pipeline architecture.

<br>

## Files in src Directory

- **`regularization.ipynb`**<br>
&nbsp;&nbsp;&nbsp;&nbsp;Implements L1 and L2 regularization for logistic regression and tree-based models, demonstrating overfitting prevention techniques

- **`gridsearch.ipynb`**<br>
&nbsp;&nbsp;&nbsp;&nbsp;Automates hyperparameter optimization using [GridSearchCV](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.GridSearchCV.html) with cross-validation

- **`metrics.ipynb`**<br>
&nbsp;&nbsp;&nbsp;&nbsp;Comprehensive evaluation using precision, recall, F1-score, ROC curves, and AUC metrics beyond basic accuracy

- **`ensembles.ipynb`**<br>
&nbsp;&nbsp;&nbsp;&nbsp;Combines multiple models using voting classifiers, bagging, and stacking techniques

- **`pipelines.ipynb`**<br>
&nbsp;&nbsp;&nbsp;&nbsp;Production-ready implementation using scikit-learn pipelines and object-oriented design patterns

<br>

## Key Techniques

- **Regularization**<br>
&nbsp;&nbsp;&nbsp;&nbsp;Using [sklearn.linear_model](https://scikit-learn.org/stable/modules/linear_model.html) with L1/L2 penalty parameters for feature selection and overfitting prevention

- **Cross-validation**<br>
&nbsp;&nbsp;&nbsp;&nbsp;With [GridSearchCV](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.GridSearchCV.html) for systematic hyperparameter optimization

- **ROC curve analysis**<br>
&nbsp;&nbsp;&nbsp;&nbsp;Using [sklearn.metrics.roc_curve](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.roc_curve.html) for threshold optimization

- **Ensemble methods**<br>
&nbsp;&nbsp;&nbsp;&nbsp;Including [VotingClassifier](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.VotingClassifier.html) and [BaggingClassifier](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.BaggingClassifier.html)

- **Pipeline architecture**<br>
&nbsp;&nbsp;&nbsp;&nbsp;Using [sklearn.pipeline.Pipeline](https://scikit-learn.org/stable/modules/generated/sklearn.pipeline.Pipeline.html) for reproducible workflows

<br>

## Technologies and Libraries

- **[scikit-learn 0.23.1](https://scikit-learn.org/)**<br>
&nbsp;&nbsp;&nbsp;&nbsp;Core machine learning algorithms and utilities

- **[tqdm 4.46.1](https://tqdm.github.io/)**<br>
&nbsp;&nbsp;&nbsp;&nbsp;Progress tracking for long-running operations

- **[Jupyter Notebook](https://jupyter.org/)**<br>
&nbsp;&nbsp;&nbsp;&nbsp;Interactive development environment

- **[pandas](https://pandas.pydata.org/)**<br>
&nbsp;&nbsp;&nbsp;&nbsp;Data manipulation and analysis

- **[numpy](https://numpy.org/)**<br>
&nbsp;&nbsp;&nbsp;&nbsp;Numerical computing foundation

<br>

## Project Structure
```
├── src/
│   ├── ex00/
│   ├── ex01/
│   ├── ex02/
│   ├── ex03/
│   └── ex04/
├── data/
└── README.md
```
**`src/`** - Contains all exercise implementations organized by topic<br><br>
**`data/`** - Stores datasets and model outputs for reproducible results<br><br>
**`ex00/ through ex04/`** - Individual exercise directories containing focused implementations of specific machine learning concepts

<br>

The [`src/`](src/) directory organizes each advanced technique into separate modules, allowing for focused study and implementation of specific machine learning concepts.<br><br>

The [`data/`](data/) directory maintains all datasets and intermediate results for consistent experimentation across different approaches.
