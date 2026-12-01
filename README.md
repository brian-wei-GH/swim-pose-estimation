# Swim Pose Estimation with SAM2 and YOLOv11

A computer vision research project developed at San Jose State University, focusing on underwater swimmer segmentation, human pose estimation, and swimming posture classification.

## Project Overview

Underwater environments introduce significant challenges to computer vision, including image distortion, background interference, and small-object detection.

This project integrates Segment Anything Model 2 (SAM2) and YOLOv11 to address these challenges through image segmentation, pose estimation, and customized model training.

## Technical Approach

- Video preprocessing and frame extraction
- Swimmer segmentation using SAM2
- Human joint keypoint extraction using YOLOv11 Pose
- Custom dataset construction and annotation
- YOLOv11l model training and fine-tuning
- Performance evaluation and baseline comparison

## Dataset

- Total images: 242
- Swimming posture classes: 3
- Training / Testing / Validation: 90% / 5% / 5%

## Experimental Results

| Metric | Result |
|---|---:|
| mAP50 | 92% |
| mAP50-95 | 81% |
| Precision | 87% |
| Recall | 89% |

The customized model demonstrated improved swimming posture detection in the evaluated underwater scenarios compared with the official pretrained model.

## Technologies

Python · SAM2 · YOLOv11 · Computer Vision · Image Segmentation · Pose Estimation · Deep Learning

## Research Report

[View Full Research Report (PDF)](./Swim_Pose_Estimation_Report.pdf)

## Limitations and Future Work

- Limited dataset size
- Small-object detection challenges
- Segmentation errors in complex underwater environments
- Manual data annotation requirements

## Author

Teng-Wei Huang

San Jose State University

2024

## Repository Scope

This repository contains the research report and project documentation.
