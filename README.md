# Drones for Smart Agriculture
### AI-Enabled UAV + Ground Robot System for Precision Crop Monitoring and Pesticide Spraying

[![IEEE AESS DSTEI Grant](https://img.shields.io/badge/Funded%20By-IEEE%20AESS%20DSTEI-blue)](https://ieee-aess.org/files/ieeeaess/2023-05/AES_Spring23_DSTEI_Davis.pdf)
[![Grant Amount](https://img.shields.io/badge/Grant-$25%2C000-green)]()
[![Institution](https://img.shields.io/badge/Institution-SPIT%2C%20Mumbai-orange)]()

---

## Overview

This project presents a synchronized **UAV + ground robot system** for precision agriculture, funded by a **$25,000 IEEE Aerospace and Electronic Systems Society (AESS) Distributed Sensor Technology and Education Initiative (DSTEI) Grant**.

The core idea: rather than using expensive, payload-limited drones for both surveillance *and* pesticide spraying, we separate the roles:
- A **lightweight 2 kg surveillance drone** performs multispectral field imaging to identify unhealthy crop zones
- A **5 kg drone** (limited spray payload) and **ground robot** handle targeted pesticide delivery to GPS-tagged affected areas

This dramatically reduces chemical waste, lowers costs, and extends operational flight times compared to all-in-one commercial sprayer drones.

---

## Key Results

| Metric | Value |
|--------|-------|
| Leaflet health detection accuracy (MobileNetV1) | **87.5%** |
| Precision | 89% |
| Recall | 85% |
| NDVI vs GNDVI/NDRE comparison | NDVI provides superior visual differentiation |
| Drone Thrust-to-Weight Ratio (2 kg) | **2.38** (safe flight threshold > 2) |
| Total system thrust (5 kg drone) | 16 kg at 100% throttle |
| Pesticide reduction vs conventional spraying | Up to **30%** less chemical usage |
| Speed advantage over manual spraying | **30–60x faster** |
| Cost savings for farmers | Projected **50–70%** |
| Field area covered per multispectral frame (at 50 m alt.) | 2,331 m² |

---

## System Architecture

The pipeline from aerial survey to targeted pesticide application:

![System Block Diagram](figures/system/Block_Diagram_System.jpg)

*Figure 1: Schematic of the drone–robot system for pesticide spraying*

![System Design](figures/system/System_Design.jpg)

*Figure 2: Full system design block diagram*

### Workflow
1. **Surveillance drone** flies a pre-planned path at 50 m altitude capturing multispectral images via Parrot Sequoia camera
2. **NDVI analysis** on-board / at ground station flags red zones (unhealthy crops)
3. Drone descends to 5 m for RGB close-up imaging and MobileNetV1-based leaf health classification
4. GPS coordinates of affected patches transmitted to QGroundControl
5. **Ground robot** (A\*+RRT navigation) routes to flagged locations for precision pesticide spraying

---

## Hardware

### Surveillance Drone (2 kg)

| Component | Specification |
|-----------|--------------|
| Frame | X-shaped Quadcopter, 400 g |
| Motors | EMAX MT2213 935KV BLDC (×4) |
| ESC | BLHeli 30A with Oneshot |
| Flight Controller | Pixhawk 2.4.8 |
| GPS | NEO M8N |
| Battery | Orange 5200 mAh 4S |
| **Total Weight** | **1,446 g** |
| **T/W Ratio** | **2.38** |

### 5 kg Spray Drone

Built on the **Tarot 650 frame** with:
- 18× 5.5" carbon fiber propellers
- Tarot 5008 340 KV BLDC motors
- ReadytoSky 80A ESC
- Pixhawk 2.4.8 + PX4 32-bit autopilot
- Radiolink SE100 GPS+
- Lemon 6200 mAh 4S 45C battery
- 2-axis brushless gimbal

### Multispectral Camera — Parrot Sequoia

Selected from competitive analysis (RedEdge-P at $7,995, Parrot at $3,400, Blackbird V2 at $36,388):

| Parameter | Value |
|-----------|-------|
| Spectral Bands | Red (663 nm), Green (530 nm), Red-Edge (717 nm), NIR (840 nm) |
| Resolution | 1.2 MP |
| Focal Length (MS) | 1,561.2 mm |
| Area per Frame (MS) | 2,331.54 m² |
| Ground Resolution (MS) | 0.016 m/pixel |
| Operating Altitude (MS) | 50 m |
| Operating Altitude (RGB) | 5 m |

### Ground Robot

- Off-road UGV chassis (agricultural terrain compatible)
- ESP32 slave computer for external control
- LiDAR sensor (outputs `.las` files)
- Navigation via A\* + RRT pathfinding

![Prototypes](figures/system/5kg%20Drone.png)

*Figure 3: 5 kg drone prototype (left) and ground robot prototype (right)*

---

## Multispectral Vegetation Indices

Three indices were computed and compared from Parrot Sequoia imagery:

**NDVI** (Normalized Difference Vegetation Index):
$$NDVI = \frac{NIR - Red}{NIR + Red}$$

**GNDVI** (Green Normalized Difference Vegetation Index):
$$GNDVI = \frac{NIR - Green}{NIR + Green}$$

**NDRE** (Red-Edge NDVI):
$$NDRE = \frac{NIR - RedEdge}{NIR + RedEdge}$$

![Original Field](figures/imaging/Original%20field%20image.png)

*Figure 4: Raw multispectral field image (Palghar farm, Maharashtra, India)*

![NDVI Results](figures/imaging/NDVI_result.png) ![GNDVI Results](figures/imaging/GNDVI_result.png) ![NDRE Results](figures/imaging/NDRE_result.png)

*Figure 5: Side-by-side comparison — NDVI (left), GNDVI (center), NDRE (right). NDVI provided the most visually differentiating representation of crop health zones.*

---

## Machine Learning — Leaf Health Classification

### Model: MobileNetV1

- **Dataset**: NLB (Northern Leaf Blight) dataset — 1,019 images expanded to **10,722** via data augmentation
- **Augmentation**: addressed class imbalance and size variation
- **Split**: 70% train / 30% validation
- **Accuracy: 87.5%** | Precision: 89% | Recall: 85%

MobileNetV1 outperformed other tested architectures (YOLOv9-based methods were also evaluated for bounding-box level detection of maize leaf blight).

### YOLOv9 Enhancements (Leaf Blight Detection)

An enhanced YOLOv9 was investigated for frame-level leaf segmentation:
- **GhostConv** layers replaced ADown in the neck for better feature maps
- **C3Ghost** replaced RepNCSPELAN4 for reduced FLOPs
- **C3TR** backbone with Patch Embedding + Transformer Encoder
- **WIoU loss** (Wise IoU) for better bounding box regression with low-quality anchors

![Leaf Segmentation Flowchart](figures/flowcharts/Leaf%20Segmentation%20Flowchart.jpg)

*Figure 6: Leaf segmentation and analysis pipeline*

### Field Test Results (Real-World Video, Farmland)

| Frame | Leaves | Healthy | Unhealthy | % Unhealthy | Decision |
|-------|--------|---------|-----------|-------------|----------|
| 1 | 322 | 8 | 314 | 97.5% | Unhealthy |
| 3 | 75 | 57 | 18 | 24.0% | Healthy |
| 8 | 97 | 87 | 10 | 10.3% | Healthy |
| 11 | 127 | 125 | 2 | 1.6% | Healthy |
| ... | ... | ... | ... | ... | ... |
| **Overall** | — | — | **7/11 frames** | **63.6% unhealthy** | — |

Real-world accuracy: **72.73%** with recall of **1.0** (no missed sick patches).

---

## Ground Robot Path Planning

LiDAR data (`.las` files) from the UGV is preprocessed into a binary occupancy grid (high/low resistivity zones). Navigation uses a hybrid **A\* + RRT** algorithm:

- **A\*** finds the globally optimal shortest path on the grid
- **RRT** handles sampling-based local obstacle avoidance in complex terrain

![RRT Path Planning](figures/navigation/RRT%20Path%20finding%20algorithm%20result.png)

*Figure 7: A\*+RRT pathfinding result visualized in MATLAB/Matplotlib*

---

## Repository Structure

```
drones-for-smart-agriculture/
├── README.md
├── paper/
│   ├── Enhancing_Precision_Agriculture_UAVs_Ground_Robots.pdf   ← full paper
│   ├── paper.tex                                                  ← LaTeX source
│   └── references.bib
├── figures/
│   ├── system/           ← block diagrams, drone & robot photos
│   ├── imaging/          ← NDVI/GNDVI/NDRE results, field images
│   ├── navigation/       ← RRT path planning output
│   └── flowcharts/       ← frame selection, leaf segmentation pipelines
└── docs/
    └── IEEE_AESS_Grant_Proposal.pdf
```

---

## Publication & Funding

**Paper**: *Enhancing Precision Agriculture: Integration of UAVs and Ground Robots for Efficient Crop Management and Pesticide Spraying*
Authors: Aditya Kulkarni\*, Harish Balasubramanian, Vrushali Varude, Dr. Sujata Kulkarni, Dr. Kiran Talele
Affiliation: Electronics and Telecommunications Dept., Sardar Patel Institute of Technology, Mumbai, India

**Funding**: IEEE Aerospace and Electronic Systems Society (AESS) — Distributed Sensor Technology and Education Initiative (DSTEI)
**Grant**: $25,000 USD
[Grant Announcement](https://ieee-aess.org/files/ieeeaess/2023-05/AES_Spring23_DSTEI_Davis.pdf)

---

## Impact

- Reduces pesticide usage by targeting only the **30–50% of fields** that actually need treatment (vs. 100% blanket spraying)
- Up to **30% reduction** in total chemical usage; projected **50–70% cost savings** for farmers
- UAV-assisted spraying is **30–60× faster** than manual methods
- Addresses accessibility barriers: by separating surveillance and spraying roles, total system cost is lower than integrated commercial sprayer drones (e.g., DJI Agras)
- Dataset sourced from real farms in **Palghar, Maharashtra, India** — validated in Indian agricultural conditions

---

## Team

| Name | Role |
|------|------|
| Harish Balasubramanian | Systems integration, ML (MobileNetV1, YOLOv9), multispectral analysis, drone design |
| Aditya Kulkarni | Lead (corresponding author), hardware & propulsion |
| Vrushali Varude | Ground robot design, path planning |
| Dr. Sujata Kulkarni | Faculty advisor, Computer Science |
| Dr. Kiran Talele | Faculty advisor, Electronics |

---

## License

This project was funded under the IEEE AESS DSTEI initiative. MATLAB analysis tools are provided as educational examples by IEEE AESS without warranty (author: Mark E. Davis, President, IEEE AESS). All other code and materials © 2023–2024 the authors.
