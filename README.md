# AI-101 Machine Learning Assignment — Three Data Modalities

**Course:** Introduction to Artificial Intelligence (AI-101), Fall 2026  
**Instructor:** Dr. Muhammad Awais (AI Architect, Department of Intelligent Systems, The University of Lahore)

## Student Details

| Field | Details |
| :--- | :--- |
| **Name** | Ahmed Adnan |
| **Roll Number** | 70172825 |
| **Section** | C |
| **GitHub Username** | `xgamer213` |
| **Repository** | `https://github.com/xgamer213/AI101-ML-Assignment-70172825` |

## Graded Tasks Attempted (One per Pool)

| Pool | Task ID | Task Title | Notebook | 2-Page Report PDF | Key Verified Test Result |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Pool A (Numerical)** | **A1** | Breast Cancer Diagnosis from Cell-Nucleus Measurements | [`A1_notebook.ipynb`](A1_Breast_Cancer/A1_notebook.ipynb) | [`70172825_A1_Report.pdf`](A1_Breast_Cancer/report/70172825_A1_Report.pdf) | **SVM (RBF):** F1 `0.9630`, ROC-AUC `0.9927` (`0.9524` recall at `t=0.420`) |
| **Pool B (Numerical + Text)** | **B1** | Detecting Fraudulent Job Postings (EMSCAD) | [`B1_notebook.ipynb`](B1_Fake_Job_Postings/B1_notebook.ipynb) | [`70172825_B1_Report.pdf`](B1_Fake_Job_Postings/report/70172825_B1_Report.pdf) | **Linear SVM:** Fraud F1 `0.8710`, PR-AUC `0.9441` (vs. `0.8446` text, `0.4912` struct.) |
| **Pool C (Seq2Seq)** | **C3** | Image Captioning with a CNN Encoder and an LSTM Decoder | [`C3_notebook.ipynb`](C3_Image_Captioning/C3_notebook.ipynb) | [`70172825_C3_Report.pdf`](C3_Image_Captioning/report/70172825_C3_Report.pdf) | **EfficientNet-B0 Merge (Beam k=5):** BLEU-1 `0.6288`, BLEU-4 `0.2215` |

- **Overall Summary Report:** [`70172825_Overall_Final_Report.pdf`](70172825_Overall_Final_Report.pdf)
- **AI Use Disclosure:** [`AI_DISCLOSURE.md`](AI_DISCLOSURE.md)

## Repository Structure

```text
AI101-ML-Assignment-70172825/
├── README.md
├── AI_DISCLOSURE.md
├── 70172825_Overall_Final_Report.pdf
├── requirements.txt
├── .gitignore
├── A1_Breast_Cancer/
│   ├── A1_notebook.ipynb
│   ├── data/README.md
│   ├── figures/
│   └── report/
│       ├── 70172825_A1_Report.pdf
│       └── source/70172825_A1_Report.tex
├── B1_Fake_Job_Postings/
│   ├── B1_notebook.ipynb
│   ├── data/README.md
│   ├── figures/
│   └── report/
│       ├── 70172825_B1_Report.pdf
│       └── source/70172825_B1_Report.tex
└── C3_Image_Captioning/
    ├── C3_notebook.ipynb
    ├── data/README.md
    ├── figures/
    └── report/
        ├── 70172825_C3_Report.pdf
        └── source/70172825_C3_Report.tex
```

## How to Run

1. **Environment Setup (Python 3.11.9 / `ai-lab`):**
   ```bash
   python -m venv venv
   # Windows PowerShell:
   .\venv\Scripts\Activate.ps1
   # Linux/macOS:
   # source venv/bin/activate
   pip install -r requirements.txt
   ```
2. **Download Datasets:** Follow instructions in each task's `data/README.md` (`A1` loads directly via `scikit-learn`; `B1` and `C3` use Kaggle datasets). Datasets and cached `.npz`/`.pt` files are excluded via `.gitignore`.
3. **Run Notebooks:** Open and run each notebook top-to-bottom (`jupyter notebook`), with fixed `RANDOM_STATE = 42`.
