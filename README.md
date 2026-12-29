# Swin Transformer — Image Classification Experiment

## About

This is my first hands-on experiment with the Swin Transformer architecture.

I explored Microsoft’s official implementation and experimented with the pretrained Swin-Tiny model to understand how transformer-based image classification works.

## What I explored

* Setting up the official Swin Transformer repository.
* Loading the Swin-Tiny architecture.
* Understanding pretrained checkpoint loading.
* Running inference using PyTorch.
* Image preprocessing and normalization.
* Extracting Top-5 ImageNet predictions.
* Measuring inference time using a GPU.

## Model Details

Parameter	Details
Architecture	Swin Transformer
Variant	Swin-Tiny
Input Resolution	224 × 224
Dataset	ImageNet
Number of Classes	1000
Parameters	~28.29 Million
Framework	PyTorch

## Experiments

The pretrained model was tested on a sample image.

The model successfully generated Top-5 predictions with their corresponding confidence scores.

### Sample Input Image

![Sample dog image](dog.jpeg)
photo - Unsplash by @jpninanjohn

## Environment

* Google Colab
* NVIDIA Tesla T4 GPU
* Python
* PyTorch

## References

- [Official Microsoft Swin Transformer Repository](https://github.com/microsoft/Swin-Transformer)
- [Swin Transformer Research Paper](https://arxiv.org/abs/2103.14030)

⸻

This repository is part of my ongoing learning and experimentation with deep learning architectures.
