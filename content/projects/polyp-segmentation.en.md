---
title: "Colorectal Polyp Segmentation (U-Net vs ResNet34-UNet++)"
description: "Comparison of a U-Net trained from scratch and a ResNet34-UNet++ pretrained on ImageNet for polyp segmentation on colonoscopy images."
project: "polyp-segmentation"
github: "https://github.com/abdoulayeDABO/unet-vs-resunetpp-polyp-segmentation"
---

![Gradio demo interface: original colonoscopy image, overlaid prediction and Dice / IoU metrics.](/img/projects/polyp-segmentation.png)

*Interactive Hugging Face Spaces demo — original image, overlaid predicted mask and Dice / IoU scores.*

## The problem

A polyp is a growth on the colon wall that can turn into cancer. On colonoscopy images, accurately delineating these lesions helps clinicians characterize them. The goal is to predict, for every pixel, whether it belongs to a polyp (1) or to the background (0).

> Educational and research project only. Not clinically validated; it must not be used to diagnose or screen patients.

## How it works

1. **Data**: **Kvasir-SEG** contains 1,000 annotated colonoscopy images split into 700 training, 150 validation and 150 test images.
2. **Models**: two approaches are compared on the same task:
   - a standard **U-Net** trained *from scratch*;
   - a **ResNet34-UNet++** whose encoder is pretrained on **ImageNet**.
3. **Training**: images resized to 128 × 128, normalized with ImageNet statistics, augmentations (horizontal and vertical flips, rotation up to 20°, brightness, contrast, saturation), **BCE + Dice** loss, **AdamW** optimizer and early stopping (patience of 20 epochs).
4. **Evaluation**: **Dice** and **IoU** scores on the 150 test images.
5. **Serving**: the model is published on the **Hugging Face Hub** and available through a live **Gradio** demo.

## Results

**Dice** scores on the 150 Kvasir-SEG test images:

| Training images | ResNet34-UNet++ (ImageNet) | U-Net (from scratch) |
|---|---|---|
| 70 images (10%) | **0.807** | 0.614 |
| 350 images (50%) | **0.866** | 0.768 |
| 700 images (100%) | **0.856** *(published model)* | 0.817 |

ImageNet pretraining brings a clear advantage from as few as 70 training images. Note: the two models differ both in architecture and pretraining, so the gap cannot be attributed to architecture alone.

## Limitations

- A single random seed: results were not averaged over multiple runs.
- No testing on other datasets or hospitals: generalization remains unknown.
- The 128 px resolution may hide small polyps and fine boundaries.
- This project does not replace clinical validation.

## Links

- **Live demo**: [huggingface.co/spaces/layeda/polyp-segmentation](https://huggingface.co/spaces/layeda/polyp-segmentation)
- **Pretrained model**: [huggingface.co/layeda/resunetpp-polyp](https://huggingface.co/layeda/resunetpp-polyp)
- **Training notebook**: [Kaggle](https://www.kaggle.com/code/abdoulayeda/unet-vs-resunetpp-image-segmentation)

**Stack:** PyTorch, Segmentation Models PyTorch, U-Net, ResNet34-UNet++, Gradio, Hugging Face.
