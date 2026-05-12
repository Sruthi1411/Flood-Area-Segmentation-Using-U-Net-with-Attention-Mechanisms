<div align="center">

# Flood Area Segmentation using U-Net with Attention Mechanisms

### Deep Learning-Based Flood Region Detection and Segmentation

> 📄 For a detailed explanation of the workflow, architecture, implementation, and results, please refer to the project report included in this repository.

</div>

---

# Overview

This project focuses on flood area segmentation using a customized **Attention U-Net** architecture. The model performs **binary semantic segmentation** to identify flood-affected regions from real-world flood images.

Attention mechanisms are integrated into the U-Net framework to improve focus on critical flood regions and enhance segmentation accuracy.

---

# Objectives

- Detect and segment flood-affected areas
- Improve segmentation accuracy using Attention Gates
- Generate overlay and heatmap visualizations
- Support disaster management and flood analysis systems

---

# Dataset

The dataset used for this project is publicly available on Kaggle:

🔗 https://www.kaggle.com/datasets/faizalkarim/flood-area-segmentation

The dataset contains:
- Flood images
- Binary segmentation masks
- Metadata mapping images to masks

The masks were manually annotated using Label Studio.
---

# Model Architecture

The project uses:

- Encoder Blocks
- Attention Gates
- Decoder Blocks
- Skip Connections
- Binary Segmentation Output Layer

### Workflow

```text
Input Image
     ↓
Encoder
     ↓
Attention U-Net
     ↓
Decoder
     ↓
Flood Segmentation Mask
```

---

# Techniques Used

- Image preprocessing and normalization
- Data augmentation
- U-Net segmentation architecture
- Attention mechanisms
- Binary Cross Entropy Loss
- Adam optimizer
- Heatmap and overlay visualization

---

# Repository Structure

```bash
├── flood_segmentation.ipynb
├── dataset/
├── README.md
```

---

# Technologies Used

- Python
- TensorFlow / Keras
- OpenCV
- NumPy
- Matplotlib
- Jupyter Notebook

---

# Installation

Clone the repository:

```bash id="1d6dkf"
git clone https://github.com/your-username/Flood-Area-Segmentation-U-Net.git
```

Install dependencies:

```bash id="x3m32r"
pip install -r requirements.txt
```

---

# Usage

Launch Jupyter Notebook:

```bash id="r03kzb"
jupyter notebook
```

Run:

```text id="xqkt6u"
flood_segmentation.ipynb
```



# Applications

- Flood monitoring
- Disaster management
- Satellite image analysis
- Environmental risk assessment

---


---

# License

This project is intended for academic and research purposes.
