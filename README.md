# Water Segmentation using SegFormer

A semantic segmentation pipeline built with Hugging Face `transformers` and PyTorch, fine-tuned on the **Water Segmentation Dataset (`gvclsu/water-segmentation-dataset` / `water_v2`)** to detect and segment water bodies in images.

---

## Model Overview

| Property | Details |
| :--- | :--- |
| **Architecture** | SegFormer (`SegformerForSemanticSegmentation`) |
| **Backbone / Base Model** | `nvidia/segformer-b2-finetuned-ade-512-512` (MiT-B2) |
| **Task** | Binary Semantic Segmentation |
| **Classes** | `0`: Background, `1`: Water |
| **Input Size** | 512 × 512 (RGB) |
| **Total Parameters** | ~27.35 Million |
| **Weight Format** | `safetensors` (~110 MB) |
| **Training Epochs** | 15 |
| **Optimizer** | AdamW (`lr=6e-5`, `weight_decay=0.01`) |
| **Loss Function** | Weighted Cross-Entropy + Dice Loss |
| **Best Val Water IoU** | **0.7486 (74.86%)** (Epoch 13) |

---

## Dataset Structure

Downloaded via `kagglehub` (`gvclsu/water-segmentation-dataset`, version 4, `water_v2`):

```text
water_v2/water_v2/
├── JPEGImages/
│   ├── galway-city/
│   │   ├── 2019-08-03-10-31-00.jpg
│   │   └── ...
│   └── <other_scenes>/
└── Annotations/
    ├── galway-city/
    │   ├── 2019-08-03-10-31-00.png
    │   └── ...
    └── <other_scenes>/
