# 🫀 AHeartForPigs — Contrast and Non-Contrast Cardiac CT Segmentation

**Official code release for the paper:**  
*A spatially and temporally aligned contrast–non-contrast cardiac CT dataset of pigs*  
(*Scientific Data*, 2025)

---

## 📘 Overview

This repository provides the complete preprocessing and model training pipeline used for developing and validating deep learning–based cardiac segmentation models on **contrast-enhanced (CECT)** and **non-contrast (NCCT)** cardiac CT images of pigs.

The repository accompanies the open dataset **AHeartForPigs**, which provides spatially and temporally aligned CT scans with and without contrast fluid.  
The goal is to enable reproducible research in developing machine learning models capable of recognizing cardiac structures in contrast-free imaging conditions.

---

## 🧩 Repository Structure

AHeartForPigs-CTSegmentation/
├── preprocessing/
│ ├── convert_to_nifti.py
│ ├── resample_voxel_spacing.py
│ └── generate_nnUNet_plans.py
├── training/
│ ├── train_nnunet_cect.sh
│ ├── train_nnunet_ncct.sh
│ └── config/
│ └── nnunetv2_custom.json
├── evaluation/
│ ├── cross_validation.py
│ ├── ensemble_results.py
│ └── metrics.py
├── environment.yml
├── LICENSE
└── README.md

yaml
Copy code

---

## 🧠 Data Description

The dataset consists of **cardiac CT scans** from *10 pigs (Sus scrofa domesticus)* scanned repeatedly during growth (15–130 kg).  
Each scan series includes both **contrast-enhanced** and **non-contrast** acquisitions recorded at 10–11 cardiac phases.

- **Scanner:** Canon Alphenix 4D CT (320-detector row)
- **Voxel spacing:** 0.78 × 0.25 × 0.78 mm
- **Image size:** 512 × 640 × 512 voxels
- **Contrast agent:** Iodinated intravenous fluid (arterial, venous, and functional cardiac phases)
- **Data format:** NIfTI (`.nii.gz`)

> The dataset is publicly available at: [**DOI: 10.xxxx/zenodo.AHeartForPigs**]  
> (link will be updated upon publication)

---

## ⚙️ Installation

```bash
# Clone the repository
git clone https://github.com/your-org/AHeartForPigs-CTSegmentation.git
cd AHeartForPigs-CTSegmentation

# Create and activate environment
conda env create -f environment.yml
conda activate aheartforpigs

# Install nnUNetv2
pip install nnunetv2
Dependencies:

Python ≥ 3.11

PyTorch ≥ 2.0

nnUNetv2 (Isensee et al., Nat. Methods, 2021)

NumPy, SimpleITK, NiBabel, Matplotlib, tqdm

🚀 Usage
1. Preprocessing
Convert raw DICOM data or NIfTI scans to nnUNetv2-compatible format and generate preprocessing plans:

bash
Copy code
python preprocessing/convert_to_nifti.py --input <raw_data_dir> --output <nifti_dir>
python preprocessing/resample_voxel_spacing.py --input <nifti_dir> --spacing 0.78 0.25 0.78
nnUNetv2_plan_and_preprocess -d 001 -c 3d_fullres
2. Training
Train models separately for CECT and NCCT datasets using 5-fold cross-validation:

bash
Copy code
bash training/train_nnunet_cect.sh
bash training/train_nnunet_ncct.sh
Epochs: 100

Batch size: 2

Optimizer: SGD with Nesterov momentum (0.99)

Initial learning rate: 1e-2

Scheduler: PolyLR

Augmentations: rotation (±15°), scaling (0.9–1.1×), intensity shift (±10 HU), gamma (0.7–1.5), mirroring, Gaussian noise

3. Evaluation
Perform 5-fold cross-validation and compute Dice/IoU metrics:

bash
Copy code
python evaluation/cross_validation.py --data <preprocessed_dir> --folds 5
python evaluation/ensemble_results.py --input <fold_results_dir>
💾 Output
Results include:

Predicted segmentation masks (.nii.gz)

Per-fold validation metrics (Dice, IoU, Hausdorff distance)

Training logs and loss curves

Figures similar to those presented in the paper (Figures 2 & 3) can be reproduced using the provided plot_training_curves.py.

📊 Model Performance
Dataset	Whole Heart Dice (%)	Left Ventricle Dice (%)
CECT	95.3 ± 0.4	90.8 ± 0.9
NCCT	86.5 ± 0.8	70.6 ± 1.2

🧪 Hardware Configuration
All experiments were conducted on:

GPU: NVIDIA GeForce RTX series

CPU: Intel Core i9 (12th Gen)

Memory: 130 GB RAM

Software: Python 3.11, PyTorch 2.0, nnUNetv2 latest

📚 Citation
If you use this repository or dataset in your work, please cite:

Nordbø, Ø., Fahad, M., Sagevik, R., et al.
A spatially and temporally aligned contrast–non-contrast cardiac CT dataset of pigs.
Scientific Data (2025). DOI: 10.xxxx/sdata.xxxxx

🤝 Acknowledgements
This research was supported by:

Research Funds for Agriculture and Food Industry (JA/FFL), Project 332130

Regional Research Fund Innlandet (RFF), Project 101459100

Norwegian University of Science and Technology (NTNU)

Norsvin SA

🧾 License
This repository is released under the MIT License.
Please refer to the LICENSE file for details.

🌍 Contact
For questions or contributions:
📧 Øyvind Nordbø — oyvind.nordbo@norsvin.no

Last updated: October 2025

yaml
Copy code

---

Would you like me to make a **Zenodo-compatible `CITATION.cff` file** (so that GitHub automatically generates a “Cite this repository” button with your paper DOI)? It’s strongly recommended for *Scientific Data* code deposits.