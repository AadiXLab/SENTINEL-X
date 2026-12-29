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

> **Repository status:** Original team source imported with permission, including the Python pipeline, Streamlit dashboard, evaluation scripts and configuration. All 25 Python files passed static syntax checks; full video processing and dashboard runtime have not yet been independently tested.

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

## Repository layout

```text
SENTINEL-X/
├── src/                 # Detection, tracking, scoring, dashboard
│   ├── events/          # Loitering, abandonment, unusual motion
│   ├── eval/            # Avenue benchmark evaluation
│   └── utils/           # Geometry, boxes and timing utilities
├── scripts/             # Annotation conversion and batch evaluation
├── config.yaml          # Runtime configuration
├── requirements.txt     # Python dependencies
├── generate_abandonment_demo.py
├── test_installation.py
└── evaluation_metrics.csv
```

## Getting started

Use a clean local Python virtual environment with authorized sample footage only.

```bash
git clone https://github.com/AadiXLab/SENTINEL-X.git
cd SENTINEL-X
python -m venv .venv
```

Activate with `source .venv/bin/activate` (macOS/Linux) or `.venv\Scripts\Activate.ps1` (Windows PowerShell), then:

```bash
python -m pip install -r requirements.txt
python test_installation.py
```

### Local dashboard demo (no video required)

```bash
python generate_abandonment_demo.py
streamlit run src/dashboard_app.py
```

The demo generator creates synthetic alert records, not real detections or evidence images. Open the local Streamlit URL, expand **Demo login**, sign in and select **Auto-load Demo**. The dashboard uses a local demonstration login that displays its credentials and is not a secure authentication system. Do not expose it publicly or enter sensitive credentials; load only trusted CSV files and imagery.

### Process authorized footage

```bash
python -m src.pipeline --video path/to/authorized-video.mp4 --save_dir data/output
streamlit run src/dashboard_app.py
```

The default configuration uses `yolov8n.pt`. Model weights are not bundled; obtain compatible weights through the official Ultralytics distribution and review applicable terms, or configure the HOG fallback in `config.yaml`. HOG has limited class coverage. See [usage examples](USAGE_EXAMPLES.md) for the original team's batch and evaluation workflow. Runtime configuration is in `config.yaml`; the archived upstream README contains reference settings that may differ from actual defaults.

## Evaluation

The project report specifies a workflow for **21 Avenue Dataset test videos**: normalize the MATLAB ground-truth annotations, process available test videos and compare predictions with ground truth at multiple Intersection over Union (IoU) thresholds.

The imported [evaluation CSV](evaluation_metrics.csv) reports zero true positives and a macro F1 of 0.0 for the recorded run. Its test configuration and raw predictions are unavailable, and the historical project presentation reported different preliminary figures. Neither is an independently validated performance benchmark. Dataset footage, annotations, and model weights are not included.

## Responsible use

For authorized educational and research video only. Use appropriate data-access and retention controls, respect dataset and model licensing, and route candidate alerts to qualified human reviewers. The prototype is not a production security system or an automated decision-making authority.

## Repository status

- [x] Project overview and architecture
- [x] Evaluation methodology and limitations
- [x] Import approved original source code with attribution
- [x] Verify Python syntax and document installation commands
- [ ] Run end-to-end video processing and dashboard validation
- [ ] Reproduce evaluation metrics on authorized benchmark data

## Project team and provenance

Academic team major project, B.Tech CSE (Data Science), UPES, Dehradun.

- Aditya Jaiswal (AadiXLab)
- Vaishnavi Yadav
- Manasvi Soni
- Arnav Mehta

**Faculty mentor:** Mr. Aryan Gupta.

Original team repository: [manasviisonii/SENTINEL-X](https://github.com/manasviisonii/SENTINEL-X), source snapshot [`83f2d78`](https://github.com/manasviisonii/SENTINEL-X/tree/83f2d78a25f59482915f1abbd7ad65e19f4d1a2e). Original upstream README is archived in [docs/upstream-readme.md](docs/upstream-readme.md) for attribution and historical reference; its preliminary claims are not independently verified. This publication retains team authorship and adds documentation and dependency fixes. No new open-source license is asserted; third-party libraries and model weights retain their respective terms.

<p align="center"><code>&lt; DETECT. EXPLAIN. REVIEW. /&gt;</code></p>
