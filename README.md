# ANN Models for Text, Images, and Audio

**Author:** Kiran Asghar  
**Course:** Deep Learning, MSAI Semester 1

For this assignment, I built nine models in Google Colab. I used each dataset for three tasks: classification to predict a category, regression to predict a number, and clustering to group similar examples.

## Notebook

[View the code and results](ANN_Architecture_Assignment.ipynb)

## Datasets and test results

| Dataset | Classification accuracy | Regression mean absolute error | Clustering macro Jaccard |
| --- | --- | --- | --- |
| Women's E-Commerce Clothing Reviews | Product recommendation · 89.43% | Review rating · 0.6106 rating points | Product departments · 0.5174 |
| UTKFace | Under 18 or 18+ · 92.30% | Age estimation · 9.8631 years | Age groups · 0.2123 |
| RAVDESS Emotional Speech | Speech emotion · 34.17% | Recording duration · 0.4447 seconds | Emotion groups · 0.0825 |

Mean absolute error is the average size of a prediction error in the target's original unit. Macro Jaccard measures how closely the clusters overlap with the reference groups, giving each group equal weight.

## What I learned

- The image classifier reached 92.30% overall accuracy and correctly identified 64.88% of under-18 images. Checking recall for each class showed where the model struggled.
- Text clustering had the highest macro Jaccard score across the three datasets.
- For audio duration, predicting the same training-set median each time gave an average error of 0.2105 seconds. The neural network averaged 0.4447 seconds on the same test set.
