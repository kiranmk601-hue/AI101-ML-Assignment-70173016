# AI-101 ML Assignment: Three Data Modalities

The University of Lahore | Department of Intelligent Systems | AI-101 Introduction to Artificial Intelligence (Fall 2026)
Instructor: Dr. Muhammad Awais

| Name | Roll No | Section |
|---|---|---|
| Kiran Sarwar | 70173016 | A |

Repository: https://github.com/kiranmk601-hue/AI101-ML-Assignment-70173016

## Graded tasks (one per pool)

| Pool | Task | Dataset | Notebook | Report |
|---|---|---|---|---|
| A (numerical) | **A1** Breast Cancer Diagnosis | Breast Cancer Wisconsin (Diagnostic), UCI id 17 | [A1_notebook.ipynb](A1_Breast_Cancer/A1_notebook.ipynb) | [70173016_A1_Report.pdf](A1_Breast_Cancer/report/70173016_A1_Report.pdf) |
| B (numerical + text) | **B3** Clothing Review Star Rating | Women's E-Commerce Clothing Reviews (Kaggle) | [B3_notebook.ipynb](B3_Clothing_Reviews/B3_notebook.ipynb) | [70173016_B3_Report.pdf](B3_Clothing_Reviews/report/70173016_B3_Report.pdf) |
| C (sequence-to-sequence) | **C3** Image Captioning | Flickr8k (Kaggle) | [C3_notebook.ipynb](C3_Image_Captioning/C3_notebook.ipynb) | [70173016_C3_Report.pdf](C3_Image_Captioning/report/70173016_C3_Report.pdf) |

Bonus tasks: none attempted.

## Main results (all numbers come from the notebooks)

| Task | Best model | Key test-set result |
|---|---|---|
| A1 | SVM (RBF), chosen by 5-fold CV recall | accuracy 0.9737, precision 1.0000, recall 0.9286, F1 0.9630, ROC-AUC 0.9927 (malignant = positive). Lowering the threshold to 0.40 gives recall 0.9524 at precision 0.9756 |
| B3 | Logistic Regression, balanced class weights | macro-F1 0.4838, accuracy 0.6341, ordinal MAE 0.4492. Text alone: macro-F1 0.4862. 3-class version: accuracy 0.8195, macro-F1 0.6555 |
| C3 | EfficientNet-B0 encoder + LSTM merge decoder, beam search k = 5 | BLEU-1 0.5808, BLEU-2 0.4080, BLEU-3 0.2782, BLEU-4 0.1875 |

## Repository structure

```
AI101-ML-Assignment-70173016/
|-- README.md
|-- AI_DISCLOSURE.md
|-- requirements.txt
|-- A1_Breast_Cancer/   (A1_notebook.ipynb, report/, figures/, data/README.md)
|-- B3_Clothing_Reviews/ (B3_notebook.ipynb, report/, figures/, data/README.md)
`-- C3_Image_Captioning/ (C3_notebook.ipynb, report/, figures/, data/README.md)
```

Each `report/` folder holds the 2-page report PDF and its LaTeX source in `report/source/`.

## How to run

1. Open a notebook in Google Colab (or Jupyter with Python 3.11) and install the packages: `pip install -r requirements.txt`.
2. Run the notebook from top to bottom (Runtime -> Restart and run all). Random seed: 42 in every notebook.
3. Data:
   - **A1:** nothing to download, the data loads with `sklearn.datasets.load_breast_cancer()`.
   - **B3:** download the CSV from Kaggle (`nicapotato/womens-ecommerce-clothing-reviews`) and upload it to the Colab session, as described in `B3_Clothing_Reviews/data/README.md`.
   - **C3:** the notebook downloads Flickr8k with `kagglehub` (`adityajn105/flickr8k`). A GPU runtime (T4) is recommended.
4. Datasets and model files are not committed to this repository.

## Platform and hardware

- A1 and B3: Google Colab (CPU is enough).
- C3: Google Colab, Tesla T4 GPU. Feature extraction took 82 s (ResNet-50) and 52 s (EfficientNet-B0); training took 31 s and 25 s.

## AI use

I used Claude (Anthropic) for help with explaining the tasks, writing and debugging notebook code, and drafting the reports. Details are in [AI_DISCLOSURE.md](AI_DISCLOSURE.md) and at the end of every report.
