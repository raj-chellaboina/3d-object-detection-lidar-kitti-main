# 3D Object Detection using LiDAR (Complex-YOLOv4)

3D object detection on the KITTI dataset using Complex-YOLOv4 on LiDAR point clouds — trained, evaluated, and tested on Kaggle.

This project is built on top of [maudzung/Complex-YOLOv4-Pytorch](https://github.com/maudzung/Complex-YOLOv4-Pytorch) (full credit for the base architecture and training pipeline — see `README_ORIGINAL.md` for their original documentation). Three files were patched to fix issues encountered while running the pipeline on Kaggle:

- `src/data_process/kitti_bev_utils.py` — bird's-eye-view (BEV) feature map generation from point clouds
- `src/test.py` — inference/testing script
- `src/utils/visualization_utils.py` — 3D box drawing and BEV/RGB visualization utilities

The full Kaggle notebook (`3d-object-detection-lidar.ipynb`) showing the end-to-end run — cloning the base repo, training, evaluating, and testing — is included at the repo root.

## Setup

```bash
git clone <this-repo-url>
cd <this-repo>
pip install -U -r requirements.txt
```

`mayavi` and `shapely` can need extra system-level setup — see their official install docs if `pip install` fails for them.

## Data preparation

This repo does **not** include the KITTI dataset itself (it's tens of GB). Download the 3D KITTI detection dataset from the [official KITTI site](http://www.cvlibs.net/datasets/kitti/eval_object.php?obj_benchmark=3d):

- Velodyne point clouds (~29 GB)
- Training labels (~5 MB)
- Camera calibration matrices (~16 MB)
- Left color images (~12 GB)

Arrange them under `dataset/kitti/training/` and `dataset/kitti/testing/` following the structure described in `README_ORIGINAL.md`. The `ImageSets/` split files and `classes_names.txt` are already included in `dataset/kitti/`.

Trained checkpoints (e.g. `Model_complex_yolov4_epoch_45.pth`) also aren't included — train your own with the command below, or plug in a checkpoint you already have.

## Usage

Train:
```bash
python src/train.py --saved_fn complex_yolov4 --arch darknet --cfgfile src/config/cfg/complex_yolov4.cfg --batch_size 4 --num_workers 4 --no-val --gpu_idx 0
```

Evaluate:
```bash
python src/evaluate.py --arch darknet --pretrained_path <path_to_checkpoint> --batch_size 4 --num_workers 4 --gpu_idx 0
```

Test / visualize:
```bash
python src/test.py --saved_fn complex_yolov4 --arch darknet --cfgfile src/config/cfg/complex_yolov4.cfg --batch_size 1 --num_workers 1 --gpu_idx 0 --pretrained_path <path_to_checkpoint> --img_size 608 --conf_thresh 0.5 --nms_thresh 0.5 --show_image --save_test_output --output_format image
```

## Repo structure

```
├── 3d-object-detection-lidar.ipynb   # full Kaggle run: train, evaluate, test
├── src/
│   ├── train.py, evaluate.py, test.py  (test.py patched)
│   ├── config/                        # model + KITTI config
│   ├── data_process/                  # dataset loading, BEV generation (kitti_bev_utils.py patched)
│   ├── models/                        # Complex-YOLOv4 architecture
│   └── utils/                         # eval, viz (visualization_utils.py patched), misc
├── dataset/kitti/                     # ImageSets + class names (raw data downloaded separately)
├── requirements.txt
└── README_ORIGINAL.md                 # original base repo README (architecture, full docs)
```

## Credits

Base implementation: [Nguyen Mau Dung — Complex-YOLOv4-Pytorch](https://github.com/maudzung/Complex-YOLOv4-Pytorch), based on [Complex-YOLO: Real-time 3D Object Detection on Point Clouds](https://arxiv.org/pdf/1803.06199.pdf).
