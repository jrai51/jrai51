# Jagrit Rai

I’m an MASc candidate in Electrical and Computer Engineering at the **University of Toronto**, where I study single-photon LiDAR and computational imaging in the Helmy Group.

My research focuses on developing transformer-based models to reconstruct dense depth maps from sparse single-photon LiDAR measurements. I generate training data through physics-based simulations of photon arrival times. For experimental measurements, I assembled and characterized a 1550 nm time-of-flight imaging system using picosecond laser pulses, a single-photon avalanche diode (SPAD), and time-correlated single-photon counting.

I hold a Bachelor of Computing (Honours) with a specialization in artificial intelligence from Queen’s University. As a Junior Defence Scientist at Defence Research and Development Canada, I developed radar-based drone detection and real-time multi-target tracking algorithms. This work led to two first-author IEEE conference papers.

[LinkedIn](https://www.linkedin.com/in/jagrit-rai51/) · [Publications](#publications)

## Selected projects

### [Night Fury · Landing pad perception](https://github.com/jrai51/QADT-ZedSDK-Container)

For the Queen’s Aerospace Design Team, I trained a YOLOv5s helipad detector and integrated it with a ZED stereo camera to estimate the pad’s position in 3D. The detector reached **0.95 mAP@0.5** on 3,521 validation images. The repository documents my work on the Docker and TensorRT setup for NVIDIA Jetson.

[Runway photo via Daniel Chen](https://danielchenportfolio.com/assets/qadt-night-fury-runway.jpg) · [QADT’s 2024 competition recap](https://www.linkedin.com/posts/qadt_in-may-2024-queens-aerospace-design-team-activity-7222039850588196864-pz-Y)

### [Depth completion · LiDAR and monocular vision](https://github.com/jrai51/RGB-LiDAR-Fusion-Depth-Completion)

I trained a two-branch U-Net to fuse sparse LiDAR measurements with monocular depth estimates from Depth Anything V2. On 200 held-out KITTI frames, the residual model reduced RMSE from **2.80 m to 2.40 m** compared with LiDAR alone.

![KITTI scene, monocular depth, sparse LiDAR and three depth predictions](https://raw.githubusercontent.com/jrai51/RGB-LiDAR-Fusion-Depth-Completion/main/figs/VISUALIZED_COMPARISON.png)

### [Depth inpainting · Recovering missing geometry](https://github.com/jrai51/depth-only-inpainting)

I evaluated depth-only reconstruction of missing regions covering 5–20% of each KITTI depth map. Across 5,482 held-out maps, global RMSE was **2.88 m**, compared with **7.04 m** for the best classical baseline.

![Withheld KITTI depth samples in pink above matching crops of ground truth and U-Net prediction](https://raw.githubusercontent.com/jrai51/depth-only-inpainting/main/figures/KITTI-inpainting.png)

*Pink marks the depth samples withheld from the model. The lower panels compare the outlined region on the same depth scale.*

### [Multi-target tracking · Stone Soup tutorial](https://github.com/jrai51/SAS_StoneSoup_Tutorial_2023)

I presented a tutorial on Joint Probabilistic Data Association (JPDA) for multi-target radar tracking at IEEE SAS 2023. The notebook demonstrates track estimation from simulated bearing and range measurements.

## Publications

- [Lightweight Convolutional Neural Network-based Drone Detection Using Radar Spectrograms](https://doi.org/10.1109/ISSI63632.2024.10720508) · IEEE ISSI 2024
- [Real-Time Target Tracking Library in Python](https://doi.org/10.1109/CCECE59415.2024.10667067) · IEEE CCECE 2024
