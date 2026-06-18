# Brain Tumor MRI Detection using Deep Learning

## Overview

A deep learning-based web application for automated brain tumor classification from MRI scans. The system accepts an MRI image as input and predicts the tumor category using a trained Convolutional Neural Network (CNN). The application is deployed through a Flask-based interface for real-time inference.

### DATA
<img width="1490" height="683" alt="MRI_images" src="https://github.com/user-attachments/assets/6b3395c8-5997-4e9f-b1af-b83e5e5cd237" />

---

### Tumor Categories
- Glioma
- Meningioma
- Pituitary Tumor
- No Tumor

---

## Key Features

- MRI image upload and preprocessing
- Deep learning-based tumor classification
- Real-time prediction through a Flask web interface
- Clean and responsive user interface
- Sample MRI scans included for testing

---

## System Workflow

```text
MRI Scan
   ↓
Image Preprocessing
   ↓
CNN Model Inference
   ↓
Tumor Classification
   ↓
Result Display
```

---

## Tech Stack

| Component | Technology |
|------------|------------|
| Language | Python |
| Deep Learning | TensorFlow / Keras |
| Image Processing | OpenCV, NumPy |
| Backend | Flask |
| Frontend | HTML, CSS, Bootstrap |

---

## Project Structure

```text
Brain_Tumor_MRI/
│
├── Models/
│   └── model.h5
│
├── static/
├── templates/
├── sample MRI Images/
│
├── main.py
├── requirements.txt
├── README.md
└── .gitignore
```

---

## Installation

### Clone Repository

```bash
git clone https://github.com/BarnaliBhowmik/Brain_Tumor_MRI.git
cd Brain_Tumor_MRI
```

### Create Virtual Environment

```bash
python -m venv venv
```

### Activate Environment

#### Windows

```bash
venv\Scripts\activate
```

#### Linux / MacOS

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run Application

```bash
python main.py
```

---

## Model File

The trained model file (`model.h5`) is not included in this repository because it exceeds GitHub's file size limit.

Place the downloaded file inside:

```text
Models/model.h5
```

---

## Results

### Training & Value Plotting

<img width="792" height="393" alt="train value_MRI" src="https://github.com/user-attachments/assets/21412626-cad6-434c-a5e6-f119ef10559c" />

### Model Confusion Plot

<img width="649" height="547" alt="confusionMatrix_MRI" src="https://github.com/user-attachments/assets/9e074fd1-824c-4348-8036-03aca84c2422" />

### ROC Curve Plot

<img width="846" height="701" alt="ROCcurve_MRI" src="https://github.com/user-attachments/assets/80c99356-6c04-4e82-ba05-6825e71d3600" />

---

## Project Demonstration

### Interface

<img width="1312" height="897" alt="Screenshot 2026-06-17 143815" src="https://github.com/user-attachments/assets/4f0dcfce-5c2a-43ee-becf-10e2d3a0739e" />

### Video Demonstration

https://drive.google.com/file/d/1oL_q2Fiun9QumoEGaWCMT6inu-DWM0bR/view?usp=sharing

---

## Technical Challenge & Debugging Insight

### Problem Encountered

During deployment, the application occasionally displayed an incorrect tumor type label (for example, **Pituitary** instead of **Glioma**) even though the model's numerical prediction was correct.

### Root Cause

The label mapping used during inference was hardcoded:

```python
class_labels = ['glioma', 'meningioma', 'notumor', 'pituitary']
```

However, the model was trained using labels generated dynamically from:

```python
os.listdir(train_dir)
```

This created a mismatch between:

- Training label order
- Inference display label order

As a result, predictions were mapped to incorrect class names.

### Solution

The label generation was modified to use the same ordering strategy employed during training:

```python
class_labels = sorted(os.listdir(train_dir))
```

This ensured consistency between the training and inference pipelines and eliminated label mismatches.

### Key Learning

A machine learning model can produce correct predictions while still displaying incorrect results if class-index mappings are inconsistent.

This project reinforced the importance of maintaining identical preprocessing and label-mapping pipelines throughout model development, evaluation, and deployment.

---

## Future Improvements

- Grad-CAM based explainable AI visualization
- Brain tumor segmentation before classification
- 3D MRI volume analysis
- Integration with ITK-SNAP and 3D Slicer
- Cloud deployment for remote access
- Model performance benchmarking on public datasets

---
