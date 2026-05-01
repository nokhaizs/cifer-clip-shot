# Evaluating Zero-Shot Image Retrieval and Classification using CLIP on CIFAR-10

## Problem
This project investigates how well a frozen CLIP model can perform image retrieval and classification on CIFAR-10.

## Dataset
CIFAR-10 test set with 100 images per class, 1000 total images.

## Methods
1. Baseline CLIP retrieval
2. Prompt ensembling
3. Zero-shot image classification
4. Linear probe using CLIP embeddings

## Results
Include accuracy, Recall@1, Recall@5, F1 score, and confusion matrices.

## My Contribution
- Built the CIFAR-10 gallery
- Implemented CLIP image/text embedding pipeline
- Designed prompt templates
- Compared baseline prompts against prompt ensembling
- Added classification and linear probe evaluation
- Analysed errors using confusion matrices and top-5 retrieval images

## Reflection
This project helped me understand zero-shot learning, prompt engineering, image-text embeddings, and model evaluation.
Conclusion:
The results show that prompt ensembling improves retrieval performance over baseline prompts, but gains are limited. 
The linear probe significantly outperforms zero-shot classification, showing that learned representations from CLIP can be further improved with supervised learning.
Failure Analysis:
CLIP struggled with low-resolution CIFAR images, especially distinguishing similar classes such as cat vs dog.
Misclassifications often occurred when objects were small or unclear.
This suggests CLIP performs better on high-resolution natural images.
