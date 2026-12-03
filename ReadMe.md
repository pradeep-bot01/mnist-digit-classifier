# Handwritten Digit Recognition (MNIST)

I compared a classic SVM and a small CNN for recognising handwritten digits.

## Dataset
MNIST from the Keras datasets:
https://keras.io/api/datasets/mnist/
70,000 grayscale images (28 x 28 pixels), 60,000 for training and
10,000 for testing.

## What I did
1. Checked and cleaned the data (missing values, duplicates, outliers,
   types) and scaled pixels to 0-1
2. Trained an SVM baseline (first 10,000 training images)
3. Trained a small CNN (2 convolution layers, 5 epochs, all images)
4. Evaluated both on the 10,000 test images

## Results
| Model | Accuracy | Macro F1 |
|-------|----------|----------|
| SVM (10,000 training images) | 96.79% | 0.968 |
| Small CNN (60,000 training images) | 98.72% | 0.987 |

![Sample digits](sample_digits.png)
![Class balance](class_balance.png)
![Training curve](training_curve.png)
![CNN confusion matrix](cm_cnn.png)
![SVM confusion matrix](cm_svm.png)
![Model comparison](comparison.png)
![Wrong predictions](wrong_predictions.png)

## Insights
- The CNN beat the SVM by about 1.9 points (98.72% vs 96.79%). Part of this gap comes from the data: the SVM only saw 10,000 training images while the CNN saw 60,000, so the comparison is not fully fair.
- The SVM treats an image as 784 separate numbers. The CNN looks at small patches, so it can probably spot shapes like loops and lines wherever they appear.
- The digit 9 was the hardest for the CNN (F1 0.982). The most common mix-up was true 4 predicted as 9 (15 times). The SVM also found 9 the hardest (F1 0.954).
- The CNN did not overfit in 5 epochs: validation accuracy stayed at or above train accuracy. Five epochs is too short to say what would happen with longer training.
- Many of the CNN's wrong predictions were messy handwriting that a person might also misread. Limits: only 5 epochs, no tuning, and MNIST is a clean dataset, so real handwriting could score lower. Next time I would train the SVM on all 60,000 images and test on my own handwriting.

## How to run
Open the notebook in Google Colab and choose Runtime, then Run all.
Or run: pip install -r requirements.txt

## Files
- mnist_digits.ipynb: the full notebook
- mnist_cnn.keras: the trained CNN
