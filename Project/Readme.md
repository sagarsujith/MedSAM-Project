# Vessel Segmentation with Enhanced MedSAM

## Project Overview

This repository implements an enhanced version of the MedSAM model for vessel segmentation in medical images. Our enhancements include multi-prompt inputs and TransUNet-inspired multi-scale feature fusion to improve segmentation accuracy on vessel-like structures.

## Repository Structure

project/  
├── src/                    \# Source code  
│   ├── project.ipynb            \# Training script for EnhancedSamModel and U-Net baseline  
│   ├── project.html          
│  
├── data/  
│   ├── requirements.txt    \# Python dependencies  
│   ├── data.txt            \# Download links for DRIVE and TCIA datasets  
│   └── model.txt           \# Download links for pretrained model checkpoints  
├── doc/                    \# Documentation  
│   └── report.pdf          \# Final project report  
├── presentation/           \# Presentation slides and handout  
└── sources/                \# External sources and references

## Prerequisites

* Python 3.8+

* CUDA-enabled GPU (optional, for training/inference acceleration)

Install dependencies:

 pip install \-r data/requirements.txt

## Data Preparation

1. Download the DRIVE dataset from:

   * Link provided in `data/data.txt`

2. Download the TCIA CT Angiography dataset (subset) from:

   * Link provided in `data/data.txt`

Follow the folder layout in `data/`:

 data/  
├── DRIVE/                \# DRIVE fundus images and masks  
└── TCIA/                 \# TCIA axial slices and annotations

## Model Checkpoints

Pretrained and fine-tuned model weights can be downloaded from the links in `data/model.txt`. Place the `.pth` files under `checkpoints/medsam_enhanced/`.

## Implementation:

Run the Project IPYNB Cell by Cell

## Folder for Presentation

Slides and handouts are located in `presentation/`. The PDF handout is formatted with 4 or 6 slides per page as per guidelines.

## References

* Ma, J., He, Y., Li, F., Han, L., You, C., Wang, B. (2023). "Segment Anything in Medical Images."

* Chen, J., Lu, Y., Yu, Q., Luo, X., Adeli, E., Wang, Y., Lu, L., Yuille, A. L., Zhou, Y. (2022). "TransUNet: Transformers Make Strong Encoders for Medical Image Segmentation." arXiv:2207.08518.

* DRIVE dataset: [https://drive.grand-challenge.org/](https://drive.grand-challenge.org/)

* TCIA CT Angiography: [https://www.cancerimagingarchive.net/](https://www.cancerimagingarchive.net/)

