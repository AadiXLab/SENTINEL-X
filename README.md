<p align="center">
  <img src="docs/assets/sentinel-x-architecture.svg" width="100%" alt="SENTINEL X architecture — explainable video anomaly detection and human review"/>
</p>

# SENTINEL X

**AI-Based Surveillance Anomaly Detection System**

SENTINEL X is an academic team project that combines computer vision, multi-object tracking, temporal behavior analysis and context-aware risk prioritization to flag candidate anomalies in recorded video for human review.

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-171017?style=for-the-badge&amp;logo=python&amp;logoColor=FB7185"/>
  <img alt="YOLOv8" src="https://img.shields.io/badge/YOLOv8-171017?style=for-the-badge&amp;logoColor=FB7185"/>
  <img alt="OpenCV" src="https://img.shields.io/badge/OpenCV-171017?style=for-the-badge&amp;logo=opencv&amp;logoColor=FB7185"/>
  <img alt="Streamlit" src="https://img.shields.io/badge/Streamlit-171017?style=for-the-badge&amp;logo=streamlit&amp;logoColor=FB7185"/>
</p>

<p align="center"><a href="#system-design">Architecture</a> · <a href="#event-analysis">Behavior analysis</a> · <a href="#evaluation">Evaluation</a> · <a href="#repository-status">Repository status</a> · <a href="https://github.com/AadiXLab">Developer portfolio</a></p>

> **Repository status:** Documentation-first showcase. The original approved team source code and runnable demonstration assets have not yet been imported. The README describes the academic project's documented design—not a claim that an executable application is available in this checkout.

## System design

| Component | Documented approach |
| :-- | :-- |
| Video ingestion | OpenCV decoding and frame sampling |
| Object detection | YOLOv8; OpenCV HOG person-detection fallback |
| Multi-object tracking | IoU and centroid association, persistent track histories |
| Anomaly candidates | Loitering, unattended objects and unusual movement |
| Risk engine | Configurable event evidence, zone context and weighted score fusion |
| Human review | Streamlit dashboard, timelines, evidence images and CSV records |
| Evaluation | Avenue Dataset annotation conversion and IoU-based evaluation |

## Event analysis

- **Loitering:** examine person-track dwell time in a configured region of interest.
- **Unattended objects:** evaluate object persistence and the absence of an associated person; association is an approximation.
- **Unusual movement:** compare regional motion statistics and optical-flow deviations with a reference baseline.
- **Explainability:** preserve event evidence and contributing signals, rather than treating a candidate alert as proof of intent or wrongdoing.

## Risk engine and review

The project maps event signals to comparable scores and applies configured weighting and context. Risk scores are prioritization indicators, not calibrated probabilities of an incident. Alerts retain video timestamps, frame indexes, labels, bounding boxes, track identifiers and screenshots to support human inspection. Detector fallback has reduced class coverage, and tracking fragmentation, camera motion and occlusion may affect reliability.

## Evaluation

The project report specifies a workflow for **21 Avenue Dataset test videos**: normalize the MATLAB ground-truth annotations, process available test videos and compare predictions with ground truth at multiple Intersection over Union (IoU) thresholds.

Raw prediction artifacts and complete metric definitions were not available for independent verification, so preliminary scores are intentionally not presented as validated performance figures.

## Responsible use

For authorized educational and research video only. Use appropriate data-access and retention controls, respect dataset and model licensing, and route candidate alerts to qualified human reviewers. The prototype is not a production security system or an automated decision-making authority.

## Repository status

- [x] Project overview and architecture
- [x] Evaluation methodology and limitations
- [ ] Import approved original source code with attribution
- [ ] Validate dependencies and installation instructions
- [ ] Add actual demonstration screenshots and reproducible evaluation artifacts

**Project type:** Academic team major project, B.Tech CSE (Data Science), UPES. Original team contributors and applicable licensing will be preserved when the approved source is imported.

<p align="center"><code>&lt; DETECT. EXPLAIN. REVIEW. /&gt;</code></p>
