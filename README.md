# 🔬 Semantic Segmentation of CFRP Micrographs using U-Net

## Overview

This project focuses on **semantic segmentation of Carbon Fiber Reinforced Polymer (CFRP) micrographs** using deep learning techniques.

The objective was to develop an automated segmentation system capable of performing **pixel-wise classification** of microscopic composite material structures into multiple semantic classes.

The project involved:
- Manual annotation of microscopy images
- Dataset preparation and patch extraction
- Deep learning model development
- Semantic segmentation using U-Net
- Quantitative and qualitative evaluation of segmentation performance

The work demonstrates the application of computer vision and deep learning techniques in **materials science**, **microscopy image analysis**, and **automated composite material inspection**.

---

# 🧪 Problem Statement

High-resolution CFRP micrographs contain complex microstructural patterns that are difficult and time-consuming to analyze manually.

The goal of this project was to automatically identify and segment different material phases within microscopy images using semantic segmentation.

The segmentation system classifies each pixel into one of four classes:

| Class | Description |
|---|---|
| 0° Fiber | Horizontally aligned carbon fibers |
| 90° Fiber | Vertically aligned carbon fibers |
| Resin | Resin matrix regions |
| Other | Cracks, defects, and miscellaneous structures |

The dataset and project requirements were provided as part of the FPDS Final Project. :contentReference[oaicite:0]{index=0}

---

# 🖼️ Dataset Preparation

The dataset consisted of:
- 3 high-resolution microscopy images
- Corresponding semantic annotations
- Pixel-wise class labels

Due to the extremely large image resolution, the dataset required specialized preprocessing and patch-based handling.

---

# ✍️ Data Annotation

Manual semantic annotation was performed using:

- **Fiji**
- **Labkit plugin**

The annotation process involved:
- labeling fiber orientations,
- resin regions,
- defects,
- and background structures.

To avoid memory limitations during annotation, the high-resolution images were divided into smaller sections before labeling. :contentReference[oaicite:1]{index=1}
# 📊 Data Characteristics & Preprocessing

## Dataset Characteristics

The CFRP micrograph dataset presented several challenging properties:

- 0° Fiber and 90° Fiber classes dominated the dataset
- The Other class was significantly under-sampled
- Strong visual overlap existed between the Resin and Other classes
- High-resolution microscopy images required patch-based processing

These characteristics introduced:
- class imbalance challenges,
- boundary ambiguity,
- and fine-grained segmentation difficulties.

## Preprocessing Pipeline

The preprocessing workflow included:

- Image normalization
- One-hot encoding of segmentation masks
- Patch-wise extraction of `512 × 512` RGB samples
- Mask-image synchronization
- Border-aware patch generation
- Dataset consolidation across multiple annotated samples

The patch-based approach enabled efficient GPU memory usage while preserving fine microstructural details.

---

# 🧠 Methodology

A U-Net-based encoder-decoder segmentation architecture with skip connections was implemented for semantic segmentation of CFRP micrographs.

## Architecture Design

The model included:

### Encoder
- Hierarchical feature extraction
- Convolutional blocks
- Downsampling operations

### Decoder
- Upsampling layers
- Spatial reconstruction
- Fine-grained segmentation refinement

### Skip Connections
Skip connections preserved:
- boundary precision,
- structural continuity,
- and fine spatial information.

This was particularly important for:
- thin material boundaries,
- crack regions,
- and microstructural interfaces.

---

# 🧪 Experimental Setup

Multiple segmentation models were evaluated using different:
- annotation strategies,
- loss functions,
- and class weighting configurations.

## Models Evaluated

| Model | Annotation | Loss Function |
|---|---|---|
| M1 | Original | Cross Entropy + Dice + Boundary Loss |
| M2 | Original | Cross Entropy + Dice Loss |
| M3 | Re-annotated | Focal Loss + Dice Loss |

---

# 📈 Quantitative Results

| Model | Test Accuracy | Test Mean IoU |
|---|---|---|
| M1 | 0.66 | 0.48 |
| M2 | 0.52 | 0.38 |
| M3 | 0.74 | 0.46 |

## Key Observations

- Annotation quality significantly influenced segmentation performance
- Loss function selection had measurable impact on model generalization
- Boundary-aware losses improved structural segmentation quality
- Class imbalance affected segmentation consistency for underrepresented classes

The experiments demonstrated the importance of:
- high-quality annotations,
- robust loss design,
- and class-aware optimization strategies.

---

# 🔍 Performance Analysis

The segmentation models were evaluated using both quantitative and qualitative methods.

## Quantitative Evaluation

- Pixel Accuracy
- Mean Intersection over Union (Mean IoU)
- Class-wise segmentation comparison
- Confusion matrix analysis

## Qualitative Evaluation

- Overlay visualizations
- Boundary precision inspection
- Structural continuity assessment
- Fiber orientation segmentation quality

The qualitative analysis demonstrated strong preservation of:
- material boundaries,
- fiber orientation structures,
- and defect localization regions.

---

# 🏭 Industrial Applications

Semantic segmentation of CFRP micrographs has several important real-world applications:

- Fiber Volume Ratio Estimation
- Crack Detection
- Ply-Level Structural Analysis
- Composite Material Inspection
- Defect Localization
- Manufacturing Quality Control

This project demonstrates how deep learning can support automated analysis pipelines in materials engineering and industrial inspection systems.

---

# 🔬 Key Insights

This project highlights several important computer vision and deep learning concepts:

- Semantic segmentation for microscopy images
- U-Net encoder-decoder architectures
- Skip connection-based spatial preservation
- Patch-based learning for high-resolution imagery
- Boundary-aware loss optimization
- Class imbalance handling
- Industrial AI applications in materials science

The work demonstrates how deep learning can effectively perform fine-grained pixel-level analysis of complex composite material structures.

---

# 🏭 Real-World Applications

Potential applications of the segmentation system include:

- Fiber volume ratio estimation
- Crack detection
- Ply-level structural analysis
- Automated composite material inspection
- Defect localization
- Manufacturing quality control

Example application scenarios were provided in the project documentation. :contentReference[oaicite:4]{index=4}

---

# 🛠️ Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- OpenCV
- Matplotlib
- Fiji
- Labkit
- Jupyter Notebook

---

# 📂 Repository Structure

```bash
├── notebooks/
│   ├── Data_Preprocessing.ipynb
│   ├── U_Net_Training.ipynb
│   ├── Evaluation.ipynb
│   └── Final_Project.ipynb
├── data/
│   ├── raw_images/
│   ├── masks/
│   └── patches/
├── figures/
│   ├── predictions/
│   ├── overlays/
│   └── segmentation_results/
├── models/
│   └── unet_model.h5
├── README.md
└── requirements.txt
```

---

# 🔮 Future Improvements

Potential future extensions include:

- Attention U-Net architectures
- Transformer-based segmentation models
- Data augmentation pipelines
- Multi-scale segmentation
- Self-supervised representation learning
- 3D volumetric segmentation
- Real-time industrial deployment

---

# 📌 Conclusion

This project implemented a deep learning-based semantic segmentation system for automated analysis of CFRP micrographs.

Using a U-Net encoder-decoder architecture with skip connections, the model successfully performed pixel-wise classification of composite material structures while preserving fine-grained spatial information.

The project provided practical experience in:
- semantic segmentation,
- microscopy image analysis,
- patch-based deep learning pipelines,
- and materials science computer vision applications.

---

# 👨‍💻 Author

**Raj Mahadevwala**

Master’s Student – Data Science / AI  
Technical University of Braunschweig

