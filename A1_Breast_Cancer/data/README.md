# Dataset Access — Task A1: Breast Cancer Wisconsin (Diagnostic)

- **Source:** UCI Machine Learning Repository (ID 17) / `scikit-learn` built-in dataset
- **URL:** https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic
- **Size:** 569 samples × 30 numeric features (`malignant` = 212, `benign` = 357)
- **License:** CC BY 4.0 (UCI Machine Learning Repository)

## How to Load

No manual download is required. `A1_notebook.ipynb` loads the dataset directly via `scikit-learn`:

```python
from sklearn.datasets import load_breast_cancer
data = load_breast_cancer(as_frame=True)
```
