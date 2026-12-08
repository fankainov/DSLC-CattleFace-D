# DSLC Cattle Face Identification Dataset D

## Dataset Overview

Dataset D is a self-collected cattle face image dataset used to evaluate identification performance in the study “DSLC: Dense Sampling and Local Correspondence Supervision for Cattle Face Identification.”

The processed dataset used in this study contains **763 cattle face images from 57 individual cattle**, organized by identity. These numbers refer to the cropped images included in the experiments, rather than the number of original videos or the total number of video frames.

## Data Source

The original videos were recorded on **19 May 2026** at **Tuxing Animal Husbandry Co., Ltd., Tumxuk, Xinjiang, China**.

Recording was conducted with permission from the farm under routine husbandry conditions.

## Acquisition Device

The videos were recorded using a **Redmi K70 smartphone**, equipped with a **50 MP + 8 MP + 2 MP** rear camera system.

## Frame Extraction and Face Cropping

Frames were extracted from the recorded videos, and rectangular cattle face regions were manually selected and cropped to produce images for identity recognition. The cropped images were organized by cattle identity.

Dataset D did not undergo rotational alignment. During model evaluation, cattle face images were resized to **112 × 112 pixels**, converted to RGB, and normalized using the ImageNet mean and standard deviation.

Resizing and normalization are model-input preprocessing operations. The original videos and processed cattle face images are stored separately.

## File Organization

```text
original_videos/
    Original recorded videos.

cropped/
    Manually cropped cattle face images, organized into folders by identity.

annotations.csv
    Correspondence between cattle face images and their source videos,
    together with cattle identity labels.

protocols/
    Gallery and query image lists used for evaluation in the paper.
```

## Experimental Use

In the experiments reported in this study, dataset D was used to evaluate cattle face identification. It was not used to train the feature extraction model or select checkpoints.

## Contact

For questions about the dataset, please contact:

- Leifeng Guo: [guoleifeng@caas.cn](mailto:guoleifeng@caas.cn)
- Zhongming Jin: [jinzhongming@xjau.edu.cn](mailto:jinzhongming@xjau.edu.cn)
