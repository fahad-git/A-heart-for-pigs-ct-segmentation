# A Heart for Pigs: Cardiac CT Segmentation

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![DOI](https://img.shields.io/badge/DOI-10.xxxx%2Fsdata.xxxxx-blue)](https://doi.org/10.xxxx/sdata.xxxxx)

**Official code repository for:**  
> Nordbø, Ø., Fahad, M., Sagevik, R., et al. (2025). *A spatially and temporally aligned contrast–non-contrast cardiac CT dataset of pigs*. **Scientific Data**.

---

## Overview

This repository provides the complete data preprocessing and model training pipeline for deep learning-based cardiac segmentation on **contrast-enhanced (CECT)** and **non-contrast (NCCT)** cardiac CT images of pigs using **nnU-Net** framework.

### Key Features
- **Spatially and temporally aligned** contrast and non-contrast CT scans
- **nnU-Net v2** based segmentation pipeline with automatic configuration
- Complete **data conversion and preparation** workflows
- **Reproducible** training and evaluation protocols
- Supports **multi-phase cardiac imaging** (10-11 cardiac phases)

---

## Dataset Description

The **AHeartForPigs** dataset contains cardiac CT scans from **10 pigs** (*Sus scrofa domesticus*) scanned repeatedly during growth (15–130 kg body weight).

### Technical Specifications

| Property | Value |
|----------|-------|
| **Scanner** | Canon Alphenix 4D CT (320-detector row) |
| **Voxel Spacing** | 0.78 × 0.25 × 0.78 mm³ |
| **Image Dimensions** | 512 × 640 × 512 voxels |
| **Modalities** | Contrast-enhanced (CECT) and Non-contrast (NCCT) |
| **Cardiac Phases** | 10–11 phases per acquisition |
| **Contrast Agent** | Iodinated intravenous contrast |
| **Format** | NIfTI (`.nii.gz`) |

### Data Availability
The dataset will be publicly available at **Zenodo** upon publication:  
🔗 [DOI: 10.xxxx/zenodo.AHeartForPigs](https://doi.org/10.xxxx/zenodo.AHeartForPigs) *(link will be activated upon publication)*

---

## Repository Structure

```
A-heart-for-pigs-ct-segmentation/
├── data_conversion_and_preparation/    # Data preprocessing notebooks
│   ├── Analyzing Images.ipynb
│   ├── CT_Data_Prep_Copy_Organize_Convert_Label_Align.ipynb
│   ├── CT_Experiments_Data_Preparation.ipynb
│   ├── Transform_Contrast_Label_To_Non-Contrast_Labels.ipynb
│   └── ...
├── nnUNet/                              # nnU-Net v2 framework (submodule)
│   ├── nnunetv2/
│   ├── documentation/
│   └── ...
├── LICENSE
└── README.md
```

---

## Installation

### Requirements
- **Python** ≥ 3.11
- **PyTorch** ≥ 2.0, < 2.9 (see [performance note](#known-issues))
- **CUDA** compatible GPU (recommended)
- **RAM**: ≥ 32 GB (64+ GB recommended for 3D processing)

### Setup Instructions

1. **Clone the repository**
```bash
git clone https://github.com/fahad-git/A-heart-for-pigs-ct-segmentation.git
cd A-heart-for-pigs-ct-segmentation
```

2. **Create Python environment**
```bash
# Using conda (recommended)
conda create -n aheartforpigs python=3.11
conda activate aheartforpigs

# Or using venv
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. **Install dependencies**
```bash
# Install PyTorch (adjust for your CUDA version)
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu118

# Install nnU-Net
cd nnUNet
pip install -e .
cd ..

# Install additional requirements
pip install jupyter nibabel SimpleITK matplotlib tqdm scikit-image scipy
```

4. **Configure nnU-Net paths**
```bash
export nnUNet_raw="/path/to/nnUNet_raw"
export nnUNet_preprocessed="/path/to/nnUNet_preprocessed"
export nnUNet_results="/path/to/nnUNet_results"
```

See [nnU-Net documentation](nnUNet/documentation/setting_up_paths.md) for detailed path configuration.

---

## Usage

### 1. Data Preparation

The repository includes Jupyter notebooks for complete data preprocessing pipeline:

```bash
# Navigate to data conversion directory
cd data_conversion_and_preparation

# Launch Jupyter
jupyter notebook
```

**Key notebooks:**
- `Analyzing Images.ipynb` - Initial data exploration and quality assessment
- `CT_Data_Prep_Copy_Organize_Convert_Label_Align.ipynb` - Main preprocessing pipeline
- `Transform_Contrast_Label_To_Non-Contrast_Labels.ipynb` - Label transformation between modalities
- `CT_Experiments_Data_Preparation.ipynb` - Experimental setup preparation

### 2. Dataset Conversion for nnU-Net

Convert your preprocessed data to nnU-Net format:

```bash
# Set dataset ID (e.g., 001 for CECT, 002 for NCCT)
DATASET_ID=001

# nnU-Net expects data in specific format:
# nnUNet_raw/Dataset001_CECT/
#   ├── imagesTr/
#   │   ├── case_0000_0000.nii.gz
#   │   └── ...
#   ├── labelsTr/
#   │   ├── case_0000.nii.gz
#   │   └── ...
#   └── dataset.json
```

Refer to [nnU-Net dataset format documentation](nnUNet/documentation/dataset_format.md) for detailed specifications.

### 3. Preprocessing and Planning

```bash
# Run nnU-Net preprocessing
nnUNetv2_plan_and_preprocess -d DATASET_ID --verify_dataset_integrity
```

This will:
- Analyze dataset fingerprint
- Generate experiment plans
- Create preprocessed data for training
- Configure network architecture automatically

### 4. Model Training

Train nnU-Net models with 5-fold cross-validation:

```bash
# Train 3D full resolution model (recommended for this dataset)
nnUNetv2_train DATASET_ID 3d_fullres FOLD -tr nnUNetTrainer

# Train all 5 folds
for FOLD in 0 1 2 3 4; do
    nnUNetv2_train DATASET_ID 3d_fullres $FOLD
done
```

**Training Configuration:**
- **Architecture**: 3D U-Net with automatic topology configuration
- **Loss**: Dice + Cross-entropy
- **Optimizer**: SGD with Nesterov momentum (0.99)
- **Learning Rate**: 1e-2 with polynomial decay
- **Batch Size**: Automatically optimized based on GPU memory
- **Epochs**: 1000 (with early stopping)
- **Data Augmentation**: Rotation, scaling, intensity shifts, gamma correction, mirroring, Gaussian noise

### 5. Inference

```bash
# Run inference on test data
nnUNetv2_predict -i INPUT_FOLDER -o OUTPUT_FOLDER -d DATASET_ID -c 3d_fullres -f all

# For ensemble predictions (recommended)
nnUNetv2_predict -i INPUT_FOLDER -o OUTPUT_FOLDER -d DATASET_ID -c 3d_fullres -f all -chk checkpoint_best.pth
```

### 6. Evaluation

```bash
# Evaluate predictions
nnUNetv2_evaluate_folder REFERENCE_FOLDER PREDICTION_FOLDER -djfile DATASET.json
```

---

## Model Performance

Results reported in the paper (5-fold cross-validation):

| Dataset | Whole Heart Dice (%) | Left Ventricle Dice (%) | Right Ventricle Dice (%) |
|---------|---------------------|-------------------------|--------------------------|
| **CECT** | 95.3 ± 0.4 | 90.8 ± 0.9 | 92.1 ± 0.7 |
| **NCCT** | 86.5 ± 0.8 | 70.6 ± 1.2 | 74.3 ± 1.5 |

*Note: Performance metrics demonstrate the challenge of non-contrast cardiac segmentation and motivate the need for paired CECT-NCCT training approaches.*

---

## Hardware Requirements

**Recommended configuration** (used in paper):
- **GPU**: NVIDIA GeForce RTX 3090/4090 (24 GB VRAM) or equivalent
- **CPU**: Intel Core i9 12th Gen or AMD Ryzen 9 5900X
- **RAM**: 128 GB
- **Storage**: 500 GB SSD for preprocessed data and models

**Minimum configuration:**
- **GPU**: 12 GB VRAM (may require reduced patch sizes)
- **RAM**: 32 GB
- **Storage**: 200 GB

---

## Known Issues

⚠️ **PyTorch 2.9.0 Performance Issue**: There is a [severe performance regression with PyTorch 2.9.0 and 3D convolutions](https://github.com/pytorch/pytorch/issues/166122) when using automatic mixed precision (AMP). **Please use PyTorch 2.8.0 or lower** with nnU-Net.

```bash
# Install compatible PyTorch version
pip install torch==2.8.0 torchvision --index-url https://download.pytorch.org/whl/cu118
```

---

## Citation

If you use this dataset or code in your research, please cite:

```bibtex
@article{nordbo2025heart,
  title={A spatially and temporally aligned contrast--non-contrast cardiac CT dataset of pigs},
  author={Nordb{\o}, {\O}yvind and Fahad, Muhammad and Sagevik, Rune and others},
  journal={Scientific Data},
  year={2025},
  publisher={Nature Publishing Group},
  doi={10.xxxx/sdata.xxxxx}
}
```

**nnU-Net framework:**
```bibtex
@article{isensee2021nnu,
  title={nnU-Net: a self-configuring method for deep learning-based biomedical image segmentation},
  author={Isensee, Fabian and Jaeger, Paul F and Kohl, Simon AA and Petersen, Jens and Maier-Hein, Klaus H},
  journal={Nature methods},
  volume={18},
  number={2},
  pages={203--211},
  year={2021},
  publisher={Nature Publishing Group}
}
```

---

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

---

## Acknowledgements

This research was supported by:
- **Research Funds for Agriculture and Food Industry (JA/FFL)** — Project 332130
- **Regional Research Fund Innlandet (RFF)** — Project 101459100
- **Norwegian University of Science and Technology (NTNU)**
- **Norsvin SA**

We thank the nnU-Net development team for providing an excellent open-source framework for medical image segmentation.

---

## License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

Copyright (c) 2025 Muhammad Fahad

---

## Contact

**Øyvind Nordbø**  
📧 [oyvind.nordbo@norsvin.no](mailto:oyvind.nordbo@norsvin.no)

**Muhammad Fahad**  
🔗 [GitHub Profile](https://github.com/fahad-git)

---

<div align="center">

**Last Updated:** October 2025
</div>
