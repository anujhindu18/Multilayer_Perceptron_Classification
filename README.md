# Fashion MNIST Image Classification using Deep Learning

## Project Overview

This project uses a **Multi-Layer Perceptron (MLP) neural network** to classify clothing images from the Fashion MNIST dataset into 10 different categories.

The model is built using TensorFlow and Keras. It learns patterns from grayscale clothing images and predicts the category of each image.

The project also evaluates model performance using accuracy, loss curves, a confusion matrix, and a classification report.

## Objectives

- Classify clothing images into 10 categories.
- Preprocess and normalize image data.
- Build and train a deep learning model.
- Evaluate performance on unseen test data.
- Visualize training accuracy and loss.
- Analyze predictions using a confusion matrix and classification report.

## Dataset

The project uses the Fashion MNIST dataset, which contains 70,000 grayscale images of clothing items.

| Dataset | Number of Images |
|---|---:|
| Training dataset | 60,000 |
| Test dataset | 10,000 |
| Image dimensions | 28 × 28 pixels |
| Number of classes | 10 |
| Image format | Grayscale |

Each image contains 784 pixel values, which are flattened into a one-dimensional vector before being passed to the neural network.

### Fashion MNIST Classes

| Label | Category |
|---:|---|
| 0 | T-shirt/top |
| 1 | Trouser |
| 2 | Pullover |
| 3 | Dress |
| 4 | Coat |
| 5 | Sandal |
| 6 | Shirt |
| 7 | Sneaker |
| 8 | Bag |
| 9 | Ankle boot |

## Technologies Used

- Python
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow
- Keras
- Jupyter Notebook or Anaconda

## Model Architecture

The project uses a Sequential neural network with fully connected Dense layers.

| Layer | Configuration |
|---|---|
| Input | 784 features |
| Dense layer 1 | 256 neurons, ReLU |
| Dropout | 30% |
| Dense layer 2 | 128 neurons, ReLU |
| Dropout | 30% |
| Dense layer 3 | 64 neurons, ReLU |
| Output layer | 10 neurons, Softmax |

### Model Configuration

- **Optimizer:** Adam
- **Loss function:** Categorical Crossentropy
- **Evaluation metric:** Accuracy
- **Epochs:** 15
- **Batch size:** 128
- **Validation split:** 20%

## Data Preprocessing

The following preprocessing steps are applied:

1. Load the Fashion MNIST dataset.
2. Reshape each image from 28 × 28 pixels into 784 features.
3. Normalize pixel values from the range 0–255 to 0–1.
4. Convert class labels into one-hot encoded vectors.
5. Train the model using the processed images.

## Model Evaluation

The model achieved the following results in the training run:

| Metric | Result |
|---|---:|
| Training accuracy (final epoch) | 89.23% |
| Validation accuracy (final epoch) | 88.04% |
| Test accuracy | 87.53% |
| Test loss | 0.3406 |

The model correctly classifies approximately 87.5% of the 10,000 test images.

These values are from the recorded run; results may vary slightly between training runs.

## Visualizations

The project generates the following visualizations:

### 1. Training and Validation Accuracy
Shows how accuracy changes across the 15 training epochs.

### 2. Training and Validation Loss
Helps identify learning progress and possible overfitting.

### 3. Confusion Matrix
Displays the actual versus predicted classes, helping identify categories that are frequently confused.

### 4. Sample Predictions
Displays sample clothing images with the model's predicted categories.

## Classification Report

The classification report provides precision, recall, and F1-score for each class.

| Class | Precision | Recall | F1-score |
|---|---:|---:|---:|
| T-shirt/top | 0.85 | 0.77 | 0.81 |
| Trouser | 0.99 | 0.96 | 0.98 |
| Pullover | 0.74 | 0.85 | 0.79 |
| Dress | 0.85 | 0.91 | 0.88 |
| Coat | 0.81 | 0.78 | 0.79 |
| Sandal | 0.98 | 0.95 | 0.97 |
| Shirt | 0.69 | 0.67 | 0.68 |
| Sneaker | 0.95 | 0.94 | 0.94 |
| Bag | 0.99 | 0.97 | 0.98 |
| Ankle boot | 0.93 | 0.97 | 0.95 |

The model performs particularly well on trousers, sandals, bags, and ankle boots. Shirts are more challenging to classify, likely because their visual appearance overlaps with other upper-body clothing categories.

## Installation

### Step 1: Clone the repository

```bash
git clone https://github.com/your-username/fashion-mnist-classification.git
cd fashion-mnist-classification
```

Replace `your-username` with your GitHub username and adjust the repository name if needed.

### Step 2: Install dependencies

```bash
pip install numpy matplotlib scikit-learn seaborn tensorflow
```

### Step 3: Run the project

Save the Python code in a file named `fashion_mnist.py` or run it in a Jupyter Notebook.

```bash
python fashion_mnist.py
```

The Fashion MNIST dataset will be downloaded automatically when it is first loaded, provided an internet connection is available.

## Project Structure

```text
fashion-mnist-classification/
│
├── fashion_mnist.py
├── README.md
└── requirements.txt
```

Optional `requirements.txt`:

```text
numpy
matplotlib
scikit-learn
seaborn
tensorflow
```

## Key Learnings

- Image preprocessing and normalization.
- One-hot encoding for multi-class classification.
- Building neural networks with TensorFlow and Keras.
- Using Dropout to reduce overfitting.
- Evaluating classification models using multiple metrics.
- Visualizing model performance with Matplotlib and Seaborn.
- Understanding class-wise prediction errors.

## Future Improvements

- Experiment with different network architectures.
- Tune the number of neurons, dropout rate, and learning rate.
- Add early stopping to reduce unnecessary training.
- Use a Convolutional Neural Network (CNN) to learn spatial image features.
- Display prediction confidence scores.
- Save the trained model for future predictions.

## Conclusion

This project demonstrates how a fully connected neural network can classify clothing images using deep learning. With a test accuracy of **87.53%**, the model provides a solid baseline for Fashion MNIST classification and can be improved further using convolutional neural networks.

## Author

**Your Name**

GitHub: `https://github.com/your-username`
