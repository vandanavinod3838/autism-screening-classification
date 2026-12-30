
# Autism Spectrum Disorder Screening for Children

A Mathematics of AI data project by Vandana Vinod and Serafima Lebedeva.
We compare three classifiers that predict ASD traits from screening data.

## Dataset
[Autistic Spectrum Disorder Screening Data for Children](https://doi.org/10.24432/C5659W),
Fadi Thabtah (2017), UCI Machine Learning Repository, CC BY 4.0.

- 292 records of app-based screening responses, with missing values
- 10 yes/no screening questions plus demographic and history features
- Target: ASD traits / no ASD traits

## Method
1. Preprocessing: binary encoding of two-category fields, label encoding
   of ethnicity, median imputation of missing ages
2. Correlation matrix analysis
3. Models (MATLAB):
   - Linear SVM (`fitcsvm`)
   - Logistic regression (`fitglm`, threshold 0.5)
   - Neural network (`fitcnet`, layers of 10 and 5, ReLU)
4. Evaluation: test accuracy, confusion matrices, 5-fold cross-validation

## Results

| Model               | Test accuracy | 5-fold CV mean |
|---------------------|---------------|----------------|
| SVM                 | 92.00%        | 93.22%         |
| Logistic regression | 92.16%        | 93.69%         |
| Neural network      | 95.43%        | 97.02%         |

The neural network scored highest on both measures.

## Limitations
This is a small, self-reported dataset, and the labels indicate screening
traits rather than a confirmed clinical diagnosis. The models are not a
diagnostic tool.
