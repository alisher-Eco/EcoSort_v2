# EcoSort_v2# 
Smart waste detection and sorting pipeline built around custom photography and YOLO object detection.

## Target Classes
- `plastic`
- `glass`
- `metal`
- `paper`
- `other`

## Dataset Pipeline
1. Collect photos manually and place image files directly into `custom_dataset/raw_inbox` (without nested folders).
2. Run the preparation script:
   ```bash
   python prepare_dataset.py
