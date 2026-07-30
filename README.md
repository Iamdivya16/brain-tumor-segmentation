# Brain Tumor Segmentation using UNet

This project uses the **UNet deep learning model** to automatically segment brain tumors from MRI images. The model is built using **PyTorch** and deployed as an interactive web application using **Gradio** and **Hugging Face Spaces**.

**Live Demo:** https://huggingface.co/spaces/itsdivs8/brain_mri_segmentation

---

## Project Highlights

- Built a brain tumor segmentation model using the UNet architecture.
- Achieved **94.62% Dice Score** and **79.76% IoU** on the test dataset.
- Trained the model using MRI images and corresponding tumor masks.
- Deployed the application on Hugging Face Spaces for real-time predictions.

---

## Tech Stack

- Python
- PyTorch
- OpenCV
- NumPy
- Gradio
- Hugging Face Spaces

---

## Dataset

The model was trained using the **LGG MRI Segmentation Dataset** from Kaggle.

**Dataset:** https://www.kaggle.com/datasets/mateuszbuda/lgg-mri-segmentation

The dataset contains:
- MRI brain images
- Corresponding tumor masks

The data was preprocessed and split into training, validation, and testing sets before training the model.

---

## Model Architecture

The project uses the **UNet** architecture, which consists of:

- **Encoder:** Extracts important features from MRI images.
- **Decoder:** Reconstructs the segmentation mask.
- **Skip Connections:** Preserve spatial information for accurate tumor localization.

The model generates a pixel-wise segmentation mask that highlights the tumor region.

---

## Training

The model was trained using:

- **Loss Function:** Binary Cross-Entropy + Dice Loss
- **Optimizer:** Adam
- **Epochs:** 30

The combination of Binary Cross-Entropy and Dice Loss helps improve segmentation performance by addressing class imbalance and maximizing overlap between predicted and ground-truth masks.

---

## Evaluation Metrics

The model performance was evaluated using:

- **Dice Score:** Measures the overlap between the predicted and actual tumor masks.
- **IoU (Intersection over Union):** Measures segmentation accuracy.

---

## Results

| Metric | Score |
|--------|-------|
| **Dice Score** | **94.62%** |
| **IoU** | **79.76%** |
| **Loss** | **0.255** |

The trained model achieved accurate brain tumor segmentation on the test dataset, demonstrating strong performance in identifying tumor regions from MRI images.

---

## Live Demo

Try the deployed application here:

https://huggingface.co/spaces/itsdivs8/brain_mri_segmentation

---

## Workflow

```text
MRI Image
     │
     ▼
Preprocessing
     │
     ▼
UNet Model
     │
     ▼
Predicted Tumor Mask
```

---

## Key Takeaway

This project demonstrates a complete deep learning workflow—from data preprocessing and model training to evaluation and deployment. It highlights the practical application of the UNet architecture for accurate brain tumor segmentation from MRI images and showcases how AI can support medical image analysis.
