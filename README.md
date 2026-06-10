# Computer Vision Using CNNs

A work-in-progress learning repository documenting my study of convolutional
neural networks (CNNs) and their application to computer vision.

## Current Progress

The project is currently in its setup and exploration stage. The main notebook
currently:

- imports PyTorch, NumPy, and scikit-learn;
- installs TorchMetrics for future model evaluation; and
- prepares access to scikit-learn's built-in sample images.

CNN layers, model training, and evaluation experiments will be added as the
project develops.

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
   pip install jupyter numpy scikit-learn torch torchmetrics
   ```

4. Open the notebook:

   ```bash
   jupyter notebook notebooks/CNNs.ipynb
   ```

## Learning Roadmap

- [x] Set up the notebook and core libraries.
- [ ] Explore image arrays and convolution operations.
- [ ] Study padding, stride, activation functions, and pooling.
- [ ] Build a CNN architecture with PyTorch.
- [ ] Train and evaluate an image-classification model.
- [ ] Visualize predictions and learned feature maps.

## Status

This repository is actively being developed as I learn CNNs. The roadmap and
notebook will be updated as new concepts and experiments are completed.
