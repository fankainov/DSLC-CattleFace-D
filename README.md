# DSLC Cattle Face Identification Dataset D

## Dataset Overview

Dataset D is a self-collected cattle face image dataset used to evaluate identification performance in the study “DSLC: Dense Sampling and Local Correspondence Supervision for Cattle Face Identification.”

The processed dataset contains **763 cattle face images from 57 individual cattle**, organized by identity. These numbers refer to the cropped images included in the experiments, rather than the number of original videos or the total number of video frames.

## Downloads

| Content | Download |
|---|---|
| Original recorded videos | [original_videos.zip](https://github.com/fankainov/DSLC-CattleFace-D/releases/download/v1.0/original_videos.zip) |
| Cropped cattle face images | [D.zip](https://github.com/fankainov/DSLC-CattleFace-D/releases/download/v1.0/D.zip) |

The files are distributed as assets of release **v1.0**.

## Data Source

The original videos were recorded on **19 May 2026** at **Tuxing Animal Husbandry Co., Ltd., Tumxuk, Xinjiang, China**.

Recording was conducted with permission from the farm under routine husbandry conditions.

## Acquisition Device

The videos were recorded using a **Redmi K70 smartphone**, equipped with a **50 MP + 8 MP + 2 MP** rear camera system.

## Frame Extraction and Face Cropping

Frames were extracted from the recorded videos, and rectangular cattle face regions were manually selected and cropped. The cropped images were organized by cattle identity.

Dataset D did not undergo rotational alignment. During model evaluation, cattle face images were resized to **112 × 112 pixels**, converted to RGB, and normalized using the ImageNet mean and standard deviation.

The released cropped images retain their stored dimensions before model-input resizing. Resizing and normalization are performed during model preprocessing.

## File Organization

The cropped image archive contains identity folders numbered **01–57**:

```text
D/
├── 01/
│   ├── frame_..._cowhead_01.jpg
│   └── ...
├── 02/
│   └── ...
└── 57/
    └── ...
```

Each identity folder contains images of one animal. Folder names and image filenames are retained from the experimental dataset.

The original videos are provided separately in `original_videos.zip`.

## Experimental Use

In the experiments reported in this study, dataset D was used to evaluate cattle face identification. It was not used to train the feature extraction model or select checkpoints.

Reproducing the reported results requires the same preprocessing procedures and gallery–query splits as those used in the paper. The two downloads above contain the original videos and cropped images; they do not provide the evaluation protocols separately.

## Contact

For questions about the dataset, please contact:

- Leifeng Guo: [guoleifeng@caas.cn](mailto:guoleifeng@caas.cn)
- Zhongming Jin: [jinzhongming@xjau.edu.cn](mailto:jinzhongming@xjau.edu.cn)
