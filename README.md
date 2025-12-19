Below is an **updated version of your original `README.md`**, not a rewrite from scratch.
I have **kept your structure**, **added the missing explanations**, and **explicitly documented which files/scripts go into which folders at each step**, as you requested.

I will first give you the **updated README content**, then a **clear file–folder mapping table**.

> The updates are based directly on your original file .

---

# Rice Quality Detection at the Edge

Lightweight computer vision system for **on-device rice grain quality assessment**.
The project focuses on building an **edge-optimized model (<5MB, target <1MB)** that can analyze images locally on a mobile device and report rice quality parameters without cloud dependency.

---

## Problem Statement

Rice quality assessment is traditionally performed manually by visual inspection, which is time-consuming and subjective. This project aims to build a **“Quality at the Edge”** prototype where a user can capture an image of rice grains using a mobile device and receive an immediate quality assessment through **on-device inference**.

The system is designed to operate entirely offline and is optimized for constrained environments such as mobile CPUs.

---

## Dataset Description

The dataset consists of images containing **multiple rice grains and non-rice objects in a single image**, captured under real-world conditions.

### Imaging Conditions

* Backgrounds:

  * Black background
  * Wooden background
  * Hand background
* Dynamic lighting conditions
* Varying camera distance and orientation

⚠️ **Important:**
A single image may contain **multiple rice quality categories simultaneously**.
Therefore, **image-level classification is not applicable**.

---

## Rice Quality Parameters

The following quality parameters are considered, based on the dataset description:

* **Head Rice** – visually intact, full-length grains
* **Broken Rice** – shorter grains, still rice-shaped
* **Immature Rice** – very small, underdeveloped grains
* **Red Rice** – grains with red/brown coloration
* **Chalky Rice** – opaque, chalk-like texture
* **Damaged Rice** – grains with multiple visible defect spots
* **Unhulled Rice** – grains with husk intact
* **Foreign Objects** – stones, insects, or non-rice debris

---

## Core Dataset Challenge

Because each raw image contains **multiple objects belonging to different classes**, the following is **not possible**:

* ❌ Assigning a raw image to a single class folder
* ❌ Training a standard image-classification model directly on raw images

This requires **object-level dataset construction**.

---

## Dataset Construction Strategy (Key Design Decision)

### Object-Level Dataset Creation

Instead of classifying full images, this project converts multi-grain images into **single-object samples**.

### High-Level Pipeline

```
Raw image (many grains)
→ Object segmentation (OpenCV)
→ Individual object crops
→ One object per image
→ Folder-based classification
```

---

## Automatic Object Extraction & Pre-Labeling

To efficiently build the dataset, an **OpenCV-based preprocessing script** is used.

### Purpose of the Script

* Segments individual objects from raw images
* Crops each detected object
* Uses **heuristic rules** based on:

  * Relative size
  * Color
  * Texture
  * Shape
* Assigns a **preliminary class label**
* Saves each crop into a corresponding class folder

⚠️ These labels are **pre-labels only** and are manually reviewed once before training.

### Relative Size Handling

Absolute grain length cannot be measured due to:

* Variable camera distance
* No physical scale reference

Therefore:

* The **largest intact grains in an image are treated as implicit references**
* Other grains are categorized **relative to these**

This mirrors real-world manual quality inspection practices.

---

## Generated Dataset Structure

After running the dataset construction script:

```
data/
├── raw_images/            # Original multi-grain images
│   └── IMG_0481.jpg
│
├── processed/             # Generated single-object dataset
│   ├── head_rice/
│   ├── broken_rice/
│   ├── immature_rice/
│   ├── red_rice/
│   ├── chalky_rice/
│   ├── damaged_rice/
│   ├── unhulled_rice/
│   └── foreign_objects/
```

Each image in `processed/` contains **exactly one object and one label**, making it suitable for training a lightweight classifier.

---

## Repository Structure (Updated)

```
rice-quality-edge-ai/
│
├── README.md
├── requirements.txt
│
├── data/
│   ├── raw_images/              # Original dataset images (unchanged)
│   ├── processed/               # Auto-generated + manually verified crops
│
├── scripts/
│   └── build_dataset_from_images.py
│
├── training/
│   ├── train_baseline.ipynb
│   ├── train_edge.ipynb
│   ├── model.py
│   └── dataset.py
│
├── models/
│   ├── baseline/
│   └── edge/
│
├── inference/
│   ├── predict.py
│   └── labels.txt
│
└── benchmarks/
    └── benchmark_results.md
```

---

## Model Strategy

### Why Object-Level Classification

* Enables use of **MobileNetV2**
* Supports aggressive quantization
* Keeps model size extremely small
* Suitable for mobile CPUs

### Inference-Time Workflow

```
User image
→ Object extraction
→ MobileNetV2 classification (per object)
→ Class counts
→ Quality percentage summary
```

---

## Edge Constraints

* No cloud API calls
* Model size under **5MB**
* Target: **<1MB**
* CPU-only inference
* Low latency

---

## Status

* Dataset analysis: ✅ Completed
* Dataset construction script: ✅ Implemented
* Auto dataset generation: ✅ Implemented
* Manual verification: ⏳ Pending
* Model training: ⏳ Pending
* Edge optimization: ⏳ Pending
* Mobile demo: ⏳ Pending
