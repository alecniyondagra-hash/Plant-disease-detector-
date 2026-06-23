# Plant Disease Detection

A beginner-level deep learning project that classifies plant leaf images as healthy or diseased. Built as a learning demo using transfer learning with MobileNetV2.

There is no dashboard or web interface. Everything runs inside a single Jupyter notebook in Google Colab — imports, training, testing, and prediction are all included in the notebook cells.

---

## Overview

This project was built to explore image classification using a pre-trained model. It takes a plant leaf image as input and predicts whether the plant is healthy or affected by a disease.

- Uses MobileNetV2 as the base model (pre-trained on ImageNet)
- Fine-tuned on a plant disease image dataset
- Training and testing are both handled inside the same notebook

---

## How to Run

1. Download the `.ipynb` file from this repo
2. Go to [Google Colab](https://colab.research.google.com) and upload the file
3. Download the dataset (recommended: [PlantVillage on Kaggle](https://www.kaggle.com/datasets/abdallahalidev/plantvillage-dataset)) and upload it to your Google Drive
4. In the notebook, update the dataset path to match where you uploaded it:
   ```python
   dataset_path = '/content/drive/MyDrive/your-dataset-folder/'
   ```
5. Run all cells from top to bottom — everything else is handled automatically

---

> **Note:** This notebook was built and tested specifically on Google Colab. Running it in a different environment such as Kaggle or a local machine will require changes to file paths and possibly library versions.

---

## Tech Stack

- Python
- TensorFlow, Keras
- MobileNetV2 (transfer learning)
- Google Colab

---

## Purpose

This is a learning and demo project. The goal was to understand how transfer learning works in practice and how to apply it to an image classification problem.
