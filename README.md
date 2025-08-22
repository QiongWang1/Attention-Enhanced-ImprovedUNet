# Breast Ultrasound Semantic Segmentation

## Overview
Breast cancer is one of the most common causes of death among women worldwide.  
Early detection helps in reducing the number of early deaths.  
This project focuses on **Semantic Segmentation** of breast ultrasound images to classify tissues into three categories:

- **Normal**
- **Benign**
- **Malignant**

Breast ultrasound images, when combined with machine learning, can produce strong results for **classification, detection, and segmentation** of breast cancer.

---

## Dataset Description

- **Source**: [Dataset of breast ultrasound images](https://doi.org/10.1016/j.dib.2019.104863)  
  *Al-Dhabyani W, Gomaa M, Khaled H, Fahmy A. Dataset of breast ultrasound images. Data in Brief. 2020 Feb;28:104863.*

- **Year Collected**: 2018  
- **Patients**: 600 female patients (ages 25–75)  
- **Total Images**: 780 ultrasound scans  
- **Format**: PNG (average size 500 × 500 pixels)  
- **Ground Truth**: Each original image has a corresponding mask  
- **Classes**:
  - Normal
  - Benign
  - Malignant  

---

## Project Goal
The goal of this work is to build a **semantic segmentation pipeline** to automatically segment and classify breast ultrasound scans into the three target classes.

---

## Dataset Structure

Each subfolder contains a pair:  
- **X** = input ultrasound image  
- **Y** = ground truth segmentation mask  

---

## Tasks
- Preprocess ultrasound data  
- Train semantic segmentation model  
- Evaluate segmentation accuracy across 3 classes  
- Generate visualizations of segmentation results  



