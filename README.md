# ✍️ Handwritten Digit Recognition using SVM

This project implements a **Handwritten Digit Recognition system** using the **Support Vector Machine (SVM)** algorithm. It is trained on the **MNIST dataset**, which consists of 70,000 grayscale images of digits (0–9). The objective is to correctly classify handwritten digits.

---

## ❓ Why This Project

1. **Practical ML Experience** – Digit recognition is a classic classification problem and a great way to practice ML.  
2. **Learn SVM** – Gain hands-on experience with Support Vector Machines and kernel functions.  
3. **Image Processing Skills** – Work with image data, feature scaling, and normalization.  
4. **Model Evaluation** – Learn to measure accuracy, confusion matrix, and classification reports.  
5. **Foundation for Deep Learning** – Build a baseline model before moving into CNNs and advanced deep learning.  
6. **Strong Portfolio Project** – MNIST digit recognition is widely recognized, making your portfolio stand out.

---

## 📂 Dataset
- **MNIST Dataset**  
- Contains **70,000 grayscale images** of size **28x28 pixels**.  
  - Training set: 60,000 images  
  - Test set: 10,000 images  

---

## 🛠️ Technologies & Libraries
- Python 3.x  
- [pandas](https://pandas.pydata.org/) – Data handling  
- [numpy](https://numpy.org/) – Numerical computations  
- [matplotlib](https://matplotlib.org/) – Visualizations  
- [scikit-learn](https://scikit-learn.org/stable/) – ML model (SVM, train-test split, evaluation)  

---

## 📊 Project Workflow
1. **Import Libraries** – Load necessary packages.  
2. **Load Dataset** – Use `sklearn.datasets.load_digits()` or MNIST dataset.  
3. **Data Preprocessing**  
   - Flatten 28x28 images into 1D feature vectors.  
   - Normalize pixel values.  
4. **Train-Test Split** – Divide dataset into training and test sets.  
5. **Model Training** – Train a **Support Vector Machine (SVM)** classifier.  
6. **Model Evaluation**  
   - Predict labels on test data.  
   - Evaluate accuracy, confusion matrix, and classification report.  
7. **Visualization**  
   - Plot sample predictions with true vs predicted labels.  

---

## 🚀 How to Run
1. Clone this repository:
   ```bash
   git clone https://github.com/sachin-183/handwritten-digit-svm.git
   cd handwritten-digit-svm
