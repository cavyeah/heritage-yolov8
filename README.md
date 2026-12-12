<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:6F1D1B,50:BB4D00,100:E9A23B&height=180&section=header&text=Heritage%20Crack%20Detection&fontSize=46&fontColor=ffffff&fontAlignY=36&desc=Structural%20Damage%20Assessment%20with%20YOLOv8&descSize=17&descAlignY=58" alt="banner" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/YOLOv8-111F68?style=for-the-badge&logo=ultralytics&logoColor=white" alt="YOLOv8" />
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" alt="OpenCV" />
  <img src="https://img.shields.io/badge/Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white" alt="Kaggle" />
</p>

---

## Overview

Manual inspection of heritage monuments is slow and subjective. This project detects cracks in images of heritage structures with a fine-tuned YOLOv8 model and turns the detections into a **risk score**, so damaged areas can be prioritised for conservation.

For each image it outputs:
- **bounding boxes** around detected cracks
- a **risk score** based on crack size and detection confidence
- a colour-coded **risk level**: LOW, MEDIUM or HIGH

## Workflow

```mermaid
flowchart LR
    A[Heritage site<br/>images] --> B[Base YOLOv8<br/>heritage weights]
    B --> C[Fine-tuning<br/>crack dataset]
    C --> D[Crack detection]
    D --> E[Geometry analysis<br/>length, area]
    E --> F[Risk level<br/>+ annotated image]

    classDef data fill:#6F1D1B,stroke:#3D0F0E,color:#ffffff
    classDef train fill:#BB4D00,stroke:#7F3300,color:#ffffff
    classDef detect fill:#E9A23B,stroke:#B37A1F,color:#1a1a1a
    classDef out fill:#2D6A4F,stroke:#1B4332,color:#ffffff
    class A data
    class B,C train
    class D,E detect
    class F out
```

---

## Training

| Parameter | Value |
| :--- | :---: |
| Model | YOLOv8s (11.1 M params) |
| Epochs | 20 |
| Image size | 640 x 640 |
| Learning rate | 0.001 (fine-tuning) |
| Batch size | 16 |
| Hardware | Tesla T4 (Kaggle) |

## Results

Validation set: **288 images, 333 crack instances**

<p align="center">
  <img src="https://img.shields.io/badge/Precision-0.899-6F1D1B?style=for-the-badge" alt="Precision" />
  <img src="https://img.shields.io/badge/Recall-0.790-BB4D00?style=for-the-badge" alt="Recall" />
  <img src="https://img.shields.io/badge/mAP50-0.806-E9A23B?style=for-the-badge" alt="mAP50" />
  <img src="https://img.shields.io/badge/mAP50--95-0.585-7B2CBF?style=for-the-badge" alt="mAP50-95" />
</p>

Inference speed: **4.5 ms per image** on a T4.

---

## Risk Scoring

Each detection is weighted by its confidence and effective damaged area, then normalised by image area:

$$R = \frac{\sum_i \text{conf}_i \cdot A_i}{A_{\text{image}}} \qquad \text{Score} = \min\left(100,\ 1000\sqrt{R}\right)$$

where a crack's effective area is *length x (0.3 x box width)*.

| Score | Risk level |
| :---: | :---: |
| below 10 | ![LOW](https://img.shields.io/badge/LOW-2D6A4F?style=flat-square) |
| 10 to 30 | ![MEDIUM](https://img.shields.io/badge/MEDIUM-E9A23B?style=flat-square) |
| 30 and above | ![HIGH](https://img.shields.io/badge/HIGH-9D0208?style=flat-square) |

---

## Getting Started

```bash
pip install ultralytics
```

1. Open `final.ipynb` on Kaggle with a GPU.
2. Update the paths to your dataset `data.yaml`, base weights and test images.
3. Run all cells to fine-tune, validate and generate risk-annotated images.

Quick inference:

```python
from ultralytics import YOLO

model = YOLO("best.pt")
model("wall.jpg", conf=0.25, iou=0.5)[0].show()
```

> [!NOTE]
> Weights and datasets are not stored in this repository; the notebook reads them from Kaggle inputs.

---

## Limitations and Future Work

| Current limitation | Planned improvement |
| :--- | :--- |
| Crack size estimated from bounding boxes | Segmentation masks (YOLOv8-seg) |
| Single crack class | Add holes, spalling and erosion |
| Hand-set risk thresholds | Calibrate with conservation experts |
| Measurements in pixels | Real-world scale with camera calibration |

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:E9A23B,50:BB4D00,100:6F1D1B&height=100&section=footer" alt="footer" />
</p>
