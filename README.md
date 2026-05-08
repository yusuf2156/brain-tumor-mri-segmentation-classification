# Brain Tumor Classification and Segmentation on Multimodal MRI

This repository contains the final materials for a CS 464 machine learning project on brain tumor segmentation and classification using multimodal MRI scans.

The project builds an end-to-end educational/research pipeline around the BraTS 2021 Task 1 dataset. The workflow includes MRI preprocessing, patient-level train/validation/test splitting, 2D U-Net based tumor subregion segmentation, tumor patch extraction, and classification experiments using a modified ResNet-18 model and a Random Forest baseline.

## Visual Overview

### Preprocessed MRI Modalities

The model uses four MRI modalities, stacked as channels, together with the expert segmentation mask.

![Preprocessed multimodal MRI sample](assets/preprocessed_mri_modalities.png)

### U-Net Segmentation Predictions

The segmentation stage compares FLAIR input slices, ground-truth masks, and predicted masks.

![U-Net segmentation predictions](assets/unet_segmentation_predictions.png)

### Tumor Patch Extraction

Predicted tumor masks are used to crop and resize tumor-centered regions for downstream classification.

![Tumor extraction pipeline](assets/tumor_extraction_pipeline.png)

### ResNet-18 Classification Evaluation

The modified ResNet-18 classifier is evaluated with count-based and normalized confusion matrices.

![ResNet confusion matrix](assets/resnet_confusion_matrix.png)

## Project Pipeline

1. Load BraTS 2021 MRI volumes in NIfTI format.
2. Use the four MRI modalities: T1, T1ce, T2, and FLAIR.
3. Remap BraTS label 4 to label 3 for a contiguous label space.
4. Normalize each modality using non-zero voxels.
5. Convert 3D volumes into 2D axial slices.
6. Train a 2D U-Net for multiclass segmentation.
7. Extract tumor-centered patches from predicted masks.
8. Train and compare a modified ResNet-18 classifier and a Random Forest classifier.

## Repository Contents

```text
notebooks/
  final_pipeline.ipynb
assets/
  preprocessed_mri_modalities.png
  unet_segmentation_predictions.png
  tumor_extraction_pipeline.png
  resnet_confusion_matrix.png
report/
  Brain_Tumor_Final_Report.pdf
presentation/
  Brain_Tumor_Presentation.pdf
requirements.txt
.gitignore
```

## Dataset

The project uses the BraTS 2021 Task 1 dataset:

https://www.kaggle.com/datasets/dschettler8845/brats-2021-task1

The dataset is not included in this repository because it is large and should be downloaded directly from Kaggle according to its terms.

## Models

- **2D U-Net** for tumor subregion segmentation.
- **Modified ResNet-18** for downstream patch-level classification.
- **Random Forest** as a classical machine learning baseline.

## Notes

This is an educational machine learning project and is not a clinical diagnostic tool. The code and results are intended for academic learning, experimentation, and project demonstration only.

## Team

Project team members:

- Yusuf Çoban
- Mehreen Irfan
- Tuna Pulak
- Burak Kagan Gur
- Yiğit Eyi
