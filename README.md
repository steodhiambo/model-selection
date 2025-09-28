# Advanced Model Selection Techniques

This project contains implementations of advanced model selection techniques in machine learning, including:

## Exercises Completed

### Exercise 0: Environment and Libraries
- Created virtual environment `ex00` with Python >= 3.9
- Installed required libraries: pandas, numpy, jupyter, matplotlib, scikit-learn

### Exercise 1: K-Fold
- Implemented K-Fold cross-validation with 5-fold splits
- Created the specified dataset and confirmed the expected output format
- Demonstrated TRAIN and TEST indices for each fold

### Exercise 2: Cross Validation (k-fold)
- Used California Housing dataset with train/test split
- Implemented cross-validation using `cross_validate` with 10 folds
- Pipeline included SimpleImputer, StandardScaler, and LinearRegression
- Output scores, mean, and standard deviation as specified

### Exercise 3: GridsearchCV
- Applied GridSearchCV to Random Forest with California Housing dataset
- Searched hyperparameters: max_depth and n_estimators
- Used 5-fold cross-validation with MSE scoring
- Extracted best parameters and evaluated on test set

### Exercise 4: Validation Curve and Learning Curve
- Generated binary dataset with 100k samples and 30 features
- Created validation curve for max_depth parameter (1-20 range)
- Developed learning curve visualization with three plots:
  1. Learning curve showing training vs validation performance
  2. Scalability curve showing training time vs data size
  3. Performance curve showing accuracy vs training time
- Included model performance analysis and interpretation

## Requirements

- Python >= 3.9
- pandas
- numpy
- jupyter
- matplotlib
- scikit-learn

## Usage

1. Create the virtual environment:
```bash
conda create -n ex00 python>=3.9 pandas numpy jupyter matplotlib scikit-learn -y
```

2. Activate the environment:
```bash
conda activate ex00
```

3. Run any of the notebooks:
- `Notebook_ex01.ipynb` - K-Fold
- `Notebook_ex02.ipynb` - Cross Validation
- `Notebook_ex03.ipynb` - GridSearchCV

- `Notebook_ex04_complete.ipynb` - Validation and Learning Curves (with complete implementation)