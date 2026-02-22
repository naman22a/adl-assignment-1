# Image Denoising using CNN (SIDD Dataset)

## Overview

This project implements a Convolutional Neural Network (CNN) for image denoising using the **SIDD (Smartphone Image Denoising Dataset)**.
The model is trained to remove real-world noise from smartphone images and reconstruct clean images.

---

## Dataset

Dataset used: **SIDD Small (sRGB version)**
Download link:
https://abdokamel.github.io/sidd/

The dataset contains paired images:

- Noisy image
- Ground truth clean image

---

## Model

Architecture used:

- Residual CNN (DnCNN-style)
- Convolution layers + BatchNorm + ReLU
- Residual learning (predict noise instead of clean image)

Loss function:

- Mean Squared Error (MSE)

Metrics:

- PSNR (Peak Signal-to-Noise Ratio)
- SSIM (Structural Similarity Index)

---

## Test Results

| Metric | Score        |
| ------ | ------------ |
| PSNR   | **27.27 dB** |
| SSIM   | **0.73**     |

---

## Notes

- Dataset split performed at scene level to prevent data leakage.
- Random patch cropping used during training for better generalization.

---

## How to Run

```
jupyter notebook
```

---

## Conclusion

The model successfully learns to remove real-world noise from images and produces reasonable denoising performance on the test dataset.

## 📫 Stay in touch

- Author - [Naman Arora](https://namanarora.xyz)
- Twitter - [@naman_22a](https://x.com/naman_22a)
