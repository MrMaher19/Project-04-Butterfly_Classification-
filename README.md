# 🦋 Butterfly Image Classification

A deep learning project for classifying butterfly species using computer vision techniques. This project implements multiple approaches including convolutional neural networks (CNN) with transfer learning and YOLO object detection.

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [Dataset](#dataset)
- [Features](#features)
- [Installation](#installation)
- [Project Structure](#project-structure)
- [Usage](#usage)
- [Methodology](#methodology)
- [Results](#results)
- [Technologies Used](#technologies-used)
- [Contributing](#contributing)

## 🎯 Project Overview

This project aims to accurately classify butterfly species from images using state-of-the-art deep learning models. The notebook demonstrates a complete machine learning pipeline including:

- Dataset preparation and organization
- Exploratory data analysis (EDA) with visualizations
- Model training with VGG16 transfer learning
- YOLO object detection implementation
- Model evaluation and performance metrics

## 📊 Dataset

The project uses the **Butterfly Image Classification** dataset from Kaggle:
- **Source**: [phucthaiv02/butterfly-image-classification](https://www.kaggle.com/datasets/phucthaiv02/butterfly-image-classification)
- **Download**: Automatically loaded using KaggleHub
- **Data Split**: 90% training, 10% validation
- **Format**: Organized by butterfly species classes

### Dataset Organization
```
butterfly_yolo_dataset/
├── train/
│   ├── species_1/
│   ├── species_2/
│   └── ...
└── val/
    ├── species_1/
    ├── species_2/
    └── ...
```

## ✨ Features

- ✅ Automatic dataset download and organization via KaggleHub
- ✅ Data preprocessing and augmentation
- ✅ Transfer learning with VGG16 pre-trained model
- ✅ Custom CNN architecture
- ✅ YOLO object detection support
- ✅ Learning rate reduction on plateau
- ✅ Early stopping to prevent overfitting
- ✅ Model checkpointing for best performance
- ✅ Comprehensive visualizations and analysis

## 🔧 Installation

### Prerequisites
- Python 3.12+
- Google Colab (recommended) or local Jupyter environment
- GPU support (CUDA 12.8+) for faster training

### Required Libraries

```bash
pip install ultralytics
pip install tensorflow>=2.13.0
pip install kagglehub
pip install kaggle
pip install opencv-python>=4.6.0
pip install matplotlib>=3.3.0
pip install seaborn
pip install pandas
pip install pillow>=7.1.2
pip install scikit-learn
```

### Installation Steps

1. Clone the repository:
```bash
git clone https://github.com/MrMaher19/Project-04-Butterfly_Classification-.git
cd Project-04-Butterfly_Classification-
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Set up Kaggle credentials (for KaggleHub):
   - Download your `kaggle.json` from [Kaggle API settings](https://www.kaggle.com/settings/account)
   - Place it in `~/.kaggle/kaggle.json`

## 📁 Project Structure

```
Project-04-Butterfly_Classification-/
├── Butterfly_Classification.ipynb    # Main notebook
├── README.md                         # This file
├── requirements.txt                  # Python dependencies
└── butterfly_yolo_dataset/           # Dataset directory (auto-generated)
    ├── train/
    └── val/
```

## 🚀 Usage

### Running in Google Colab

1. Open the notebook in Colab:
   - Go to [Google Colab](https://colab.research.google.com)
   - Click "File" → "Open notebook" → "GitHub"
   - Paste: `https://github.com/MrMaher19/Project-04-Butterfly_Classification-`
   - Select `Butterfly_Classification.ipynb`

2. Run cells sequentially:
   - Install ultralytics
   - Import required libraries
   - Download dataset (KaggleHub)
   - Organize and split data (90/10)
   - Visualize samples
   - Train the model
   - Evaluate results

### Running Locally

```bash
jupyter notebook Butterfly_Classification.ipynb
```

Then execute each cell in order.

## 🧠 Methodology

### 1. **Data Preparation**
   - Download dataset via KaggleHub
   - Parse training CSV metadata
   - Organize images by butterfly species classes
   - Split data: 90% training, 10% validation

### 2. **Data Visualization**
   - Display sample images per class
   - Analyze class distribution
   - Visualize data augmentation effects

### 3. **Model Architecture - Transfer Learning with VGG16**
   - Use pre-trained VGG16 on ImageNet
   - Freeze base layers
   - Add custom dense layers with regularization:
     - Flatten layer
     - Dense(512) + BatchNormalization + Dropout(0.5)
     - Dense(256) + BatchNormalization + Dropout(0.3)
     - Dense(num_classes) + Softmax

### 4. **Training Configuration**
   - **Optimizer**: Adam
   - **Loss**: Categorical Crossentropy
   - **Metrics**: Accuracy
   - **Callbacks**:
     - ReduceLROnPlateau (learning rate scheduling)
     - ModelCheckpoint (save best model)
     - EarlyStopping (prevent overfitting)
   - **Augmentation**: ImageDataGenerator with rotation, zoom, shifts

### 5. **YOLO Integration**
   - YOLOv8 for object detection
   - Fine-tuning on butterfly dataset
   - Real-time detection capabilities

### 6. **Evaluation**
   - Accuracy, Precision, Recall metrics
   - Confusion matrix analysis
   - Per-class performance

## 📈 Results

The model achieves strong classification performance through:
- **Transfer Learning**: Leverages VGG16's pre-trained features
- **Regularization**: Batch normalization and dropout prevent overfitting
- **Callbacks**: Learning rate scheduling and early stopping optimize training
- **YOLO**: Enables object detection for practical applications

*Note: Specific metrics will be generated when the notebook is executed.*

## 💻 Technologies Used

| Technology | Purpose |
|-----------|---------|
| **TensorFlow/Keras** | Deep learning framework |
| **Ultralytics YOLO** | Object detection |
| **OpenCV (cv2)** | Image processing |
| **Pandas** | Data manipulation |
| **Matplotlib & Seaborn** | Visualization |
| **Scikit-learn** | ML utilities |
| **KaggleHub** | Dataset management |
| **Pillow (PIL)** | Image handling |

## 🤝 Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Commit changes (`git commit -m 'Add improvement'`)
4. Push to branch (`git push origin feature/improvement`)
5. Open a Pull Request

## 📝 License

This project is open source and available under the MIT License.

## 📧 Contact

- **Author**: MrMaher19
- **Repository**: [Project-04-Butterfly_Classification-](https://github.com/MrMaher19/Project-04-Butterfly_Classification-)

## 🔗 References

- [Kaggle Dataset - Butterfly Image Classification](https://www.kaggle.com/datasets/phucthaiv02/butterfly-image-classification)
- [VGG16 Paper](https://arxiv.org/abs/1409.1556)
- [YOLO Documentation](https://docs.ultralytics.com/)
- [TensorFlow Documentation](https://www.tensorflow.org/)

## 📌 Notes

- **Dataset Cache**: The notebook uses Colab's cache for faster dataset access
- **GPU Recommended**: Training is optimized for GPU environments (CUDA 12.8+)
- **Storage**: Ensure sufficient storage for the dataset (~GB)
- **Memory**: Recommended 8GB+ RAM for model training

---

**Happy butterfly classification! 🦋** 

Made with ❤️ for computer vision enthusiasts
