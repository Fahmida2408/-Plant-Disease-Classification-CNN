# Plant Disease Classification Using Custom CNN

## Project Overview
This project develops a deep learning-based plant disease classification system using a customized Convolutional Neural Network (CNN).

The model classifies 38 plant health and disease categories using the PlantVillage dataset.

## Research Objectives
- Develop a customized CNN architecture.
- Perform image preprocessing and augmentation.
- Classify plant diseases from leaf images.
- Evaluate model performance using classification metrics.
- Analyze classification errors using a confusion matrix.

## Dataset Information

| Attribute | Value |
|---|---:|
| Dataset | PlantVillage |
| Total Images | 54,304 |
| Training Images | 37,167 |
| Validation Images | 6,189 |
| Testing Images | 10,948 |
| Number of Classes | 38 |

Dataset source: https://github.com/spMohanty/PlantVillage-Dataset

## Model Architecture
The custom CNN includes:
- Convolutional layers
- Batch normalization
- ReLU activation
- Max pooling
- Dropout
- Global average pooling
- Fully connected layers
- Softmax output layer

## Experimental Results

| Evaluation Metric | Result |
|---|---:|
| Test Accuracy | 94.94% |
| Test Loss | 0.1768 |
| Macro F1-score | 0.92 |
| Weighted F1-score | 0.95 |

## Technologies Used
- Python
- TensorFlow and Keras
- NumPy and Pandas
- Matplotlib
- OpenCV
- Google Colab

## Repository Contents
- Final Jupyter Notebook
- Model implementation
- Training and evaluation procedures

## Limitations
The model was evaluated using the PlantVillage dataset. Additional validation using real-world agricultural images is necessary.

## Future Work
- Transfer learning
- Real-world image testing
- Explainable AI
- Mobile application development

## Team Members
1. Fahmida Rahman
2. Muntassir Ahmed Nafi
3. Mufazzal Hasan Khan Midad

## Course
Neural Networks and Deep Learning (NNDL)
