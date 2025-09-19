# CIFAR-10 Image Classification with Convolutional Neural Network

![Python](https://img.shields.io/badge/python-v3.10+-blue.svg)
![TensorFlow](https://img.shields.io/badge/TensorFlow-v2.13+-orange.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)

A comprehensive implementation of a Convolutional Neural Network (CNN) for image classification using the CIFAR-10 dataset. This project demonstrates the complete machine learning pipeline from data preprocessing to model evaluation.

## 🎯 Project Overview

The CIFAR-10 dataset consists of 60,000 32x32 color images in 10 different classes:
- ✈️ Airplane
- 🚗 Automobile  
- 🐦 Bird
- 🐱 Cat
- 🦌 Deer
- 🐕 Dog
- 🐸 Frog
- 🐎 Horse
- 🚢 Ship
- 🚚 Truck

Our CNN model achieves **~70-75% accuracy** on the test set, demonstrating effective feature learning for small-scale image classification.

## 📊 Dataset Information

- **Training Images**: 50,000 samples
- **Test Images**: 10,000 samples
- **Image Dimensions**: 32x32x3 (RGB)
- **Classes**: 10 categories
- **Data Source**: CIFAR-10 (automatically downloaded via TensorFlow/Keras)

## 🏗️ Model Architecture

Our CNN follows a classic architecture pattern with feature extraction and classification components:

### Feature Extraction Layers:
```
Conv2D(64, 3x3, ReLU) → MaxPooling2D(2x2) → Conv2D(128, 3x3, ReLU) → MaxPooling2D(2x2)
```

### Classification Layers:
```
Flatten() → Dense(120, ReLU) → Dense(84, ReLU) → Dense(10, Softmax)
```

**Total Parameters**: 639,742 (2.44 MB)

## 🔧 Installation & Setup

### Prerequisites
- Python 3.10 or higher
- TensorFlow 2.13+
- NumPy
- Matplotlib

### Installation Steps

1. **Clone the repository**:
   ```bash
   git clone https://github.com/yourusername/cifar10-cnn-classifier.git
   cd cifar10-cnn-classifier
   ```

2. **Create virtual environment**:
   ```bash
   python -m venv tf-env
   source tf-env/bin/activate  # On Windows: tf-env\Scripts\activate
   ```

3. **Install dependencies**:
   ```bash
   pip install tensorflow numpy matplotlib jupyter
   ```

4. **Run the notebook**:
   ```bash
   jupyter notebook image_classifier.ipynb
   ```

## 🚀 Quick Start

### Running the Complete Pipeline

1. **Open the Jupyter notebook** `image_classifier.ipynb`
2. **Execute all cells** to:
   - Load and preprocess CIFAR-10 data
   - Build the CNN architecture
   - Train the model (10 epochs)
   - Evaluate performance
   - Visualize predictions

### Key Features Demonstrated

- **Data Preprocessing**: Pixel normalization from [0,255] to [-1,1]
- **CNN Architecture**: Convolutional layers with pooling for feature extraction
- **Model Training**: Adam optimizer with sparse categorical crossentropy
- **Visualization**: Sample images and prediction confidence plots
- **Evaluation**: Test accuracy and loss metrics

## 📈 Results & Performance

### Training Results
- **Training Accuracy**: ~85-90% (final epoch)
- **Validation Accuracy**: ~70-75% (final epoch)
- **Training Time**: ~10-15 minutes (10 epochs on CPU)

### Sample Predictions
The model demonstrates good performance across different object categories, with particularly strong results for:
- Ships and airplanes (distinctive shapes)
- Trucks and automobiles (vehicle features)
- Animals with clear distinguishing characteristics

### Model Performance Metrics
```
Total Parameters: 639,742
Model Size: 2.44 MB
Test Accuracy: ~70-75%
Inference Time: <1ms per image
```

## 🔍 Project Structure

```
cifar10-cnn-classifier/
│
├── image_classifier.ipynb    # Main Jupyter notebook with complete implementation
├── README.md                # This file
├── requirements.txt         # Python dependencies
└── assets/                  # Generated visualizations and results
    ├── sample_images.png
    ├── model_architecture.png
    └── training_history.png
```

## 📝 Detailed Workflow

### 1. Data Loading & Preprocessing
- Automatic CIFAR-10 dataset download
- Pixel value normalization: `(pixel / 127.5) - 1`
- Train/test split: 50k/10k images

### 2. Exploratory Data Analysis
- Dataset dimension analysis
- Sample image visualization
- Class distribution overview

### 3. Model Design
- Sequential CNN architecture
- Feature extraction with Conv2D + MaxPooling layers
- Classification with Dense layers
- ReLU activation for hidden layers, Softmax for output

### 4. Training Configuration
- **Optimizer**: Adam (adaptive learning rate)
- **Loss Function**: Sparse Categorical Crossentropy
- **Metrics**: Accuracy
- **Epochs**: 10
- **Validation**: Test set monitoring

### 5. Model Evaluation
- Test set accuracy calculation
- Individual prediction visualization
- Confidence distribution analysis

## 🛠️ Customization Options

### Hyperparameter Tuning
```python
# Modify these parameters in the notebook:
- Number of epochs: model.fit(epochs=20)
- Learning rate: optimizer=Adam(learning_rate=0.001)
- Batch size: model.fit(batch_size=64)
- Architecture: Add more Conv2D/Dense layers
```

### Data Augmentation (Optional Enhancement)
```python
# Add to improve generalization:
from tensorflow.keras.preprocessing.image import ImageDataGenerator

datagen = ImageDataGenerator(
    rotation_range=20,
    width_shift_range=0.2,
    height_shift_range=0.2,
    horizontal_flip=True
)
```

## 📚 Learning Outcomes

This project demonstrates:
- **CNN Architecture Design**: Understanding convolutional and pooling layers
- **Image Preprocessing**: Normalization techniques for neural networks
- **Transfer Learning Concepts**: Feature extraction vs. classification
- **Model Evaluation**: Accuracy metrics and prediction visualization
- **Deep Learning Pipeline**: End-to-end implementation workflow

## 🔮 Future Enhancements

- [ ] **Data Augmentation**: Implement rotation, flipping, and shifting
- [ ] **Advanced Architectures**: ResNet, DenseNet, or EfficientNet
- [ ] **Transfer Learning**: Pre-trained models fine-tuning
- [ ] **Hyperparameter Optimization**: Grid search or Bayesian optimization
- [ ] **Model Deployment**: Flask/FastAPI web service
- [ ] **Performance Analysis**: Confusion matrix and per-class metrics

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Commit changes (`git commit -am 'Add new feature'`)
4. Push to branch (`git push origin feature/improvement`)
5. Create a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **CIFAR-10 Dataset**: [Alex Krizhevsky](https://www.cs.toronto.edu/~kriz/cifar.html)
- **TensorFlow/Keras**: Deep learning framework
- **Python Community**: Excellent ecosystem for machine learning

## 📞 Contact

- **GitHub**: [@yourusername](https://github.com/yourusername)
- **Email**: your.email@example.com
- **LinkedIn**: [Your Name](https://linkedin.com/in/yourprofile)

---

⭐ **Star this repository** if you found it helpful!

*Happy Learning! 🚀*