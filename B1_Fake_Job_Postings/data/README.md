# Dataset Access — Task B1: Real or Fake Job Posting Prediction (EMSCAD)

- **Source:** Kaggle (`shivamb/real-or-fake-fake-jobposting-prediction`)
- **URL:** https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction
- **File:** `fake_job_postings.csv` (17,880 postings × 18 columns; 866 fraudulent ≈ 4.84%)

## How to Download

### Option 1: Kaggle CLI (Local)
1. Place your Kaggle API token at `~/.kaggle/kaggle.json` (on Windows: `%USERPROFILE%\.kaggle\kaggle.json`).
2. Run from `B1_Fake_Job_Postings/`:
   ```bash
   kaggle datasets download -d shivamb/real-or-fake-fake-jobposting-prediction --unzip -p data/
   ```
   This places `fake_job_postings.csv` inside `B1_Fake_Job_Postings/data/`.

### Option 2: Manual Download
1. Download the dataset ZIP from the Kaggle URL above.
2. Extract `fake_job_postings.csv` into `B1_Fake_Job_Postings/data/`.

### Option 3: Kaggle Notebooks
Attach `shivamb/real-or-fake-fake-jobposting-prediction` via **Add Input**; the notebook automatically detects `/kaggle/input/real-or-fake-fake-jobposting-prediction/fake_job_postings.csv`.
