# Does a model trained on hotline data work elsewhere?

This project tests whether a machine learning model that tells forced labour apart from sexual exploitation still works when the cases come from a different source.

I trained three models on human trafficking cases reported to a hotline. I then tested them on new hotline cases and on cases from organisations that worked with victims in person (case management).

## Results

| Model | Hotline | Case management | Case management, without age |
| --- | --- | --- | --- |
| Logistic Regression | 90.6% | 61.6% | 74.6% |
| Random Forest | 90.6% | 59.9% | 74.6% |
| Gradient Boosting | 90.6% | 73.3% | 74.6% |
| Always guess the more common type | 82.8% | 67.7% | 67.7% |

![Accuracy of the three models on hotline and case management data](accuracy.png)

All three models looked equally good on hotline data, but every one of them was worse on case management. They were wrong for about 60% of women in forced labour.

![Share of wrong predictions by gender and type of exploitation](errors.png)

Removing age raised the overall accuracy, but Logistic Regression then missed all 504 men in sexual exploitation. A better overall score can hide complete failure for a small group.

![Wrong predictions of Logistic Regression with and without age](age.png)

FL is forced labour, SE is sexual exploitation.

## Files

- `Project.ipynb`: the full analysis, with charts
- `report.pdf`: a written report with references
- `requirements.txt`: the Python libraries used

## Data

The project uses the Global K-anonymized Dataset (version of 15 July 2021) from the Counter Trafficking Data Collaborative. The data file is not included in this repository. It is described on the [CTDC website](https://www.ctdatacollaborative.org/dataset/global-k-anonymized-data-and-resources), where its terms of use also apply.

## How to run it

1. Get the dataset from CTDC and save it as `ctdc.xlsx` in the same folder as the notebook.
2. Install the libraries: `pip install -r requirements.txt`
3. Open `Project.ipynb` and run all cells.

## Limitations

The models used only gender, age group and citizenship, and were trained only on hotline data. The effect of age was found on the case management data itself, so it should be confirmed on another dataset. The data cover identified and reported cases and do not represent all victims.

## Author

Kristýna Slámová
