# NeRF Training and Evaluation Guide

This project folder contains the code to train a NeRF model, resume from checkpoints, render novel views, and evaluate reconstruction quality on the test set.

---

## Project Files

- `Wrapper.py`  
  Main training script. Defines:
  - dataset loader
  - NeRF model
  - volume rendering
  - training loop
  - validation preview rendering
  - checkpoint saving/resuming

- `render.py`  
  Loads a trained checkpoint, renders the test views, saves per-frame images and a video, and computes:
  - PSNR
  - SSIM

- `reconstruct_best.py`  
  Convenience script for reconstructing test views using `best_nerf_model.pth`.

---

## Expected Directory Structure

The code expects the dataset to be arranged like this:

```text
project_root/
├── Wrapper.py
├── render.py
├── reconstruct_best.py
├── checkpoints/
├── renders/
├── reconstructions_best/
└── nerf_lego_ship/
    ├── ship/
    │   ├── train/
    │   ├── val/
    │   ├── test/
    │   ├── transforms_train.json
    │   ├── transforms_val.json
    │   └── transforms_test.json
    ├── lego/
    │   ├── train/
    │   ├── val/
    │   ├── test/
    │   ├── transforms_train.json
    │   ├── transforms_val.json
    │   └── transforms_test.json
    ├── drone1/
    └── drone2/
```

## 1. Training

### Train (default settings)
```bash
python Wrapper.py --scene ship
```

### Train with custom settings:

```bash
python Wrapper.py \
  --scene ship \
  --run-tag exp1 \
  --epochs 100000 \
  --rays-per-batch 8192 \
  --num-samples 100 \
  --val-interval 5 \
  --save-interval 10 \
  --render-interval 10
```

### Train without positional encoding:
```bash
python Wrapper.py --scene ship --no-positional-encoding
```

### Test Best Checkpoint 
```bash
python render.py --scene ship --checkpoint-name best_nerf_model.pth
```


# NERF
