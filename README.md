# U-Net-Facial-Feature-Extraction
Deep learning-based facial feature extraction, semantic segmentation and cosine similarity-based image matching using U-Net, TensorFlow and OpenCV.
# Deep Learning-Based Facial Feature Extraction Using U-Net

## Project Overview

This project implements a deep learning-based system for facial feature extraction, semantic segmentation and image matching using the U-Net architecture.

The model segments facial regions such as skin, hair, eyes, eyebrows, nose, lips and mouth. Cosine similarity is used to compare extracted facial masks with reference images.

This project was developed as part of our final-year engineering project.

## Key Features

- Facial image preprocessing and normalization
- U-Net-based semantic segmentation
- Facial feature extraction using RGB masks
- MTCNN-based face detection
- Cosine similarity-based image matching
- JPG and PNG image support
- Segmentation performance evaluation
- Visualization of predicted facial masks

## Technologies Used

- Python
- TensorFlow
- Keras
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- MTCNN
- Google Colab

## Dataset

The project uses the CelebAMask-HQ dataset.

| Parameter | Value |
|---|---|
| Total Images Used | 500 |
| Training Images | 400 |
| Testing Images | 100 |
| Training Split | 80% |
| Testing Split | 20% |
| Input Resolution | 256 x 256 x 3 |

Dataset: https://github.com/switchablenorms/CelebAMask-HQ

## System Architecture

Input Facial Image
        |
        v
Image Preprocessing
        |
        v
U-Net Segmentation Model
        |
        v
Facial Feature Extraction
        |
        v
Mask Processing
        |
        v
Cosine Similarity-Based Matching
        |
        v
Final Output

## Model Architecture

The U-Net architecture consists of:

- Encoder: Extracts spatial and semantic features.
- Bottleneck: Captures high-level feature representations.
- Decoder: Reconstructs spatial information.
- Skip Connections: Preserve fine-grained image features.
- Output Layer: Generates facial segmentation masks.

## Model Performance

| Metric | Training | Testing |
|---|---:|---:|
| Binary Cross-Entropy Loss | 0.2600 | 0.2834 |
| Foreground Pixel Accuracy | 85.88% | 83.76% |
| Foreground IoU | 80.52% | 77.77% |
| Dice Coefficient | 89.21% | 87.49% |
| MAE | 0.1483 | 0.1587 |

## Additional Evaluation Results

| Metric | Result |
|---|---:|
| Multiclass Pixel Accuracy | 73.68% |
| Mean Region IoU | 19.95% |
| Mean Region Dice | 26.41% |
| Exact-Image Retrieval Accuracy | 68.00% |
| Average Best-Match Similarity | 74.20% |
| Average Inference Time | 33.25 ms |
| Peak GPU Memory Allocation | 75.66 MiB |

Inference was benchmarked using an NVIDIA T4 GPU in Google Colab.

## Segmentation Results

![Segmentation Results](results/segmentation_output.png)

## Training Performance

### Training and Validation Accuracy

![Accuracy](results/training_accuracy.png)

### Training and Validation Loss

![Loss](results/training_loss.png)

## Installation

Clone the repository:

```bash
git clone https://github.com/rajyash8/U-Net-Facial-Feature-Extraction.git

cd U-Net-Facial-Feature-Extraction

pip install -r requirements.txt
```

Open Major_Project.ipynb in Google Colab or Jupyter Notebook.

Download the CelebAMask-HQ dataset separately and configure the dataset paths before execution.

## Limitations

- Training was performed on a subset of 500 images.
- Smaller facial regions require improved segmentation.
- Exact-image retrieval accuracy does not represent identity-based face recognition accuracy.
- Unknown-face rejection has not been implemented.
- Per-region evaluation uses nearest-colour decoding of RGB masks.

## Future Improvements

- Training on a larger dataset
- Class-specific semantic segmentation
- Improved loss functions for smaller facial regions
- Identity-based recognition evaluation
- Unknown-face rejection
- Real-time facial segmentation

## Applications

- Facial feature analysis
- Computer vision research
- Semantic image segmentation
- Image retrieval
- Facial image processing

## Author

Yash Raj

Final Year - Electronics and Communication Engineering

Nitte Meenakshi Institute of Technology, Bengaluru

GitHub: https://github.com/rajyash8

## Acknowledgements

- CelebAMask-HQ Dataset
- U-Net Research Paper
- TensorFlow and Keras
- OpenCV

Developed for academic and research purposes.
