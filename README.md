# PRCP-1001: Rice Leaf Disease Classification

Multi-class classification of rice leaf diseases (**Bacterial leaf blight**, **Brown spot**, and **Leaf smut**) built in Jupyter Notebook (`PRCP-1001-RiceLeaf.docx.ipynb`) for Capstone Project `PRCP-1001`.

## 1. Problem Statement & Dataset
* **Classes (119 valid RGB images total):**
  * **Bacterial leaf blight:** 40 images
  * **Brown spot:** 40 images
  * **Leaf smut:** 39 images
* **Source Archive:** `https://d3ilbtxij3aepc.cloudfront.net/projects/CDS-Capstone-Projects/PRCP-1001-RiceLeaf.zip`

## 2. Approach & Pipeline
1. **Exploratory Data Analysis (EDA):** Checked class distribution, image dimensions, aspect ratios, RGB channel summaries, and sample leaf visuals.
2. **Train / Validation Split & Data Augmentation:** Applied a stratified 80/20 split (**95 training** and **24 validation** images), resized inputs to `128x128` RGB, and generated **6x augmented training variants** (horizontal flip, vertical flip, `±20°` rotations, and central crop/zoom), expanding the training set from **95** to **570** samples.
3. **Feature Engineering:** Extracted **435 features** per image combining an `8x8` spatial RGB grid (means and standard deviations), 16-bin per-channel color histograms, and horizontal/vertical intensity gradient and texture statistics.
4. **Model Training & Evaluation:** Trained and evaluated multiple classifiers across plain and augmented datasets using validation accuracy, precision, recall, F1-score, and a confusion matrix.

## 3. Model Comparison Results
| Model | Train Samples | Validation Accuracy (%) |
| :--- | :---: | :---: |
| **Random Forest (Augmented)** | **570** | **91.67%** |
| Logistic Regression (Plain) | 95 | 87.50% |
| Logistic Regression (Augmented) | 570 | 83.33% |
| SVM RBF (Plain) | 95 | 83.33% |
| Neural Net MLP (Augmented) | 570 | 79.17% |
| SVM RBF (Augmented) | 570 | 75.00% |

### Best Model Summary — `Random Forest (Augmented)`
* **Overall Validation Accuracy:** `91.67%` (22 / 24 correct)
* **Macro Averages:** Precision `0.93`, Recall `0.92`, F1-Score `0.92`
* **Per-Class F1-Scores:** `Leaf smut` (`1.00`), `Bacterial leaf blight` (`0.89`), `Brown spot` (`0.86`)

## 4. Production Recommendation
* **Recommended Model:** **Random Forest (Augmented)**
* **Why:** Achieves the highest validation accuracy (`91.67%`) and balanced macro F1 (`0.92`), runs quickly on standard CPUs without requiring GPU hardware at inference time, and generalizes well across augmented leaf orientations and framing.

## 5. Challenges Faced & Mitigations
* **Small Dataset Size (119 Images):** Mitigated with stratified splitting and 6x data augmentation (`570` training samples).
* **Varying Image Dimensions & Backgrounds:** Mitigated with uniform resizing and scale-invariant spatial grid, color histogram, and gradient features.
* **Visual Overlap Between `Brown spot` and `Bacterial leaf blight`:** Two `Brown spot` validation images were predicted as `Bacterial leaf blight`; adding finer local lesion texture features and collecting more field samples per class can improve separation further.

## 6. Repository Contents
* `PRCP-1001-RiceLeaf.docx.ipynb` — Complete Jupyter Notebook containing EDA, data augmentation, model training/comparison, evaluation metrics, and written reports.
