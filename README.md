# Fashion-MNIST Classification with Convolutional Neural Networks

## Overview
This project focuses on classifying images from the Fashion-MNIST dataset using a Convolutional Neural Network (CNN). The notebook demonstrates data preparation, model definition (with and without batch normalization), training, and evaluation of the CNN's performance.

## Table of Contents
1.  [Setup](#Setup)
2.  [Dataset Preparation](#Dataset-Preparation)
3.  [Model Architecture](#Model-Architecture)
4.  [Training and Evaluation](#Training-and-Evaluation)
5.  [Results](#Results)
6.  [Authors](#Authors)

## Setup
Before running the notebook, ensure you have the necessary libraries installed. The notebook uses `torch`, `torchvision`, `matplotlib`, `pandas`, and `numpy`.

```bash
%pip install pandas numpy matplotlib
%pip install torch==2.8.0+cpu torchvision==0.23.0+cpu torchaudio==2.8.0+cpu --index-url https://download.pytorch.org/whl/cpu
```

## Dataset Preparation
The Fashion-MNIST dataset is loaded and transformed. The images are resized to 16x16 pixels and converted to PyTorch tensors. Separate datasets are created for training and validation.

### Transforms Applied:
*   `transforms.Resize((IMAGE_SIZE, IMAGE_SIZE))`: Resizes images to 16x16.
*   `transforms.ToTensor()`: Converts images to PyTorch tensors.

## Model Architecture
The notebook provides two CNN architectures:
1.  **`CNN_batch`**: A Convolutional Neural Network with Batch Normalization layers after each convolutional layer and before the final linear layer.
2.  **`CNN`**: A standard Convolutional Neural Network without Batch Normalization.

Both models use two convolutional layers followed by ReLU activation and max-pooling, and then a fully connected layer for classification.

## Training and Evaluation
The model is trained using the SGD optimizer with a learning rate of 0.1 and Cross Entropy Loss as the criterion. The training process involves iterating over multiple epochs, calculating the loss, performing backpropagation, and updating model weights.

During training, the model's accuracy is evaluated on the validation dataset after each epoch. The cost (loss) and accuracy are tracked over epochs.

## Results
The training progress is visualized by plotting the cost and accuracy over the training epochs. This allows for an understanding of how well the model learns and generalizes to unseen data.

## Authors
*   [Joseph Santarcangelo](https://www.linkedin.com/in/joseph-s-50398b136/)
*   [Michelle Carey](https://www.linkedin.com/in/michelleccarey/)
*   [Mavis Zhou](https://www.linkedin.com/in/jiahui-mavis-zhou-a4537814a/)