# Plant Nutritional Deficiency Detection

## Project Overview
This project uses Deep Learning techniques to identify nutritional deficiencies in plant leaves through image classification.

It focuses on three vegetables:
- Ashgourd
- Bittergourd
- Snakegourd

The project classifies each plant into three nutritional conditions:
- Fresh
- Nitrogen Deficiency
- Potassium Deficiency

## Dataset Information

The dataset contains 2,700 images divided into training, validation, and testing sets.

| Dataset | Images |
|---|---:|
| Training | 1,890 |
| Validation | 405 |
| Testing | 405 |
| **Total** | **2,700** |

There are 9 classes, with 300 images per class.

## Models Implemented

### 1. TensorFlow / Keras
- VGG16
- DenseNet121
- Transfer Learning

### 2. PyTorch Lightning
- Custom Convolutional Neural Network (CNN)

## Model Performance

| Model | Reported Accuracy |
|---|---:|
| VGG16 | 81.98% |
| DenseNet121 | 79.75% |

The PyTorch Lightning implementation is included as an experimental approach.

## Technologies Used
- Python
- TensorFlow
- Keras
- PyTorch
- PyTorch Lightning
- VGG16
- DenseNet121
- CNN
- Jupyter Notebook

## Repository Structure

```text
Plant-Nutritional-Deficiency-Detection/
│
├── Early_detection_plant_nutritional_deficiencies.ipynb
├── Early_Detection_Plant_nutritional_deficiency_Using_Lightning.ipynb
└── README.md
```

## How to Run

1. Clone this repository.
2. Install the required Python libraries.
3. Download or provide the dataset separately.
4. Update the dataset paths in the notebooks.
5. Open the notebooks in Google Colab or Jupyter Notebook.
6. Execute the cells sequentially.

## Note
The dataset and trained model files are not included in this repository. The notebooks contain the implementation and experimental workflow.

## Author
**Vaishnavi Raut**
