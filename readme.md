# Support Vector Regression (SVR)

This project demonstrates the implementation of **Support Vector Regression (SVR)** using Scikit-learn.

SVR is a regression algorithm from the Support Vector Machine (SVM) family that tries to fit the best line within a margin of tolerance.  
It works well for both linear and non-linear data using kernel functions.

---

## Dataset

Synthetic dataset with 1000 rows

Columns:
- Feature → input variable
- Target → output variable

---

## Steps Performed

1. Imported required libraries
2. Loaded dataset using pandas
3. Split data into training and testing sets
4. Applied StandardScaler (required for SVR)
5. Trained SVR model with RBF kernel
6. Predicted test values
7. Calculated R2 score

---

## Model Used

SVR (Support Vector Regression)

Kernel used: rbf


---

## Output

Example R2 Score:
0.89 (approx)


Score may vary due to random split.

---

## Requirements
pandas
numpy
scikit-learn


Install using:


pip install pandas numpy scikit-learn


---

## Author

Suraj Singh  
Machine Learning Practice Series