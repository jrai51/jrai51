# Jagrit Rai
<!-- 
**Seeking a Summer 2027 internship in computer vision, 3D perception or robotics**  
Austin, TX or Toronto, ON · May–August, including 10–12 week terms · [LinkedIn](https://www.linkedin.com/in/jagrit-rai51/) -->

I’m an MASc candidate in Electrical and Computer Engineering at the **University of Toronto**, where I study single-photon LiDAR and computational imaging in the Helmy Group. I expect to graduate in September 2027.

My research focuses on developing transformer-based models to reconstruct dense depth maps from sparse single-photon LiDAR measurements. I generate training data through physics-based simulations of photon arrival times. For experimental measurements, I assembled and characterized a 1550 nm time-of-flight imaging system using picosecond laser pulses, a single-photon avalanche diode (SPAD), and time-correlated single-photon counting.

I earned my Bachelor of Computing (Honours) with a specialization in artificial intelligence at Queen’s University. During 16 months as a Junior Defence Scientist at Defence Research and Development Canada, I developed algorithms for drone detection from radar data and multi-target tracking. This work led to [two first-author IEEE papers](#publications).

## Selected projects

### [Depth inpainting · Recovering missing geometry](https://github.com/jrai51/depth-only-inpainting)

I trained a U-Net in PyTorch to fill gaps covering 5–20% of a depth map using only the surrounding depth values. On 5,482 held-out KITTI maps, the U-Net reduced RMSE **inside the gaps from 13.96 m to 5.44 m** compared with an iterative bilateral filter.

![Withheld KITTI depth samples in pink above matching crops of ground truth and U-Net prediction](https://raw.githubusercontent.com/jrai51/depth-only-inpainting/main/figures/KITTI-inpainting.png)

*Pink marks the depth samples withheld from the model. The lower panels compare the outlined region on the same depth scale.*

[Compare all four methods](https://github.com/jrai51/depth-only-inpainting#results) · [Read the report](https://github.com/jrai51/depth-only-inpainting/blob/main/Depth_Inpainting_Paper-1.pdf)

### [Night Fury · Landing pad perception](https://github.com/jrai51/QADT-ZedSDK-Container)

For the Queen’s Aerospace Design Team, I trained a YOLOv5s helipad detector and integrated it with a ZED stereo camera to estimate the pad’s position in 3D. The detector reached **0.95 mAP@0.5** on 3,521 validation images. The repository documents my work on the Docker and TensorRT setup for NVIDIA Jetson.

[Runway photo via Daniel Chen](https://danielchenportfolio.com/assets/qadt-night-fury-runway.jpg) · [QADT’s 2024 competition recap](https://www.linkedin.com/posts/qadt_in-may-2024-queens-aerospace-design-team-activity-7222039850588196864-pz-Y)

### [Depth completion · LiDAR and monocular vision](https://github.com/jrai51/RGB-LiDAR-Fusion-Depth-Completion)

I trained a two-branch U-Net to fuse sparse LiDAR measurements with monocular depth estimates from Depth Anything V2. On 200 held-out KITTI frames, the residual model reduced RMSE from **2.80 m to 2.40 m** compared with LiDAR alone.

![KITTI scene, monocular depth, sparse LiDAR and three depth predictions](https://raw.githubusercontent.com/jrai51/RGB-LiDAR-Fusion-Depth-Completion/main/figs/VISUALIZED_COMPARISON.png)

### [Multi-target tracking · Stone Soup tutorial](https://github.com/jrai51/SAS_StoneSoup_Tutorial_2023)

I presented a tutorial on Joint Probabilistic Data Association (JPDA) for multi-target radar tracking at IEEE SAS 2023. The [Python notebook](https://github.com/jrai51/SAS_StoneSoup_Tutorial_2023/blob/main/jpda_tutorial.ipynb) shows how to track multiple targets when a radar return could belong to more than one track.

### [Markerless pose estimation · Okamoto Lab](https://github.com/jrai51/SFN-Mouse-Pose-Estimation)

At the University of Toronto, I trained and applied a SLEAP model to track mouse body landmarks in video. The lab used the resulting coordinates for behavioural analysis. [View an annotated trial (AVI)](https://github.com/jrai51/SFN-Mouse-Pose-Estimation/blob/main/output_vids/trial_2_pose_output.h5.avi)

## Publications

- [Lightweight Convolutional Neural Network-based Drone Detection Using Radar Spectrograms](https://doi.org/10.1109/ISSI63632.2024.10720508) · IEEE ISSI 2024  
  My CNN used 762,050 trainable parameters to detect drones in radar spectrograms, compared with 2,226,434 for the MobileNetV2 baseline.
- [Real-Time Target Tracking Library in Python](https://doi.org/10.1109/CCECE59415.2024.10667067) · IEEE CCECE 2024  
  My standalone Python tracker achieved a **7.8× speedup** over Stone Soup in the paper’s simulated tracking scenario.
