# Image Compression using SVD

A beginner ML/linear algebra project that uses **Singular Value Decomposition (SVD)** to compress images.

## What it does
Decomposes a grayscale image matrix into its singular values and reconstructs it using only a fraction of them — showing how much information can be preserved with far less data.

## Results
By using just 64 singular vectors, the image is reconstructed at only **3.7% of the original size**.

## How to run
1. Clone the repo
2. Install dependencies:
```bash
   pip install -r requirements.txt
```
3. Add your image as `theboi.jpeg` (or change the filename in the notebook)
4. Run `ImageCompressionSVD.ipynb`

## Dependencies
- numpy
- Pillow
- matplotlib
- torch
