# 🎨 Digital Restoration of Indian Traditional Art Using Deep Learning-Based Inpainting Models

This repository presents an advanced framework for **digital restoration of Indian traditional artworks** using **deep learning-based image inpainting techniques**.  
The project compares three powerful architectures — **U-Net**, **Stable Diffusion Inpainting (SDI)**, and **DeepFill** — to reconstruct damaged paintings affected by cracks, stains, and pigment loss.  
Our approach emphasizes cultural preservation through high-fidelity image restoration using artificial intelligence.

---

## 🧠 Overview

Cultural heritage preservation is an essential digital challenge in the modern era.  
Traditional Indian artworks often suffer from physical degradation due to age and environmental factors.  
This project applies **AI-driven restoration techniques** that can automatically repair such damages while preserving original artistic details, color balance, and brushstroke style.

The workflow includes:
1. **Dataset Preparation** – Compiling 6,300 Indian paintings and generating synthetic damage patterns.  
2. **Model Training** – Implementing and fine-tuning U-Net, SDI, and DeepFill architectures.  
3. **Evaluation** – Measuring restoration quality using PSNR, SSIM, and LPIPS metrics.  

---

## 📂 Dataset

Three datasets were used for training and evaluation:

- 🎨 **[Indian Paintings Dataset](https://www.kaggle.com/datasets/ajg117/indian-paintings-dataset)**  
  A collection of authentic Indian artworks representing diverse regional styles such as Madhubani, Warli, Pattachitra, and Rajasthani miniatures.  

- 🖌 **[Art Images – Clear and Distorted](https://www.kaggle.com/datasets/sankarmechengg/art-images-clear-and-distorted)**  
  This dataset contains both high-quality and distorted art images, useful for generating paired data for restoration experiments.  

- 📁 **[Custom Processed Dataset (Google Drive)](https://drive.google.com/file/d/1RgPoqIYeH-JzirZcnT5tSw7tIm5Txa3j/view?usp=drive_link)**  
  This dataset contains **final curated and preprocessed samples**, including damaged and restored image pairs used for model training and evaluation.  
  It combines Indian traditional paintings with synthetic degradation masks for realistic restoration experiments.  

After dataset preparation, artificial damages — including cracks, stains, and pigment erosion — were applied to simulate real-world deterioration. The final dataset comprised over **6,300 paired samples** of damaged and original images.

---

## ⚙️ Methodology

The proposed framework consists of three key stages: **dataset preparation, model training, and evaluation**.

1. **Dataset Preparation:**  
   Images were standardized to a uniform resolution and augmented with random geometric and photometric transformations. Artificial damage masks were generated using procedural textures and erosion filters to replicate real deterioration.

2. **Model Implementation:**  
   - **U-Net:** Used as a baseline convolutional encoder-decoder model.  
   - **Stable Diffusion Inpainting (SDI):** Utilized a latent diffusion model for reconstructing semantically consistent image regions.  
   - **DeepFill:** Leveraged contextual attention and coarse-to-fine reconstruction for high-quality restoration.

3. **Evaluation Metrics:**  
   The models were evaluated using:
   - **PSNR (Peak Signal-to-Noise Ratio)** – Measures reconstruction accuracy.  
   - **SSIM (Structural Similarity Index)** – Evaluates structural and luminance consistency.  
   - **LPIPS (Learned Perceptual Image Patch Similarity)** – Quantifies perceptual similarity between restored and ground truth images.

---

## 📊 Experimental Results

### Quantitative Comparison

| Model | PSNR (dB) | SSIM | LPIPS |
|:------|:----------:|:----:|:-----:|
| U-Net | 14.98 | 0.5552 | 0.1798 |
| SDI | 15.41 | 0.6614 | 0.1568 |
| **DeepFill** | **29.38** | **0.87** | **0.1395** |

DeepFill outperformed all other models, demonstrating superior perceptual quality and structural consistency.  
Its contextual attention mechanism effectively utilized undamaged regions, resulting in realistic restoration of textures and colors.

---

## 🧩 Qualitative Results

**Fig. 4. Restoration results of U-Net.**  
The figure illustrates the restoration capability of U-Net, which captures coarse image structures but struggles to preserve fine artistic details such as brush patterns and texture consistency.  

---

## 🧾 Conclusion and Future Scope

### **Conclusion**
The experimental results clearly indicate that **DeepFill** achieved the best restoration performance with a PSNR of **29.38 dB**, SSIM of **0.87**, and LPIPS of **0.1395**.  
The model successfully reconstructed missing regions while maintaining stylistic coherence and fine texture details, demonstrating its capability for digital restoration of traditional Indian artworks.  
This approach effectively integrates deep learning and cultural preservation, enabling AI to serve as a valuable tool in heritage digitization.

### **Future Scope**
Future research can explore **transformer-based inpainting models** and **multi-modal restoration systems** that combine visual and textual cues.  
In addition, integrating **GAN-based texture refinement**, **3D surface reconstruction**, and **style-consistent restoration** across diverse art forms could further enhance realism.  
A web-based restoration interface could also be developed to allow museums and cultural organizations to digitally restore artworks interactively.

---

## 🧰 Tech Stack

- **Frameworks:** PyTorch, OpenCV, NumPy, Matplotlib  
- **Models:** U-Net, Stable Diffusion Inpainting (SDI), DeepFill v2  
- **Metrics:** PSNR, SSIM, LPIPS  
- **Hardware:** NVIDIA GPU (Colab / Local CUDA environment)  

---
