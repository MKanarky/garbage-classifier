# Garbage Image Classifier

A convolutional neural network that sorts photos of waste into 10 categories, such as glass, metal, paper and batteries, to support automated recycling. Built from scratch in TensorFlow/Keras.

## Results

**67.9% accuracy on 2,448 held-out images** (macro F1 0.668) across 10 classes.

| Best classes (F1) | Weakest classes (F1) |
|---|---|
| Clothes 0.84 | Metal 0.55 |
| Cardboard 0.79 | Trash 0.57 |
| Battery 0.75 | Plastic 0.60 |

The held-out images were also used to decide when to stop training, so this is a validation score.

![Confusion matrix](images/confusion_matrix.png)

## How it works

- 12,259 images, resized to 224×224 and split 80/20
- Augmentation on the training images: rotation, shifts, brightness and flips
- Class weights, because there are far fewer trash images than clothes images
- Four convolutional blocks with batch normalisation, then a dense layer with dropout

## What could be better

Accuracy was still rising slowly at the last epoch. Starting from a pretrained network such as MobileNet or EfficientNet, and keeping a separate test set, are the natural next steps.

## Run it

1. Download the [Garbage Dataset](https://www.kaggle.com/datasets/sumn2u/garbage-classification-v2) (Suman Kunwar, CC BY 4.0).
2. Save it to your Google Drive as `archive.zip`.
3. Open `garbage_classifier.ipynb` in Google Colab with a GPU runtime and select **Run all**.

## Team

University group project.
