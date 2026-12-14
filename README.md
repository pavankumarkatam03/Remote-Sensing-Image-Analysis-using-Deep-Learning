# 🛰️ Remote Sensing Image Analysis Using Deep Learning

## 📌 Project Overview

Remote Sensing Image Analysis Using Deep Learning is a computer vision project that uses **Convolutional Neural Networks (CNNs)** to detect and identify objects in aerial and satellite images.

The system analyzes high-resolution remote sensing images and detects different objects automatically, reducing the need for manual image interpretation.

The project uses a CNN-based deep learning approach trained on remote sensing image data to identify objects and evaluate detection performance.

## 🎯 Objectives

- Develop a deep learning model for remote sensing image analysis.
- Detect and identify objects from aerial images.
- Automate image preprocessing and feature extraction.
- Train and evaluate a CNN-based object detection model.
- Visualize model training and evaluation performance.

## 🚀 Key Features

- **Dataset Upload:** Upload remote sensing image datasets for model training.
- **Image Preprocessing:** Normalize, shuffle, and split the dataset into training and testing sets.
- **CNN Model Training:** Train a Convolutional Neural Network to recognize objects in aerial images.
- **Performance Evaluation:** Evaluate the model using accuracy, precision, recall, F1-score, and confusion matrix.
- **Training Visualization:** Display training and validation accuracy graphs.
- **Object Detection:** Upload a test image and identify objects using the trained CNN model.

## 🧠 Deep Learning Approach

The project uses a Convolutional Neural Network (CNN) for extracting image features and identifying objects.

The workflow consists of:

1. Dataset collection
2. Image preprocessing
3. Feature extraction
4. CNN model training
5. Model evaluation
6. Object detection on test images

## 📂 Dataset

The project uses the **RSSOD (Remote Sensing Object Detection) dataset**.

Dataset source: https://data.mendeley.com/datasets/b268jv86tf/1

The dataset includes five object categories:

| Class | Description |
|---|---|
| Car | Vehicles detected in aerial images |
| Aeroplane | Aircraft |
| Vegetation | Vegetated regions |
| Tree | Individual trees |
| Boat | Boats and watercraft |

## 🛠️ Technologies Used

- **Programming Language:** Python
- **Deep Learning:** Convolutional Neural Networks (CNN)
- **Framework:** TensorFlow
- **Numerical Computing:** NumPy
- **Model Storage:** HDF5
- **Data Storage:** NumPy arrays

## 📁 Project Structure

```text
RemoteSensing/
│
├── model/
│   ├── bb.txt.npy
│   ├── cnn_history.pckl
│   ├── cnn_weights.hdf5
│   ├── X.txt.npy
│   └── Y.txt.npy
│
├── dataset/
│
├── run.bat
├── requirements.txt
├── README.md
└── other source files
```

### Model Files

- `cnn_weights.hdf5` – Saved CNN model weights.
- `cnn_history.pckl` – Training history.
- `X.txt.npy` – Stored feature data.
- `Y.txt.npy` – Stored label data.
- `bb.txt.npy` – Stored NumPy data associated with the project.

## ⚙️ Installation and Execution

### 1. Clone the repository

```bash
git clone https://github.com/pavankumarkatam03/Remote-Sensing-Image-Analysis-using-Deep-Learning.git
```

### 2. Navigate to the project directory

```bash
cd Remote-Sensing-Image-Analysis-using-Deep-Learning
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the application

On Windows, execute:

```bash
run.bat
```

Follow the application interface to upload the dataset, preprocess images, train the CNN model, and perform object detection on test images.

## 📊 Model Performance

The project report records CNN object detection accuracy in the range of **89%–95%**.

The evaluation includes:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- Training and validation accuracy graphs

Actual performance may vary depending on the dataset split and training configuration.

## 🌍 Applications

- Satellite image analysis
- Aerial image interpretation
- Urban and infrastructure monitoring
- Environmental monitoring
- Transportation and vehicle identification
- Geographic and land observation

## 🔮 Future Enhancements

- Explore advanced CNN architectures for improved detection.
- Improve bounding-box localization accuracy.
- Support larger and more diverse remote sensing datasets.
- Integrate real-time aerial image analysis.
- Explore GIS integration for geospatial applications.

## 👨‍💻 Author

**Pavan Kumar Katam**

GitHub: https://github.com/pavankumarkatam03

---

⭐ If you find this project useful, consider giving the repository a star!
