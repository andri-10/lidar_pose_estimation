# 6DOF Pose Estimation with LiDAR and Deep Learning

6DOF pose estimation using a vertical LiDAR scanner, conveyor belt, and a small neural network (ONNX) running on an NVIDIA Jetson Orin Nano under ROS 2.

## What it does

This system figures out the exact position and rotation of a 15cm cube:
1. LiDAR mounted vertically scans the object
2. Conveyor moves the cube through the scan area
3. Captures 15 slices (1cm apart) to build a 3D point cloud
4. Extracts per-slice statistical features
5. Neural network predicts the 6DOF pose

Capture is operator-triggered (Enter = capture a slice and advance the conveyor, `s` = predict). Inference itself runs locally on the Jetson with ONNX Runtime (CPU).

## Results

Mean absolute error (MAE) on the held-out test split of the project dataset (real captures plus synthetic samples generated from them), from `model/outputs/metrics.json`:

| | x | y | z | Overall |
|---|---|---|---|---|
| Position (mm) | 1.48 | 2.65 | 1.86 | **2.00** |

| | roll | pitch | yaw | Overall |
|---|---|---|---|---|
| Orientation (°) | 0.28 | 0.37 | 1.37 | **0.68** |

5-fold cross-validation: position MAE 2.1–2.5 mm, angular MAE 0.53–0.63°.
Yaw is the weakest axis. Training curves are in `model/outputs/training_results.png`.

Full write-up: [`docs/ISCF Final Report.pdf`](docs/ISCF%20Final%20Report.pdf) ·
slides: [`docs/ISCF Final Presentation.pdf`](docs/ISCF%20Final%20Presentation.pdf)

---

## Video Demo



https://github.com/user-attachments/assets/1441b410-252a-4e78-b65b-317587027f57


## Data

Real LiDAR captures of the cube were collected on the physical rig. A larger training set was then generated synthetically from those real captures.

## Contributions

**Andri Halili:** synthetic data generation (based on the real captures), model training and ONNX export, ROS 2 integration, and end-to-end system integration (LiDAR, conveyor control, inference, visualization).

---

## Repository Structure
```
├── README.md
├── SETUP.md
├── ros2_ws/
│   └── src/
│       └── lidar_pose_estimation/
│           ├── launch/
│           ├── lidar_pose_estimation/
│           └── config/
├── model/
│   ├── exports/          # ONNX model + scalers
│   └── outputs/          # Training results, metrics, visualizations
└── docs/                 # Report, presentation, API notes
```

---

## Hardware Requirements

- **Computer:** NVIDIA Jetson Orin Nano (8GB)
- **LiDAR:** YDLidar G2
- **Motor:** Lynxmotion LSS Smart Servo
- **Conveyor:** Custom belt system
- **Power:** 12V supply for motor

## Software Requirements

- Ubuntu 22.04 (Jetpack 6.0)
- ROS2 Humble
- Python 3.10
- ONNX Runtime

---

## Quick Start
```bash
# Clone
git clone https://github.com/andri-10/lidar_pose_estimation.git
cd lidar_pose_estimation

# Install Python dependencies (ROS 2 Humble and drivers: see SETUP.md)
pip3 install pyserial numpy onnxruntime matplotlib pandas scikit-learn

# Build ROS2 workspace
cd ros2_ws
colcon build --symlink-install
source install/setup.bash

# Launch (override model_dir / output_dir if your paths differ from ~/iscf/...)
ros2 launch lidar_pose_estimation full_pipeline.launch.py
```

See [SETUP.md](SETUP.md) for detailed installation.

---

## How It Works
```
LiDAR → Angle Filter → Capture 15 slices (1cm apart) 
    → Extract features (min/max/mean/std per slice)
    → ONNX Neural Network → 6DOF Pose (x,y,z,roll,pitch,yaw)
```

**Details:**
- Conveyor moves 1cm between slices (22° motor rotation = 1cm)
- Each slice: 10 features (slice z-position, point count, and min/max/mean/std of the two scan coordinates)
- Total: 15 × 10 = 150 features → MLP (256-128-64-32, dropout 0.2) → 6 DOF output (x, y, z in m; roll, pitch, yaw in rad)
- Exported model is 28 KB (`model/exports/pose_model.onnx`)

---

## Project Info

**Made at:** UTC - Master ISCF  
**Team:** 5 students  
**Year:** 2025-2026

---

## Contributing

Feel free to fork and improve! Open issues or PRs if you find bugs or have ideas.

---

## Contact

**GitHub:** [@andri-10](https://github.com/andri-10)

Open an issue if you have questions!

---

## Useful Links

- [YDLidar G2 Docs](https://www.ydlidar.com/products/view/5.html)
- [LSS Servo Guide](https://wiki.lynxmotion.com/info/wiki/lynxmotion/view/ses-v2/lynxmotion-smart-servo/)
- [ROS2 Humble](https://docs.ros.org/en/humble/)
