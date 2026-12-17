# EGM-Det: Entropy-Guided Multimodal Adaptive Fusion for UAV RGB–IR Object Detection

Official PyTorch implementation of **EGM-Det**. The accompanying **DroneVehicle-Ref** refined paired RGB–IR oriented vehicle annotations are hosted in a dedicated dataset repository at [https://github.com/NowhereDuk/DroneVehicle-Ref](https://github.com/NowhereDuk/DroneVehicle-Ref).

## Overview

EGM-Det is a dual-stream RGB–IR oriented object detection (OBB) framework built on symmetric HGNetv2-B0 backbones, a PAN-FPN neck, and a decoupled OBB detection head. It introduces:

1. **Entropy Offset Gate Fusion (EOGF):** Multi-scale (P<sub>3</sub>, P<sub>4</sub>, P<sub>5</sub>) fusion using shallow input entropy priors to guide local feature offset alignment and spatial-channel gated aggregation.
2. **Selective Multimodal Distillation:** Dual-teacher modality-preference distillation that converts relative dense confidence maps from frozen unimodal RGB and IR teachers into soft spatial gate targets, adaptively weighted by student gate entropy.
3. **DroneVehicle-Ref:** An annotation-refined paired RGB–IR oriented vehicle detection benchmark built upon DroneVehicle with improved cross-modal alignment and corrected category consistency ([dataset repository](https://github.com/NowhereDuk/DroneVehicle-Ref)).

## Main Results

| Benchmark | Protocol | mAP<sub>50</sub> (%) | mAP<sub>50-95</sub> (%) |
| :--- | :--- | :---: | :---: |
| **DroneVehicle-Ref** | 5-class OBB (`640×640`) | 85.6 | **71.4** |
| **VEDAI** | 9-class 10-fold OBB (`1024×1024`) | 77.6 | **56.1** |

## Installation

Python 3.10 and PyTorch 2.1+ are recommended:

```bash
conda create -n egmdet python=3.10 -y
conda activate egmdet
pip install -r requirements.txt
export PYTHONPATH=$(pwd):$PYTHONPATH
```

## Datasets & DroneVehicle-Ref Annotations

### 1. DroneVehicle-Ref

Neither this repository nor the DroneVehicle-Ref repository redistributes the original DroneVehicle RGB/IR images. Please obtain the original paired images from the [official DroneVehicle repository](https://github.com/VisDrone/DroneVehicle) and cite the original paper.

Clone the dedicated **DroneVehicle-Ref** annotation repository ([https://github.com/NowhereDuk/DroneVehicle-Ref](https://github.com/NowhereDuk/DroneVehicle-Ref)) and copy its `annotations/` folder into the root of this repository:

```bash
git clone https://github.com/NowhereDuk/DroneVehicle-Ref.git && cp -r DroneVehicle-Ref/annotations ./
```

Then install the refined YOLO-OBB labels into your local paired dataset directory:

```bash
python tools/prepare_dronevehicle_refined_annotations.py \
  --dataset-root datasets/DroneVehicle_rgbir_obb \
  --overwrite \
  --write-yaml data/DroneVehicle_ref_obb.yaml
```

Verify label integrity and image counts:

```bash
python tools/check_dronevehicle_refined_annotations.py \
  --label-root datasets/DroneVehicle_rgbir_obb/labels \
  --dataset-root datasets/DroneVehicle_rgbir_obb \
  --allow-empty
```

See the [DroneVehicle-Ref repository](https://github.com/NowhereDuk/DroneVehicle-Ref) for full annotation documentation, audit logs, and statistics.

### 2. VEDAI (10-Fold OBB)

Prepare VEDAI 10-fold OBB splits using:

```bash
python tools/convert_vedai_to_yolo_obb_cv.py --help
```

## Training & Evaluation

### Step 1: Train Unimodal Teachers (RGB and IR)

Train the two unimodal HGNetv2-B0 OBB teacher detectors independently using `train_teacher_hgnetv2_obb.py` and place the resulting weights at:

```text
weight/teacher_hgnetv2_obb_rgb/best.pt
weight/teacher_hgnetv2_obb_ir/best.pt
```

### Step 2: Train EGM-Det

Use the default training script for DroneVehicle-Ref:

```bash
bash docs/egmdet_train_command.sh
```

Or run `train_student_deimhgnetv2_obb.py` directly:

```bash
python train_student_deimhgnetv2_obb.py \
  --data data/DroneVehicle_obb_student_external.yaml \
  --model model_yaml_obb/yolov8-EntropyOffsetGate-deimhgnetv2-b0-obb.yaml \
  --teacher-rgb weight/teacher_hgnetv2_obb_rgb/best.pt \
  --teacher-ir weight/teacher_hgnetv2_obb_ir/best.pt \
  --distill-cross-attention \
  --distill-normal-distillation \
  --distill-head-kd-policy off \
  --distill-disable-pseudo-fusion-kd \
  --distill-gate-kd-mode legacy \
  --distill-gate-kd-weight 1.0 \
  --distill-student-entropy-weight-enable \
  --distill-student-entropy-weight-mode fixed \
  --distill-student-entropy-weight-formula asym_centered \
  --distill-student-entropy-weight-target gate
```

For VEDAI 10-fold cross-validation (`1024×1024`, 300 epochs per fold), see `scripts/train_vedai_obb_cv10_300_bg.sh`.

### Step 3: Evaluate

```bash
MODEL_PATH=runs/obb/egmdet_default/weights/best.pt bash docs/egmdet_test_command.sh
```

## Repository Structure

```text
EGM-Det/
├── annotations/                  # Pointer to the dedicated DroneVehicle-Ref dataset repository
├── data/                         # Dataset YAML templates (DroneVehicle-Ref & VEDAI OBB)
├── docs/                         # Reproducible train/test command scripts
├── model_yaml_obb/               # EGM-Det & unimodal teacher OBB architecture YAMLs
├── scripts/                      # VEDAI 10-fold CV and qualitative visualization scripts
├── tools/                        # Annotation preparation, validation, and VEDAI conversion tools
├── ultralytics/                  # Customized Ultralytics OBB framework with EOGF & distillation
├── train_student_deimhgnetv2_obb.py
├── train_student_deimhgnetv2_obb_nodist.py
├── train_teacher_hgnetv2_obb.py
├── LICENSE
└── requirements.txt
```

## License

This project is released under the license specified in [LICENSE](LICENSE). Please follow the original dataset terms for DroneVehicle and VEDAI.
