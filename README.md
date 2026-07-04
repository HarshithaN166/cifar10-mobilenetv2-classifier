# CIFAR-10 MobileNetV2 Image Classifier

A deep learning image classification project that leverages **MobileNetV2** and **TensorFlow/Keras** to classify images from the **CIFAR-10** dataset. This project demonstrates transfer learning, model training, inference, performance evaluation, and visualization of training metrics.

---

## 📌 Project Overview

This project implements an end-to-end image classification pipeline using the MobileNetV2 architecture. The model is trained on the CIFAR-10 dataset, which consists of 60,000 color images belonging to 10 different classes.

The project includes:

- Data preprocessing
- Model training using MobileNetV2
- Model evaluation
- Image inference
- Training history visualization
- Documentation

---

## 🚀 Features

- Image classification using MobileNetV2
- TensorFlow/Keras implementation
- CIFAR-10 dataset support
- Training and validation accuracy visualization
- Model performance evaluation
- Easy inference on new images
- Well-documented project structure

---

## 🛠️ Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Jupyter Notebook

---

## 📂 Project Structure

```
.
├── train.ipynb                 # Model training notebook
├── inference.py                # Run predictions using trained model
├── cifar10_mobilenetv2.keras   # Trained model
├── requirements.txt            # Project dependencies
├── documentation.md            # Project documentation
├── README.md                   # Repository documentation
├── training_history.png        # Training visualization
└── ...
```

---

## 📊 Dataset

The project uses the **CIFAR-10** dataset, which contains:

- 60,000 RGB images
- 10 image classes
- 50,000 training images
- 10,000 testing images

### Classes

- Airplane
- Automobile
- Bird
- Cat
- Deer
- Dog
- Frog
- Horse
- Ship
- Truck

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/<your-username>/cifar10-mobilenetv2-classifier.git
```

Navigate into the project directory:

```bash
cd cifar10-mobilenetv2-classifier
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

---

## ▶️ Training

Open the notebook:

```bash
jupyter notebook train.ipynb
```

Run all cells to train the MobileNetV2 model.

---

## 🔍 Inference

To perform predictions using the trained model:

```bash
python inference.py
```

---

## 📈 Results

The project evaluates the model using standard classification metrics and visualizes:

- Training Accuracy
- Validation Accuracy
- Training Loss
- Validation Loss

Training history graphs are included for performance analysis.

---

## 🎯 Future Improvements

- Improve classification accuracy through hyperparameter tuning
- Add data augmentation techniques
- Deploy the model using Flask or FastAPI
- Build a web interface for image uploads
- Convert the model for mobile deployment using TensorFlow Lite

---

## 🤝 Contributing

Contributions are welcome.

1. Fork the repository
2. Create a new branch
3. Commit your changes
4. Push the branch
5. Open a Pull Request

---

## 📜 License

This project is intended for educational and learning purposes.

---

## 👨‍💻 Author

**Harshitha Harshitha**

If you found this project useful, consider giving it a ⭐ on GitHub.
