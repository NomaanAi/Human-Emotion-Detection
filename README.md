# Human Emotions Detection

This project works on detecting human emotions from images using Deep Learning with TensorFlow and Keras. It classifies images into three specific emotion categories: **Angry**, **Happy**, and **Sad**.

## Project Overview

The goal of this project is to build an accurate image classification model capable of identifying human emotions. The project utilizes a Convolutional Neural Network (CNN) or similar architecture optimized for image recognition tasks. It integrates **Weights & Biases (WandB)** for experiment tracking and visualization.

## Dataset

The model is trained on the **Human Emotions Dataset** sourced from Kaggle.
- **Dataset Link:** [Human Emotions Dataset](https://www.kaggle.com/datasets/muhammadhananasghar/human-emotions-datasethes)
- **Classes:** 
  - Angry
  - Happy
  - Sad
- **Image Size:** 256x256 pixels

The dataset is automatically downloaded and extracted within the notebook using the Kaggle API.

## Requirements

To run this project, you need the following libraries:

*   TensorFlow
*   NumPy
*   Matplotlib
*   Seaborn
*   Scikit-learn
*   OpenCV (cv2)
*   Pillow (PIL)
*   Albumentations
*   WandB (Weights & Biases)
*   Kaggle (for dataset downloading)

You can install the dependencies using pip:

```bash
pip install tensorflow numpy matplotlib seaborn scikit-learn opencv-python pillow albumentations wandb kaggle
```

## Configuration

The training configuration is set as follows:

*   **Batch Size:** 32
*   **Image Size:** 256
*   **Learning Rate:** 0.001
*   **Epochs:** 20
*   **Number of Classes:** 3
*   **Filters:** 6
*   **Dense Units:** 1024, 128

## Usage

1.  **Setup Kaggle API:**
    *   Ensure you have your `kaggle.json` API token ready.
    *   The notebook will prompt you to upload this file to authenticate and download the dataset.

2.  **Setup WandB:**
    *   You will need a WandB account for experiment tracking.
    *   The notebook allows you to log in to WandB interactively.

3.  **Run the Notebook:**
    *   Open `Human_Emotions_Detection.ipynb` in Jupyter Notebook or Google Colab.
    *   Execute the cells sequentially to install dependencies, download data, preprocess images, build the model, and train it.

## Project Structure

*   `Human_Emotions_Detection.ipynb`: The main Jupyter Notebook containing the data pipeline, model architecture, training loop, and evaluation.

## Acknowledgments

*   Dataset provided by [Muhammad Hanan Asghar](https://www.kaggle.com/muhammadhananasghar) on Kaggle.
