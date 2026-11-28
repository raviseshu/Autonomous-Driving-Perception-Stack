# AIML-04: Autonomous Driving Perception Stack

A modular perception pipeline for autonomous driving that performs object detection, multi-object tracking, lane detection, monocular depth estimation, ONNX export, TensorRT benchmarking, and experiment tracking.

> **Status:** Core offline perception modules are implemented. CARLA + ROS 2 integration and the final obstacle-reacting demo/video are **not completed** within the project timeline.

## Features

- BDD100K/KITTI dataset exploration and class-balance analysis
- YOLO-based vehicle and pedestrian detection
- ByteTrack / DeepSORT multi-object tracking
- Classical OpenCV lane detection
- Segmentation-based lane-detection comparison
- MiDaS monocular depth estimation
- Approximate object-distance estimation
- ONNX export and TensorRT optimization
- Latency and FPS benchmarking
- Weights & Biases experiment tracking
- Unit tests and reproducible documentation

## Project Status

| Milestone | Status | Evidence |
|---|---|---|
| Dataset exploration and class balance | Completed | `notebooks/dataset_exploration.ipynb` |
| YOLO fine-tuning | Completed | `scripts/train_yolo.py`, W&B screenshots |
| Object tracking | Completed | `src/tracking/`, sample output images |
| Classical lane detection | Completed | `src/lanes/`, sample output images |
| Segmentation lane comparison | Partially completed | `docs/benchmark_results.md` |
| MiDaS depth estimation | Completed | `src/depth/`, sample output images |
| CARLA + ROS 2 integration | Not completed | Planned design in `docs/architecture.md` |
| ONNX / TensorRT optimization | Completed | `results/latency_fps.csv` |
| W&B experiment tracking | Completed | `docs/wandb_screenshots/` |
| Obstacle-reacting demo video | Not completed | N/A |

## Architecture

```text
BDD100K / KITTI frames
        |
        v
YOLO object detection
        |
        +--> ByteTrack / DeepSORT tracking
        |
        +--> OpenCV lane detection
        |
        +--> Segmentation lane detection
        |
        +--> MiDaS monocular depth estimation
        |
        v
Object distance estimation
        |
        v
Visualization, metrics, W&B logging
        |
        v
ONNX export --> TensorRT optimization --> latency / FPS benchmark
```

### Planned CARLA + ROS 2 integration

```text
CARLA Simulator
        |
        v
Virtual RGB camera
        |
        v
CARLA ROS 2 Bridge
        |
        v
ROS 2 image topic
        |
        v
Perception nodes
        |
        v
Obstacle / distance / lane outputs
        |
        v
Vehicle control and demo recording
```

## Repository Structure

```text
AIML-04-autonomous-driving-perception/
├── README.md
├── requirements.txt
├── environment.yml
├── .gitignore
├── LICENSE
├── configs/
├── data/
├── docs/
├── notebooks/
├── scripts/
├── src/
├── tests/
├── results/
└── weights/
```

## Tech Stack

- Python 3.10
- PyTorch and Ultralytics YOLO
- OpenCV, NumPy, Pandas, Matplotlib
- ByteTrack / DeepSORT
- MiDaS
- ROS 2 and CARLA Simulator
- ONNX Runtime and TensorRT
- Weights & Biases
- pytest

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>/AIML-04-autonomous-driving-perception
```

### 2. Create the environment

```bash
conda create -n ad-perception python=3.10 -y
conda activate ad-perception
pip install -r requirements.txt
```

### 3. Download dataset

Place BDD100K or KITTI data under:

```text
data/raw/
```

Do not commit large dataset files. See `data/README.md`.

### 4. Download pretrained weights

Place YOLO and MiDaS weights under:

```text
weights/
```

See `weights/README.md` for expected filenames.

### 5. Explore the dataset

```bash
jupyter notebook notebooks/dataset_exploration.ipynb
```

### 6. Train YOLO

```bash
python scripts/train_yolo.py --config configs/yolov8.yaml
```

### 7. Run inference and tracking

```bash
python scripts/run_inference.py --source data/raw/sample_frames --output results/outputs
```

### 8. Export and benchmark

```bash
python scripts/export_onnx.py --weights weights/yolo_best.pt --output weights/yolo_best.onnx
python scripts/build_tensorrt.py --onnx weights/yolo_best.onnx --engine weights/yolo_best.engine
python scripts/benchmark.py --models weights/yolo_best.pt weights/yolo_best.onnx weights/yolo_best.engine
```

### 9. Run tests

```bash
pytest -v
```

## Results

| Model / pipeline | mAP@0.5 | mAP@0.5:0.95 | Latency (ms) | FPS |
|---|---:|---:|---:|---:|
| YOLO PyTorch | Fill after training | Fill after training | Fill after benchmark | Fill after benchmark |
| YOLO ONNX | Fill after export | Fill after export | Fill after benchmark | Fill after benchmark |
| YOLO TensorRT | Fill after optimization | Fill after optimization | Fill after benchmark | Fill after benchmark |
| Full perception pipeline | N/A | N/A | Fill after benchmark | Fill after benchmark |

## Demo

A final CARLA demo video was not completed. The repository instead provides:

- Sample detection, tracking, lane, and depth outputs in `results/screenshots/`
- Benchmark results in `results/`
- W&B experiment screenshots in `docs/wandb_screenshots/`
- Architecture and integration design in `docs/`

## Limitations

- Monocular depth estimation provides approximate distance and is not metrically reliable without calibration.
- Classical lane detection can fail with poor lighting, shadows, occlusion, and complex intersections.
- TensorRT performance depends on GPU architecture, driver version, TensorRT version, and input resolution.
- CARLA + ROS 2 integration is documented as future work and was not completed.

## License

MIT License. See `LICENSE`.
