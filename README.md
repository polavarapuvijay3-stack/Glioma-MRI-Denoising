# Glioma MRI Denoising and Segmentation

## Research Title
Morphology-Preserving Diffusion-Based MRI Denoising and Glioma Segmentation.

## Project Description
This project investigates diffusion-based MRI denoising with morphology preservation for multiparametric brain MRI and glioma segmentation.

## Dataset
BraTS 2023 Adult Glioma (GLI) Challenge dataset.

### MRI Modalities
- T1-weighted (T1)
- Contrast-enhanced T1-weighted (T1ce)
- T2-weighted (T2)
- FLAIR

## Proposed Methodology
1. Dataset preparation and verification.
2. MRI preprocessing.
3. Noise modelling.
4. Baseline diffusion-based denoising.
5. Proposed morphology-preserving diffusion denoising.
6. MRI reconstruction.
7. U-Net-based glioma segmentation.
8. Quantitative performance evaluation.

## Evaluation Metrics
### Denoising
- Mean Squared Error (MSE)
- Peak Signal-to-Noise Ratio (PSNR)
- Structural Similarity Index (SSIM)

### Segmentation
- Dice Similarity Coefficient
- Intersection over Union (IoU)

## Implementation
The experimental implementation is provided in the Jupyter Notebook:

`Glioma_Diffusion_100_Patient_Experiment.ipynb`

The notebook filename may include a version suffix.

## Dataset Access
The BraTS dataset is subject to the official dataset access conditions and usage restrictions.

## Reproducibility
The notebook contains the experimental implementation. Actual results depend on the available dataset, execution environment, and model configuration.
