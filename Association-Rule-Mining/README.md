# BBC 2405 – Module 7: Mining Frequent Patterns, Associations and Correlations

**Group 2 | Business Data Mining and Warehousing**

This repository contains the group's Jupyter notebook for analysing market-basket transactions using frequent-itemset mining and association-rule techniques.

## Project overview

The notebook uses the `duka_baskets.csv` dataset, which contains 2,000 shop receipts. Each receipt has an identifier and a semicolon-separated list of purchased products.

The analysis demonstrates how a shop can identify products that frequently occur together and use those patterns to inform decisions such as shelf arrangement, product bundles, promotions and stock planning.

## Contents

- `Module_7_Colab_Simple_File_Load.ipynb` – integrated analysis notebook designed to run in Google Colab.
- `duka_baskets.csv` – the dataset used by the notebook. Add this file to the repository if your group is permitted to share the assignment dataset.

## Analysis included

1. Dataset inspection, transaction preparation and one-hot encoding.
2. Product-frequency analysis and visualisation.
3. A hand-worked Apriori example using the first 10 receipts.
4. FP-tree construction and a conditional pattern base.
5. Hand-worked association rules, including support, confidence and lift.
6. Full-dataset Apriori and FP-growth analysis at 5% minimum support.
7. Association-rule evaluation using lift, Kulczynski and imbalance ratio.
8. Chi-square testing and consideration of null transactions.
9. An extension using 2% minimum support, algorithm timing at 5%, 2% and 1%, and rules with Tea leaves as the consequent.
10. Evidence-based recommendations for a shop owner.

## Run the notebook in Google Colab

1. Open [Google Colab](https://colab.research.google.com/).
2. Select **File → Upload notebook** and upload `Module_7_Colab_Simple_File_Load.ipynb`.
3. In the Colab **Files** panel, upload `duka_baskets.csv` if it is not already available.
4. Confirm that the CSV is named exactly `duka_baskets.csv` and is in the Colab working directory (`/content`).
5. Select **Runtime → Run all**.
6. The notebook installs `mlxtend` in its setup cell. If Colab requests a runtime restart, restart and run the notebook again from the beginning.

The dataset is read using:

```python
df = pd.read_csv("duka_baskets.csv")
```

## Requirements

The notebook uses:

- Python
- pandas
- NumPy
- Matplotlib
- mlxtend
- SciPy

The setup cell installs `mlxtend`. Google Colab provides the other commonly used libraries in its standard Python environment.

## Important notes

- Run the notebook from top to bottom so that the shared variables and results are created in order.
- Execution times depend on the runtime environment; use the timings produced by your own Colab run in the final report and presentation.
- Review all outputs after running the notebook. The notebook should be tested from a fresh Colab runtime before final submission.
- Replace the `Member 1`, `Member 2`, etc. placeholders in the notebook with the actual group members' names.
- Association does not prove causation. Treat business recommendations as ideas to test and measure, not guaranteed outcomes.
- Do not upload the dataset publicly unless your group has permission to share it.

## Academic context

**Course:** BBC 2405 – Business Data Mining and Warehousing  
**Module:** 7 – Mining Frequent Patterns, Associations and Correlations  
**Group:** 2

---

*Prepared as a group coursework project. Update this README with the final group member names and any required institutional details before submission.*
