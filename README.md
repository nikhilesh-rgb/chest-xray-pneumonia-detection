# Chest X-Ray Pneumonia Detection

A CNN-based image classification project to detect pneumonia from chest X-ray images.

**Student:** Nikhilesh Krishnamurthy Iyer  
**Matriculation ID:** 52900545  
**Course:** Machine Learning  

---

## Dataset
- **Source:** [Kaggle - Chest X-Ray Images (Pneumonia)](https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia)
- 5,863 JPEG images, 2 classes: NORMAL and PNEUMONIA
- Split: 5,216 train / 16 val / 624 test

---

## Models

| Model | Test Accuracy | F1-Score |
|---|---|---|
| Custom CNN | 81.73% | 0.80 |
| VGG16 (Transfer Learning) | 87.82% | 0.87 |

---

## Results
- VGG16 outperforms the custom CNN across all metrics
- Pneumonia recall of 99% with VGG16 — catches almost all pneumonia cases
- Training used data augmentation to handle class imbalance

---

## Repository Structure
├── output_figures/

│   ├── accuracy_loss_curves.png

│   ├── confusion_matrix_cnn.png

│   └── confusion_matrix_vgg16.png

├── notebook.ipynb

└── README.md
## Links
- [Kaggle Notebook](https://www.kaggle.com/code/nikhileshiyer5/notebookf9e0c43bf4)
- [Overleaf Report](https://www.overleaf.com/read/qngxtjcnnynb#eef85c)
