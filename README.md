# Google-Colab-File-Image-Classification-Using-Convolutional-Neural-Networks
# 🖼️ Image Classification using CNN in PyTorch

This project is a **beginner-friendly tutorial** on how to build and train a **Convolutional Neural Network (CNN)** using **PyTorch**.  
We will use the **CIFAR-10 dataset** (60,000 images across 10 classes like airplane, car, dog, cat, etc.) to perform image classification.

---

## 📌 Topics Covered
- Downloading CIFAR-10 dataset
- Loading images using `torchvision.datasets.ImageFolder`
- Splitting dataset into **train, validation, and test sets**
- Creating a **CNN model** using `nn.Conv2d` and `nn.MaxPool2d`
- Training loop (loss calculation, backpropagation, optimizer update)
- GPU support for faster training
- Understanding **underfitting & overfitting**
- Evaluating model accuracy
- Predicting single image labels
- Saving and loading trained model

---

## ⚡ How to Run

### Option 1: Run Online (Recommended)
- Open in [Google Colab](https://colab.research.google.com)
- Upload the notebook and select **GPU** in runtime (`Runtime > Change runtime type > GPU`)

### Option 2: Run Locally
1. Install Python and dependencies:
   ```bash
   pip install torch torchvision matplotlib
Clone the repo or download the notebook.

Run using Jupyter Notebook:

jupyter notebook

### 🎯 Model Architecture
The CNN used in this tutorial:

3 convolutional blocks (Conv2D + ReLU + MaxPooling)

Flatten layer

Fully connected layers

Final output layer with 10 classes

### 📊 Training & Results
The model achieves ~75% accuracy after 20 epochs.

With improvements like dropout, batch normalization, data augmentation, accuracy can go beyond 90%.

### 📂 Files
cifar10-cnn.ipynb → Jupyter notebook containing full tutorial

cifar10-cnn.pth → Saved trained model

### 🚀 Future Improvements
Add more convolutional layers

Use regularization techniques (Dropout, BatchNorm)

Try other datasets like CIFAR-100 or ImageNet

Experiment with different optimizers & learning rates

### 🧑‍💻 Author Nasir Sharif 

This is written for beginners in Deep Learning to understand CNNs with hands-on PyTorch
