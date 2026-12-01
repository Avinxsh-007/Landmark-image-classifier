# Landmark Image Classifier

A deep learning project that classifies landmark images into 12 selected classes using MobileNetV2 transfer learning and TensorFlow.

## Project Overview

This project implements an image classification system using a pretrained MobileNetV2 model. It compares a baseline model with an augmented model to explore the effect of data augmentation on landmark image classification.

## Dataset

- Total available images: 95
- Number of landmark classes: 12
- Minimum images per selected class: 5
- Training/validation split: 80/20
- Image dimensions: 160 × 160

The dataset is loaded using `train.csv` and the corresponding JPG images stored in an `images/` directory.

## Technologies Used

- Python
- TensorFlow
- Keras
- MobileNetV2
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Model Architecture

**MobileNetV2 Transfer Learning**

- Pretrained ImageNet weights
- Frozen feature extraction layers
- Global Average Pooling
- Dropout
- Softmax classification layer

## Implementation Workflow

1. Dataset loading and filtering
2. Image preprocessing and resizing
3. Label encoding
4. Training and validation splitting
5. MobileNetV2 feature extraction
6. Baseline model training
7. Data augmentation and model training
8. Model comparison
9. Model evaluation
10. Sample predictions and visualization

## Evaluation

The project includes:

- Training and validation accuracy comparison
- Validation loss comparison
- Classification report
- Confusion matrix
- Sample predictions with confidence scores

*Actual evaluation results will be added after the final notebook execution.*

## Project Structure

```text
Landmark-image-classifier/
│
├── landmark_classifier.ipynb
├── README.md
└── .gitignore
```

## How to Run

1. Clone this repository.
2. Install the required Python libraries.
3. Place `train.csv` and the `images/` folder alongside the notebook.
4. Open the notebook in Jupyter.
5. Run all cells to train and evaluate the models.

## Author

Bandaru Gnana Surya Avinash
