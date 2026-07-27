# 🧠 Alzheimer's Disease Stage Classification Using Deep Learning

## 📌 Project Overview

Alzheimer's disease is a progressive neurological disorder that affects memory, thinking, and behavior. Early diagnosis plays a crucial role in providing timely treatment and improving the quality of life for patients.

This project uses a Deep Learning model to classify brain MRI images into one of four stages of Alzheimer's disease:

- 🟢 Non Demented
- 🟡 Very Mild Demented
- 🟠 Mild Demented
- 🔴 Moderate Demented

The model is trained on labeled MRI images and predicts the stage of Alzheimer's disease from unseen MRI scans.

---

## 🎯 Objectives

- Build a deep learning model for Alzheimer's disease stage classification.
- Perform image preprocessing and augmentation.
- Train and evaluate the model using MRI brain images.
- Analyze the model's performance using standard classification metrics.

---

## 📂 Dataset Classes

| Class | Description |
|--------|-------------|
| Non Demented | No signs of dementia |
| Very Mild Demented | Very early stage of Alzheimer's disease |
| Mild Demented | Mild cognitive impairment caused by Alzheimer's disease |
| Moderate Demented | Advanced stage of Alzheimer's disease |

---

## 🛠 Technologies Used

- Python
- Jupyter Notebook
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

---

## 📁 Project Structure

```text
Alzheimer-Classification/
│
├── Alzheimer_Classification.ipynb
├── README.md
├── requirements.txt
├── .gitignore
├── images/
└── results/
```

---

## ⚙ Workflow

1. Load the MRI image dataset.
2. Preprocess images (resize, normalization, augmentation).
3. Split the dataset into training, validation, and testing sets.
4. Train the deep learning model.
5. Evaluate the model using various performance metrics.
6. Predict Alzheimer's stage for unseen MRI images.

---

## 📊 Evaluation Metrics

The model is evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

---

## 🚀 Installation

### Clone the repository

```bash
git clone https://github.com/your-username/Alzheimer-Classification.git
```

### Navigate to the project folder

```bash
cd Alzheimer-Classification
```

### Install the required dependencies

```bash
pip install -r requirements.txt
```

### Launch Jupyter Notebook

```bash
jupyter notebook Alzheimer_Classification.ipynb
```

---

## 📈 Results

The trained model successfully classifies MRI brain images into four Alzheimer's disease stages. Performance is evaluated using accuracy, precision, recall, F1-score, and confusion matrix analysis.

---

## 🔮 Future Improvements

- Improve classification accuracy using transfer learning.
- Deploy the model as a web application using Streamlit or Flask.
- Add Explainable AI techniques such as Grad-CAM.
- Experiment with different CNN architectures such as ResNet, EfficientNet, and DenseNet.

---

## 🤝 Contributing

Contributions are welcome!

If you'd like to improve this project:

1. Fork the repository.
2. Create a new branch.
3. Commit your changes.
4. Open a Pull Request.

---

## 👨‍💻 Author

Developed by **Sinchan Roy**.