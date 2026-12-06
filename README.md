# 21-eyes: blackjack card detection with YOLO

Fork of [Filothehacker/21-eyes](https://github.com/Filothehacker/21-eyes). The full write-up is in [`21_eyes.pdf`](21_eyes.pdf).

## Introduction

This is the computer vision project of Filippo Focaccia, Tommaso Vezzoli and Giulio Pirotta. The aim of this project was to detect blackjack cards in overlapping and challenging scenarios through some of the most relevant models of the YOLO family.

## Repository structure

This is how the repository is organised:

```
    21-eyes/
    ├── configurations/
    ├── data_classification/
    │   ├── train/
    │   ├── test/
    │   ├── development/
    │   ├── backgrounds/        # Background DTD images for dataset creation
    │   └── original_cards/     # Original card images
    ├── data_yolo/
    │   ├── train/
    │   ├── development/
    │   └── test/
    ├── models/                 # Model weights
    ├── src/
    │   ├── <model_name>/
    │   │   ├── train.py
    │   │   └── test.py
    │   └── ...
    └── utils_data/
```

What each folder holds:
- configurations: this folder contains all the yaml and json files with hyperparameters, configurations and classes considered in all the implementations.

- data_classification: the data used for the classification pre-training of YOLOv1, split into train, test and development. Each subfolder has images and labels, where each label is the card represented in the image. We also find two folders containing backgrounds and original cards used to create the classification dataset from scratch.

- data_yolo: contains the training data for the detection task split into train, development and test. Each subfolder contains images and labels in classic YOLO txt format.

- models: architecture summaries and the YOLOv5/YOLOv8 checkpoints (`yolov5s_pretrained.pt`, `yolov8n_pretrained.pt`, `yolov8_best.pt`). The YOLOv1 weights (`.pth`) are not in the repository.

- src: one folder per model explored (YOLOv1 implemented from scratch, with a Darknet and a ResNet-50 backbone; YOLOv5; YOLOv8 through `ultralytics`), each with its train and test scripts plus model-specific helpers.

- utils_data: this folder contains the scripts used to create and resize images for both the classification and detection dataset.

## Usage

To run the live detection, first clone the repository and install the requirements:

```
git clone https://github.com/TommasoVezzoli/21-eyes.git
cd 21-eyes
pip install -r requirements.txt
pip install ultralytics   # only for the YOLOv8 scripts
```

The repository is about 4.5 GB, almost all of it the two datasets. To download only the code: `git clone --filter=blob:none --sparse https://github.com/TommasoVezzoli/21-eyes.git`, then `git sparse-checkout set src configurations models utils_data`.

Then, run the script:

```bash
python src/yolov5/live_detection.py
```

The script loads `models/yolov5_final.pth`, a fine-tuned checkpoint that is not committed (the repository ignores `.pth` files): `src/yolov5/finetune_yolov5.py` saves one as `models/yolo_v5.pth`, so rename it or point `model_path` at it.