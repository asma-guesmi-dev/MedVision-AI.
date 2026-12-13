# MedVision-AI.
Multi-label chest X-ray classification using MobileNetV2 and Transfer Learning.

# MedVision AI – Multi-Label Chest X-ray Classification

## Project Overview

MedVision AI is an Artificial Intelligence project designed to classify chest X-ray images and identify five thoracic pathologies using Deep Learning.

The project uses **MobileNetV2 with Transfer Learning** to perform multi-label classification.

## Objectives

- Develop an intelligent chest X-ray classification system.
- Detect five thoracic pathologies.
- Apply Transfer Learning using a pretrained MobileNetV2 model.
- Evaluate the model using Precision, Recall, F1-score and AUC.

## Technologies Used

- Python
- TensorFlow / Keras
- MobileNetV2
- Scikit-learn
- NumPy
- Pandas
- Matplotlib
- Google Colab

## Dataset

The project uses the NIH ChestX-ray14 dataset.

- Selected images: 4,999
- Selected pathologies:
  - Infiltration
  - Effusion
  - Atelectasis
  - Nodule
  - Pneumothorax

The dataset is not included in this repository. It can be obtained from the [official NIH dataset page](https://nihcc.app.box.com/v/ChestXray-NIHCC).

## Methodology

1. Data collection and exploration.
2. Image preprocessing and resizing to 224 × 224.
3. Patient-level dataset splitting.
4. Multi-label classification using MobileNetV2.
5. Model training using Transfer Learning.
6. Threshold optimization using the validation set.
7. Evaluation on the test set.

## Model Architecture

- Pretrained MobileNetV2 (ImageNet).
- Global Average Pooling.
- Dense layer with 128 neurons and ReLU activation.
- Dropout (0.3).
- Output layer with 5 neurons and Sigmoid activation.

## Results

The model achieved a macro AUC of approximately **0.684** on the test set.

| Pathology | AUC |
|---|---:|
| Infiltration | 0.654 |
| Effusion | 0.785 |
| Atelectasis | 0.671 |
| Nodule | 0.569 |
| Pneumothorax | 0.743 |

## Project Files

- `MedVision_AI.ipynb`: Complete training and evaluation notebook.
- `MedVision_AI_Presentation.pptx`: Project presentation.
- `Demo_Video.mp4`: Project demonstration video.

## Demonstration

See the demonstration video included in this repository.

## Disclaimer

This project is developed for educational and academic purposes only. It is not intended for clinical diagnosis or medical decision-making.

## Author

Developed as an academic Artificial Intelligence project.
