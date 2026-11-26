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

| Pool | Task ID | Task Title | Notebook | Report PDF |
| :--- | :--- | :--- | :--- | :--- |
| **Pool A (Numerical)** | **A1** | Breast Cancer Diagnosis from Cell-Nucleus Measurements | [`A1_notebook.ipynb`](A1_Breast_Cancer/A1_notebook.ipynb) | [`70172825_A1_Report.pdf`](A1_Breast_Cancer/report/70172825_A1_Report.pdf) |
| **Pool B (Numerical + Text)** | **B1** | Detecting Fraudulent Job Postings | [`B1_notebook.ipynb`](B1_Fake_Job_Postings/B1_notebook.ipynb) | [`70172825_B1_Report.pdf`](B1_Fake_Job_Postings/report/70172825_B1_Report.pdf) |
| **Pool C (Seq2Seq)** | **C3** | Image Captioning with a CNN Encoder and an LSTM Decoder | [`C3_notebook.ipynb`](C3_Image_Captioning/C3_notebook.ipynb) | [`70172825_C3_Report.pdf`](C3_Image_Captioning/report/70172825_C3_Report.pdf) |

## Repository Structure

```text
AI101-ML-Assignment-70172825/
├── README.md
├── AI_DISCLOSURE.md
├── requirements.txt
├── .gitignore
├── A1_Breast_Cancer/
│   ├── A1_notebook.ipynb
│   ├── data/README.md
│   ├── figures/
│   └── report/
│       ├── 70172825_A1_Report.pdf
│       └── source/
├── B1_Fake_Job_Postings/
│   ├── B1_notebook.ipynb
│   ├── data/README.md
│   ├── figures/
│   └── report/
│       ├── 70172825_B1_Report.pdf
│       └── source/
└── C3_Image_Captioning/
    ├── C3_notebook.ipynb
    ├── data/README.md
    ├── figures/
    └── report/
        ├── 70172825_C3_Report.pdf
        └── source/
```

## How to Run

1. **Environment Setup (Python 3.11 / `ai-lab`):**
   ```bash
   python -m venv venv
   # Windows PowerShell:
   .\venv\Scripts\Activate.ps1
   # Linux/macOS:
   # source venv/bin/activate
   pip install -r requirements.txt
   ```
2. **Download Datasets:** Follow instructions in each task's `data/README.md` (`A1` loads directly via `scikit-learn`; `B1` and `C3` use Kaggle datasets).
3. **Run Notebooks:** Open and run each notebook top-to-bottom (`jupyter notebook`), or run `C3_notebook.ipynb` on Kaggle/Colab with a T4/P100 GPU.
