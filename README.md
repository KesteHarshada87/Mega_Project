🧠 NeuroCare AI — Alzheimer’s Disease Detection using ResNet50
📌 Project Overview

NeuroCare AI is a deep learning–based medical imaging project that detects and classifies Alzheimer’s disease stages from MRI brain scans using Transfer Learning with ResNet50.

The system classifies MRI images into 4 stages of dementia, helping in early diagnosis and assisting healthcare professionals.

🎯 Problem Statement

Alzheimer’s disease is a progressive neurological disorder that affects memory and cognitive abilities. Early detection is critical for slowing disease progression, but manual MRI analysis is time-consuming and requires expert radiologists.

This project aims to automate Alzheimer’s stage classification using deep learning.

🧬 Dataset Used

OASIS Alzheimer MRI Dataset

The dataset contains MRI brain images divided into four categories:

Class	Description
NonDemented	Healthy brain
VeryMildDemented	Early stage Alzheimer
MildDemented	Moderate cognitive decline
ModerateDemented	Advanced Alzheimer stage

Dataset size:

Training images: 69,151
Validation images: 17,286

🧠 Model Architecture
We implemented Transfer Learning using ResNet50.

Why Transfer Learning?
Medical datasets are limited. Training deep CNNs from scratch requires millions of images. Transfer learning allows us to reuse knowledge learned from large datasets (ImageNet).

Why ResNet50?
ResNet solves the vanishing gradient problem using skip connections, enabling very deep networks to train effectively.

🏗️ Model Pipeline
1️⃣ Data Preprocessing
Image resizing → 224 × 224
Normalization → rescale pixel values
Data augmentation:
Rotation
Zoom
Horizontal flip
Validation split (80–20)

2️⃣ Transfer Learning
Pretrained ResNet50 model used as feature extractor:
ImageNet weights loaded
Top layers removed
Base layers frozen

3️⃣ Custom Classification Head
Added new layers on top:
GlobalAveragePooling2D
Dense (128, ReLU)
Dropout (0.5)
Dense (4, Softmax)

⚙️ Technologies Used
Programming Language
Python
Deep Learning Framework
TensorFlow
Keras
Libraries
NumPy
Matplotlib
Pillow
Tools & Environment
Google Colab
Jupyter Notebook
VS Code
Git & GitHub

🚀 Model Training
Loss Function: Categorical Crossentropy
Optimizer: Adam
Batch Size: 32
Image Size: 224×224
Epochs: 5–10

📊 Expected Results

Typical performance:

Metric	Value
Training Accuracy	~92–95%
Validation Accuracy	~88–92%

💾 Model Output

The trained model is saved as:

alzheimer_resnet_model.h5

This model can be used for real-time prediction.

🔮 Future Enhancements
Deploy as web app (Flask/Streamlit)
Add clinical data (age, gender, MMSE score)
Use advanced models (EfficientNet, Vision Transformers)
Mobile healthcare application
🎓 Academic Learning Outcomes
Medical Image Processing
Deep Learning for Healthcare
Transfer Learning
Model Evaluation & Deployment
👩‍💻 Author

Harshada Keste

⭐ How to Run Project
Install dependencies
pip install tensorflow matplotlib pillow
Run training notebook
train_model.ipynb
