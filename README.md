# Overview

Agricultural pests are one of the most significant threats to global food security and farmer livelihoods.

Pests are responsible for massive crop yield losses annually, often devouring substantial portions of harvests before they can reach the market.

Effective pest management is critical not only for economic stability but also for ensuring sustainable food production for a growing population.

Traditional pest control methods often rely on the blanket application of chemical pesticides, which can be expensive, environmentally damaging, and harmful to non-target beneficial insects.

Manual monitoring (scouting) is labor-intensive and requires expert knowledge to distinguish between benign insects and harmful pests.

By leveraging Computer Vision and Deep Learning, we aim to move towards Precision Agriculture — automating the detection process to enable targeted treatment, reducing chemical usage and saving crops.


---


# Description

In this competition, the goal is to develop a robust object detection model capable of locating and classifying agricultural pests across 24 distinct classes using the dataset.

Unlike standard object detection tasks, this challenge presents unique difficulties characteristic of "in-the-wild" agricultural environments:

- **Complex Backgrounds:** Pests are often photographed on leaves or soil, providing natural camouflage.
- **Scale Variation:** The relative size of pests varies significantly depending on the camera distance and the pest species.
- **High Density:** Multiple pests may appear in a single frame, requiring precise bounding box separation.

Participants must design a system that outputs the bounding box coordinates and the specific class label for every pest detected in the test images.

This task combines object localization with multi-class classification.

---

# Evaluation

Submissions are evaluated on **Mean Average Precision (mAP)** at an IoU threshold of `0.5`.

The metric calculates the average precision for each class and then averages them across all 24 classes.

A predicted bounding box is considered a **True Positive** if the overlap (**IoU**) with the ground truth is greater than `0.5`.

---

# Submission File

For each Image ID in the test set, you must predict a bounding box and class for all pests.

The file should contain a header and have the following format:

```text
ImageID,PredictionString
image_01.jpg,beetle 0.9 10 10 50 50 cricket 0.8 100 100 150 150
image_02.jpg,
```

---

## Submission Format

### ImageID

The filename of the image.

### PredictionString

A space-separated string for every detected object in that image, formatted as:

```text
Label Confidence X_min Y_min X_max Y_max
```

If multiple objects are detected, append them to the same string separated by spaces.

If no objects are detected, leave the `PredictionString` blank.

---

# Important Note

We are using:

```text
[X_min, Y_min, X_max, Y_max]
```

coordinates (**absolute pixel values**), NOT:

- normalized `(0-1)` coordinates
- `x_center`
- `y_center`

Please convert your model outputs accordingly.
