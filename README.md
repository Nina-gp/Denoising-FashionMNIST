# MNIST Image Denoising 🧹🖼️

## About the Project

In this project, the goal was to **train a neural network to remove noise from MNIST digit images**.  
The idea is simple: feed the model noisy images as input and their clean counterparts as labels, so the network learns how to "denoise" them.

---

## What I Did

- Loaded the **MNIST dataset** and normalized pixel values to the range `[0, 1]`.
- Added artificial noise to all images with different noise factors.
- Built a neural network model for **image denoising**.
- Trained the model with noisy images as input and clean images as the target output.
- Displayed **5 noisy samples, their clean versions, and the model’s denoised outputs**.
- Compared the **loss values** for different noise levels.

---

## Requirements

```bash
pip install torch torchvision matplotlib numpy
```

---

## How to Run 🚀

1. Open the Jupyter Notebook.
2. Load the MNIST dataset (will download automatically).
3. Add noise to the dataset with different factors.
4. Train the denoising neural network.
5. Check the results:
   - Loss values for each noise factor.
   - Visual comparison of noisy, clean, and denoised images.
