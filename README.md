# Computer Vision Using CNNs

A work-in-progress learning repository documenting my study of convolutional
neural networks (CNNs) and their application to computer vision.

## Current Progress

The main notebook currently explores:

- image loading, tensor conversion, channel ordering, cropping, and plotting;
- convolutional filters, feature maps, max pooling, average pooling, and global
  average pooling;
- custom depthwise separable and residual layers;
- a ResNet-34-style architecture built with PyTorch;
- pretrained ConvNeXt inference with ImageNet class labels;
- Flowers102 data loading and transfer-learning preparation;
- image augmentation and bounding-box transformations; and
- a preliminary flower-localization model.

## Repository Structure

```text
Computer-Vision-Using-CNNs/
|-- notebooks/
|   `-- CNNs.ipynb
|-- .gitignore
`-- README.md
```

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/shaheeeeeeeeem/Computer-Vision-Using-CNNs.git
   cd Computer-Vision-Using-CNNs
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   ```

   On Windows:

   ```powershell
   .venv\Scripts\Activate.ps1
   ```

   On macOS or Linux:

   ```bash
   source .venv/bin/activate
   ```

3. Install the packages used by the notebook:

   ```bash
   pip install jupyter matplotlib numpy scikit-learn torch torchmetrics torchvision
   ```

4. Open the notebook:

   ```bash
   jupyter notebook notebooks/CNNs.ipynb
   ```

## Learning Roadmap

- [x] Set up the notebook and core libraries.
- [x] Explore image arrays and convolution operations.
- [x] Study padding, stride, activation functions, and pooling.
- [x] Build CNN and ResNet-style architectures with PyTorch.
- [x] Run inference with a pretrained ConvNeXt model.
- [x] Prepare Flowers102 for transfer learning.
- [x] Explore image augmentation and bounding boxes.
- [ ] Train and evaluate an image-classification model.
- [ ] Visualize predictions and learned feature maps.

## Status

This repository is actively being developed as I learn CNNs. The roadmap and
notebook will be updated as new concepts and experiments are completed.
