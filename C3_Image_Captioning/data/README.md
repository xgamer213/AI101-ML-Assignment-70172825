# Dataset Access — Task C3: Flickr8k Image Captioning

- **Source:** Kaggle (`adityajn105/flickr8k`)
- **URL:** https://www.kaggle.com/datasets/adityajn105/flickr8k
- **Size:** 8,091 images × 5 captions each (40,455 captions total; ~1 GB)

## How to Download / Run

### Option 1: Kaggle Notebooks (Recommended — Free GPU + Direct Dataset)
1. Create a new Kaggle Notebook and set **Settings → Accelerator → GPU T4 x2** (or **P100**).
2. Click **Add Input** and search for `adityajn105/flickr8k`.
3. Upload `C3_notebook.ipynb`. The notebook automatically reads from `/kaggle/input/flickr8k/`.

### Option 2: Kaggle CLI (Local / Google Colab)
```bash
kaggle datasets download -d adityajn105/flickr8k --unzip -p data/
```
This extracts `Images/` and `captions.txt` into `C3_Image_Captioning/data/`. Do **not** commit `data/Images/` or `data/captions.txt` to GitHub.
