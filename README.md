# MFENet
# MFENet

**MFENet: A Multi-Cue Feature Enhancement Network for Camouflaged Object Detection**

This repository provides the implementation of MFENet, a camouflaged object detection (COD) network that uses edge and texture cues to guide feature sampling and fusion during decoding.

## Overview

MFENet uses PVTv2-B4 as its backbone and contains three main components:

- **CSEP** generates semantically guided edge priors through top-down semantic modulation and cross-scale feature fusion.
- **DBTE** combines learnable convolutional features with Laplacian responses to extract texture representations and high-frequency cues.
- **HGANet** integrates multi-scale features and visual cues during decoding. Its MCGA module guides deformable sampling, while its CGC module assigns spatially varying weights to mask-, edge-, and texture-related responses.

## Requirements

Please install the dependencies specified in the environment configuration provided in this repository.

> TODO: Add the tested Python, PyTorch, CUDA, and dependency versions.

## Datasets

MFENet is trained on the training splits of **CAMO** and **COD10K**. Evaluation is conducted on the CAMO and COD10K test splits and the complete **CHAMELEON** and **NC4K** datasets.

Please download each dataset from its official source and update the dataset paths in the configuration files.

> TODO: Document the expected dataset directory structure and configuration fields.

## Training

The reported training configuration is as follows:

| Setting | Value |
|---|---:|
| Backbone | PVTv2-B4 |
| Input size | \(416 \times 416\) |
| Optimizer | AdamW |
| Initial learning rate | \(7.5 \times 10^{-5}\) |
| Weight decay | \(1.5 \times 10^{-4}\) |
| Batch size | 8 |
| Training epochs | 100 |
| GPU | NVIDIA RTX 3090 |

> TODO: Add the verified training command and configuration-file path.

## Evaluation

The reported evaluation metrics are:

- Structure-measure (\(S_\alpha\))
- Enhanced-alignment Measure (\(E_\phi\))
- Weighted F-measure (\(F_\beta^w\))
- Mean Absolute Error (MAE)

During inference, predicted masks are resized to the original image dimensions before evaluation.

> TODO: Add the verified evaluation and inference commands.
