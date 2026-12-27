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
1. The script renames images sequentially (eco_...), generates/updates custom_dataset/data.yaml, and splits files into train (~80%) and val (~20%) to evaluate model generalization without overfitting.
##Project Structure
-prepare_dataset.py — ingests new photos from raw_inbox, renames them, and splits into train / val
-custom_dataset/data.yaml — dataset config and target class list
-custom_dataset/raw_inbox/ — drop folder for new raw photos (ignored in Git)
-custom_dataset/images/train/ & custom_dataset/images/val/ — split image sets
##Roadmap
-v1: Initial prototype published to GitHub.
-v2 (in progress): Custom dataset collection across the 5 target classes, bounding-box labeling, YOLO training, and hardware integration (camera + motorized sorting bins).

