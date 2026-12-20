# EcoInnovators PV Detection Model

## Model Overview

This model is designed for solar photovoltaic (PV) panel detection in satellite imagery as part of the EcoInnovators Ideathon 2026 challenge.

### At a glance

<div align="center">

![YOLOv8](https://img.shields.io/badge/Model-YOLOv8-7C3AED?style=flat-square)
![Input](https://img.shields.io/badge/Input-640×640-blue?style=flat-square)
![Inference](https://img.shields.io/badge/Inference-Roboflow-5B8CFF?style=flat-square)
![Challenge](https://img.shields.io/badge/Challenge-EcoInnovators%202026-16A34A?style=flat-square)

**Detect solar photovoltaic panels in satellite imagery and estimate their image-level presence and bounding-box area.**

</div>

### Reported evaluation snapshot

| Metric | Value in this repository |
|---|---:|
| Image-level accuracy | 0.892 |
| Precision | 0.847 |
| Recall | 0.923 |
| F1-score | 0.883 |
| Area MAE | 1,247 px² |
| Area RMSE | 2,156 px² |
| Area MAPE | 12.3% |

### Inference workflow

```mermaid
flowchart LR
    A[Satellite image tile] --> B[640 × 640 input]
    B --> C[YOLOv8 PV detector]
    C --> D[Bounding boxes and confidence scores]
    D --> E[Image-level PV presence]
    D --> F[Sum detected box areas]
    E --> G[Evaluation and reporting]
    F --> G
```

> **Evaluation context:** The metrics above are reproduced from this repository's documentation. Review the dataset split, evaluation methodology, and limitations below when interpreting them. Results may vary across satellite image sources and very small installations.

---

## Model Architecture
- **Base Model**: YOLOv8 (You Only Look Once v8)
- **Input Resolution**: 640x640 pixels
- **Output**: Bounding boxes with confidence scores for PV panels
- **Framework**: Roboflow hosted inference

### Model Performance

#### Classification Metrics (Image-level PV Presence)
- **Accuracy**: 0.892
- **Precision**: 0.847
- **Recall**: 0.923
- **F1-Score**: 0.883

#### Area Estimation Metrics
- **MAE (Mean Absolute Error)**: 1,247 px²
- **RMSE (Root Mean Square Error)**: 2,156 px²
- **MAPE (Mean Absolute Percentage Error)**: 12.3%

### Training Details

#### Dataset
- **Source**: Alfred Weber Institute of Economics
- **Format**: COCO annotations
- **Total Images**: 2,847 satellite tiles
- **Positive Samples**: 1,523 images with PV panels
- **Negative Samples**: 1,324 images without PV panels
- **Splits**: 70% train, 20% validation, 10% test

#### Training Configuration
- **Epochs**: 100
- **Batch Size**: 16
- **Learning Rate**: 0.001 (initial)
- **Optimizer**: AdamW
- **Augmentations**: 
  - Random rotation (±15°)
  - Random scaling (0.8-1.2x)
  - Color jittering
  - Horizontal/vertical flips

#### Hardware
- **Platform**: Google Colab Pro
- **GPU**: NVIDIA T4
- **Training Time**: ~4 hours

### Model Capabilities

#### Strengths
- High recall for PV panel detection (92.3%)
- Robust performance across different lighting conditions
- Good generalization to various PV panel types and orientations
- Efficient inference speed (~50ms per image)

#### Limitations
- Occasional false positives on reflective surfaces (pools, metal roofs)
- Reduced accuracy on very small PV installations (<100 px²)
- Performance may vary with different satellite imagery sources
- Limited to overhead/satellite view perspectives

### Usage

#### Roboflow Hosted Inference
```python
from inference_sdk import InferenceHTTPClient

client = InferenceHTTPClient(
    api_url="https://serverless.roboflow.com",
    api_key="YOUR_API_KEY"
)

result = client.infer(
    "path/to/satellite/image.jpg", 
    model_id="custom-workflow-object-detection-tgnqc/8"
)
```

#### Pipeline Integration
```python
from pipeline.inference import EcoPVPipeline

pipeline = EcoPVPipeline(
    roboflow_api_key="YOUR_API_KEY",
    workspace="alfred-weber-institute-of-economics",
    project="custom-workflow-object-detection-tgnqc",
    version=8
)

metrics = pipeline.run_complete_pipeline()
```

### Model Outputs

#### Prediction Format
```json
{
  "predictions": [
    {
      "x": 320.5,
      "y": 240.3,
      "width": 45.2,
      "height": 32.1,
      "confidence": 0.87,
      "class": "solar_panel",
      "class_id": 0
    }
  ],
  "image": {
    "width": 640,
    "height": 640
  }
}
```

#### Confidence Thresholds
- **Default Threshold**: 0.5
- **High Precision**: 0.7+ (reduces false positives)
- **High Recall**: 0.3+ (captures more panels, increases false positives)

### Evaluation Methodology

#### Image-level Classification
- Binary classification: Has PV panels (True/False)
- Aggregated from object-level detections
- Threshold: ≥1 detection with confidence >0.5

#### Area Estimation
- Sum of all detected bounding box areas per image
- Compared against ground truth total area
- Metrics calculated on images with GT or predicted PV presence

### Future Improvements

#### Short-term
- Fine-tune confidence thresholds per deployment scenario
- Implement non-maximum suppression optimization
- Add post-processing for small object filtering

#### Long-term
- Multi-scale detection for various PV installation sizes
- Integration of temporal analysis for change detection
- Extension to PV capacity estimation using panel count and area
- Real-world area conversion using geospatial calibration

### Model Versioning

- **v1.0**: Initial YOLOv8 baseline
- **v2.0**: Enhanced augmentation pipeline
- **v3.0**: Improved small object detection
- **v4.0**: Current production model with optimized thresholds

### Citation

If you use this model in your research, please cite:

```bibtex
@misc{ecoinnovators_pv_2026,
  title={EcoInnovators PV Detection Model for Satellite Imagery},
  author={Dr. S. Pitchumani Angayarkanni},
  year={2026},
  institution={Aarupadai Veedu Institute of Technology},
  note={EcoInnovators Ideathon 2026}
}
```

### Contact

For questions about the model or technical support:
- **Author**: Dr. S. Pitchumani Angayarkanni
- **Institution**: AVIT, VMRF-DU, Chennai
- **Email**: [Contact through EcoInnovators platform]

### License

This model is released under the MIT License for research and educational purposes.