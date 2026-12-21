# 🧠 Smart Stroke Detection Using Brain CT Images

### Deep Learning-Based Brain CT Image Classification Using MobileNetV2

## 📌 Project Overview

Smart Stroke Detection is my B.Tech final-year academic project. It uses deep learning techniques to classify brain CT scan images into two categories: **Normal** and **Stroke**.

The project uses MobileNetV2 with transfer learning to perform image classification.

The model was developed using Python and TensorFlow/Keras in Google Colab.

## 🎯 Objectives

- Analyse brain CT scan images.
- Develop a deep learning-based image classification model.
- Classify CT images into Normal and Stroke categories.
- Explore the application of AI in medical image analysis.

## 🛠️ Technologies Used

- Python
- TensorFlow and Keras
- MobileNetV2
- Deep Learning
- Transfer Learning
- OpenCV / Image Processing
- Google Colab
- NumPy, Pandas, Matplotlib, Seaborn
- Scikit-learn

## 📊 Dataset Information

The project uses the Brain Stroke CT Image Dataset.

- Total images: 2,501
- Normal images: 1,551
- Stroke images: 950
- Classification categories: Normal and Stroke

Images are resized to 224 × 224 pixels before being passed to the model.

## ⚙️ Model Architecture

The project uses **MobileNetV2** with ImageNet pre-trained weights.

Main processing steps:

1. Load the CT image dataset.
2. Remove duplicate images and check invalid images.
3. Split the dataset into training, validation, and testing sets.
4. Resize images to 224 × 224.
5. Apply data augmentation.
6. Extract image features using MobileNetV2.
7. Apply Global Average Pooling.
8. Use Dense and Dropout layers.
9. Generate binary classification predictions.

## 📈 Model Evaluation Results

| Evaluation Metric | Result |
|---|---:|
| Accuracy | 59.70% |
| Precision | 44.51% |
| Recall | 67.54% |
| F1-Score | 53.66% |
| Specificity | 55.56% |
| ROC-AUC | 0.6514 |

## 📂 Repository Structure

```text
smart-stroke-detection-ct/
│
├── README.md
└── smart_stroke_detection.ipynb
```

## 🚀 How to Run

1. Open the notebook using Google Colab.
2. Run the installation and import cells.
3. Download the dataset using KaggleHub.
4. Execute the notebook cells in order.
5. Train and evaluate the model.
6. Upload a CT image to test the prediction function.

## ⚠️ Disclaimer

This project is developed for academic and educational purposes only. It is not a clinically validated medical diagnostic system and must not be used to make medical decisions.

## 👨‍💻 Developer

**Sreehari S**

B.Tech Computer Science and Engineering

---

⭐ Thank you for visiting my project!
