# Automated Livestock Weight Estimation Using Computer Vision and Machine Learning

## Abstract

This repository presents a research-oriented framework for **non-contact estimation of live weight and morphological parameters of livestock** using **computer vision, photogrammetry, and machine learning methods**.  
The proposed approach integrates **deep convolutional neural networks, stereoscopic vision, and regression-based neural models** to estimate the live weight of animals without physical weighing.

The system is designed to be adaptable to various livestock monitoring scenarios and can be extended to smart farming, precision agriculture, and automated animal health assessment systems.

---

## Research Motivation

Accurate estimation of live weight is a key indicator of animal health, productivity, and feeding efficiency. Traditional weighing methods are labor-intensive, stressful for animals, and economically inefficient for large-scale farms.

This work explores **vision-based alternatives** that leverage recent advances in **deep learning and 3D perception** to provide scalable and automated solutions for livestock analysis.

---

## Method Overview

The proposed methodology consists of the following stages:

1. **Animal Detection and Segmentation**  
   Deep convolutional neural networks are used to localize and segment animals in RGB images.

2. **Breed Identification**  
   A classification model identifies the animal breed, which is used as an additional predictive feature.

3. **Geometric Parameter Extraction**  
   Stereoscopic vision and photogrammetric methods are applied to recover key body dimensions:
   - Withers height (WH)
   - Hip height (HH)
   - Body length (BL)
   - Hip width (HW)

4. **Live Weight Estimation**  
   A regression-based neural network estimates live weight (LW) using extracted geometric parameters and breed information.

5. **Optional 3D Data Integration**  
   Depth cameras and 2.5D/3D depth maps can be incorporated to improve robustness and accuracy.

---

## Machine Learning and Computer Vision Techniques

- Convolutional Neural Networks (CNN)
- Mask R-CNN for object detection and instance segmentation
- Multilayer Perceptrons (MLP)
- Backpropagation-based neural training
- Transfer learning
- Data augmentation
- Stereo vision and depth map reconstruction
- Pose normalization and background removal

---

## System Architecture (Conceptual)

The system follows a modular and extensible architecture:

- **Sensor Layer**: RGB and depth cameras  
- **Preprocessing Layer**: Image normalization, background removal, pose alignment  
- **Intelligent Layer**: Detection, classification, regression models  
- **Data Layer**: Reference image database and measurement storage  
- **Visualization Layer**: Analytical and monitoring interfaces  

---

## Input and Output Data

### Input
- RGB images of livestock
- Stereo image pairs or depth maps
- Camera calibration parameters (optional)

### Output
- Identified animal breed
- Estimated morphological parameters (WH, HH, BL, HW)
- Predicted live weight (LW)

---

## Experimental Scope

The framework has been evaluated using multiple neural network architectures and data representations. Experimental results demonstrate the feasibility of combining **stereo vision and deep learning models** for accurate live weight estimation in unconstrained environments.

The approach is designed to generalize across different breeds and acquisition conditions.

---

## Potential Applications

- Precision livestock farming
- Automated animal health monitoring
- Smart agriculture and IoT-based farm systems
- Breeding and selection support systems
- Autonomous monitoring platforms (e.g., drones, mobile devices)

---

## Authors

- **Mykola Kolisnyk**  
- **Oleksandr Bezsonov**  
- **Oleksandr Yeliseev**  
- **Oleh Iliunin**  
- **Yurii Mehel**  
- **Oleh Rudenko**  
- **Oleh Sotnykov**  
- **Oleksandr Torba**  
- **Oleksandr Sahaidachnyi**

---

## Citation

If you use this repository or its concepts in academic work, please cite it as:

```bibtex
@misc{Assessment-of-thinness-parameters-based-on-methods-of-machine-learning-and-computer-vision,
  title        = {Automated Livestock Weight Estimation Using Computer Vision and Machine Learning},
  author       = {Oleh Iliunin, Oleh Rudenko and others},
  year         = {2024},
  note         = {Research framework and experimental methodology}
}
