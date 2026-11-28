# Dataset Preprocessing

This script prepares the dice face image dataset for deep learning model training.

## Features
- Detects corrupted images
- Performs basic Exploratory Data Analysis (EDA)
- Counts images in each dice face class
- Displays image size statistics
- Splits dataset into training, validation, and testing sets
- Applies image resizing and cropping
- Performs data augmentation
- Converts images into tensors
- Normalizes image pixel values

## Dataset Split
| Set | Percentage |
|---|---:|
| Training | 70% |
| Validation | 15% |
| Testing | 15% |

## Image Processing
- Resize: 256 pixels
- Center Crop: 224 × 224
- Augmentation: Horizontal flip, rotation, and color jitter
- Normalization: Mean 0.5, standard deviation 0.5

## Requirements
- Python
- Pillow
- PyTorch
- Torchvision

## Usage
Place the original dataset inside the `dataset/` directory, organized by dice face classes.

Run the script to check images, analyze the dataset, create the split folders, and define image transformation pipelines.

## Output
The processed dataset is organized into:

```text
split2_701515/
├── train/
├── val/
└── test/
```

Each folder contains images grouped by dice face class.
