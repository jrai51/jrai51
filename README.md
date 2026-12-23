# Jagrit Rai

I build software that turns sensor measurements into estimates of where things are and how they move.

I'm an MASc student in Electrical and Computer Engineering at the University of Toronto. In the lab, I work on single-photon LiDAR. I wrote the Python pipeline that steers a MEMS mirror, records photon arrival times at each scan position, and turns those measurements into a depth map.

I studied computer science and AI at Queen’s University and spent 16 months at Defence Research and Development Canada working on radar detection and multi-target tracking.

[LinkedIn](https://www.linkedin.com/in/jagrit-rai51/) · [Publications](#publications)

## Selected projects

### [Night Fury · Landing pad perception](https://github.com/jrai51/QADT-ZedSDK-Container)

For the Queen’s Aerospace Design Team, I trained a YOLOv5s helipad detector and integrated it with a ZED stereo camera to estimate the pad’s position in 3D. The detector reached **0.95 mAP@0.5** on 3,521 validation images. The repository documents my work on the Docker and TensorRT setup for NVIDIA Jetson.

[Runway photo via Daniel Chen](https://danielchenportfolio.com/assets/qadt-night-fury-runway.jpg) · [QADT’s 2024 competition recap](https://www.linkedin.com/posts/qadt_in-may-2024-queens-aerospace-design-team-activity-7222039850588196864-pz-Y)

### [Depth completion · LiDAR and monocular vision](https://github.com/jrai51/RGB-LiDAR-Fusion-Depth-Completion)

How much does a camera help when LiDAR returns are sparse? I combined a monocular depth estimate with LiDAR in a two-branch U-Net. On 200 held-out KITTI frames, the residual model reduced RMSE from **2.80 m to 2.40 m** compared with LiDAR alone.

![KITTI scene, monocular depth, sparse LiDAR and three depth predictions](https://raw.githubusercontent.com/jrai51/RGB-LiDAR-Fusion-Depth-Completion/main/figs/VISUALIZED_COMPARISON.png)

### [Depth inpainting · Recovering missing geometry](https://github.com/jrai51/depth-only-inpainting)

I removed regions covering 5–20% of each depth map and tested how much geometry a U-Net could recover using depth alone. Across 5,482 held-out maps, global RMSE was **2.88 m**, compared with **7.04 m** for the best classical baseline.

### [Multi-target tracking · Stone Soup tutorial](https://github.com/jrai51/SAS_StoneSoup_Tutorial_2023)

I presented a tutorial at IEEE SAS 2023 on how a tracker handles ambiguous measurements when several targets could have generated the same detection.

## Publications

- [Lightweight Convolutional Neural Network-based Drone Detection Using Radar Spectrograms](https://doi.org/10.1109/ISSI63632.2024.10720508) · IEEE ISSI 2024
- [Real-Time Target Tracking Library in Python](https://doi.org/10.1109/CCECE59415.2024.10667067) · IEEE CCECE 2024
