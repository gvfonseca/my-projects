# Gustavo's Portfolio
Welcome to my portfolio! This repository contains a collection of my past projects showcasing my skills in signal and image processing, computer vision, embedded and real-time systems, PCB design, and software development.

## About Me
- Name: Gustavo Fonseca
- Education: M.S. in Electrical and Computer Engineering, Carnegie Mellon University (December 2026); B.S. in Electrical Engineering, University of Illinois Urbana-Champaign (May 2025)
- Expertise:
  - Image and signal processing, computer vision, and sensor fusion (visual odometry with stereo and LiDAR)
  - Embedded and real-time systems: Zephyr RTOS, CAN bus, fault-tolerant distributed firmware, and PCB design
  - Platforms: STM32, Raspberry Pi, NVIDIA Jetson, FPGAs, and Android
- Contact: gvfonseca2003@gmail.com
- LinkedIn: [linkedin.com/in/gustavo-v-fonseca](https://www.linkedin.com/in/gustavo-v-fonseca/)

## Projects
### 1. Fusion of Visual and Near-Infrared Images Using Multi-Step Wavelet Transform and Shadow Enhancement
**Gustavo V. B. Fonseca, Pierre Moulin** · University of Illinois Urbana-Champaign · *IEEE International Symposium on Multimedia (ISM) 2026*

**Motivation**: Near-infrared (NIR) images carry information that is missing from the visible spectrum, especially in highly saturated areas, shadows, and haze. Fusing a NIR image into its visual (VIS) counterpart can bring that lost detail back.

**Description**: Improving on the general-purpose enhancement algorithm of Zhang et al. (CVPR 2008), we propose a VIS/NIR fusion method designed specifically for images with shadows. It extends Zhang's method in two ways:
- **Shadow-enhanced mask (WRM\*)**: combines Zhang's Weighted Region Mask with NIR-based shadow detection (Rüfenacht et al., TPAMI 2013), so shadowed areas receive more enhancement, controlled by a shadow enhancement level *E*.
- **Multi-step wavelet decomposition**: performs *K* wavelet decomposition steps instead of one, transferring contrast (bilateral filtering and histogram matching) and texture (subband blending) at every scale.

Only the brightness channel is modified, so the original colors are preserved. We tested the method on 473 VIS/NIR pairs from the EPFL RGB-NIR Scene Dataset using PSNR, LPIPS, and SSIM with the NIR image as the reference, and it significantly improves on Zhang et al. across a variety of conditions.

<table>
<tr>
<td align="center"><a href="https://github.com/gvfonseca/FusionVisNirEnhancement/blob/main/examples/results/0000_country/README.md"><img src="https://raw.githubusercontent.com/gvfonseca/FusionVisNirEnhancement/main/examples/results/0000_country/K4_E0.5.png" width="190" alt="Tree scene enhanced"><br><b>Tree</b></a></td>
<td align="center"><a href="https://github.com/gvfonseca/FusionVisNirEnhancement/blob/main/examples/results/0005_oldbuilding/README.md"><img src="https://raw.githubusercontent.com/gvfonseca/FusionVisNirEnhancement/main/examples/results/0005_oldbuilding/K4_E0.5.png" width="190" alt="Wall scene enhanced"><br><b>Wall</b></a></td>
<td align="center"><a href="https://github.com/gvfonseca/FusionVisNirEnhancement/blob/main/examples/results/0012_street/README.md"><img src="https://raw.githubusercontent.com/gvfonseca/FusionVisNirEnhancement/main/examples/results/0012_street/K4_E0.5.png" width="190" alt="Road scene enhanced"><br><b>Road</b></a></td>
<td align="center"><a href="https://github.com/gvfonseca/FusionVisNirEnhancement/blob/main/examples/results/0069_urban/README.md"><img src="https://raw.githubusercontent.com/gvfonseca/FusionVisNirEnhancement/main/examples/results/0069_urban/K4_E0.5.png" width="190" alt="Apartment scene enhanced"><br><b>Apartment</b></a></td>
</tr>
</table>

*Our results (E = 0.5, K = 4). Click an example to see its VIS/NIR pair, the comparison with Zhang et al., and the metrics for every setting.*

| Image | PSNR gain over VIS, Zhang et al. | PSNR gain over VIS, ours |
|---|--:|--:|
| Tree | 0.12 dB | **0.66 dB** |
| Wall | 0.60 dB | **4.50 dB** |
| Road | -0.01 dB | **0.83 dB** |
| Apartment | 0.07 dB | **0.64 dB** |

**Skills Used**: Python, NumPy, OpenCV, PyWavelets, scikit-image, PyTorch (LPIPS), Wavelet Transform, Bilateral Filtering, Histogram Matching, Shadow Detection, Image Quality Metrics (PSNR, SSIM, LPIPS), Research Writing.

[Project Repository: FusionVisNirEnhancement](https://github.com/gvfonseca/FusionVisNirEnhancement) (code, all example results, and scripts to reproduce the paper's figures)

### 2. Stereo Visual Odometry with FoundationStereo Depth and a LiDAR Baseline
**Gustavo Fonseca, Ethan Crook** · 16-833 Robot Localization and Mapping · Carnegie Mellon University · Fall 2026

**Motivation**: Monocular visual odometry recovers motion only up to scale. Depth fixes that, but in open environments a LiDAR returns very little of it. Could dense depth from a stereo camera fill the gaps?

**Description**: We re-implemented the depth-enhanced visual odometry pipeline of Zhang, Kaess & Singh (2017): feature tracking with Lucas-Kanade optical flow, depth registration from point clouds, frame-to-frame motion estimation with bi-square-weighted Levenberg-Marquardt, and windowed bundle adjustment. We then extended it to take dense point clouds produced from stereo images by FoundationStereo, in place of the LiDAR or alongside it. We compared four depth sources on data we collected around the CMU campus with a stereo camera and LiDAR rig on an NVIDIA Jetson Thor:
- **LiDAR**: LiDAR point clouds only (the baseline, replicating the original paper)
- **Stereo**: FoundationStereo point clouds only
- **Naive Fusion**: LiDAR and stereo clouds concatenated into one cloud
- **Smart Fusion**: LiDAR first, with stereo depth as a lower-confidence fallback when LiDAR has none for a feature

The LiDAR baseline reproduces the original paper's behavior in all three environments we tested. Stereo depth helps in large indoor scenes, where Smart Fusion is the most robust option, but it breaks down at glass and beyond its roughly 10 m range outdoors.

<table>
<tr>
<td align="center" width="50%"><a href="https://github.com/gvfonseca/stereo-lidar-visual-odometry#2-open-indoor-cic-atrium"><img src="https://raw.githubusercontent.com/gvfonseca/stereo-lidar-visual-odometry/main/report/hallway_combined_trajectory_plot.png" width="300" alt="CIC Atrium trajectories for all four depth sources against ground truth"></a><br><sub>All four depth sources tracking the CIC Atrium loop without loop closure.</sub></td>
<td align="center" width="50%"><a href="https://github.com/gvfonseca/stereo-lidar-visual-odometry#hardware"><img src="https://raw.githubusercontent.com/gvfonseca/stereo-lidar-visual-odometry/main/report/LiDAR_rig.jpg" width="300" alt="Stereo camera and LiDAR rig on a push cart"></a><br><sub>Our stereo camera and LiDAR rig (provided by Prof. Anthony Rowe's lab).</sub></td>
</tr>
</table>

**Skills Used**: Python, OpenCV, Open3D, SciPy, Visual Odometry, Feature Tracking, Nonlinear Least Squares (Levenberg-Marquardt), Bundle Adjustment, LiDAR-Camera Calibration (ICP), Stereo Depth Estimation, Sensor Fusion.

[Project Repository: stereo-lidar-visual-odometry](https://github.com/gvfonseca/stereo-lidar-visual-odometry) · [Final Report (PDF)](https://github.com/gvfonseca/stereo-lidar-visual-odometry/blob/main/report/root.pdf)

### 3. Fault-Tolerant Drive-by-Wire Car
**Yash Watal, Gustavo Fonseca, Yuyang Wu** · 18-649 Distributed Embedded Systems · Carnegie Mellon University · Fall 2026

**Motivation**: In a drive-by-wire vehicle, steering and braking are only messages on a network, so a single failed wire or controller must never leave the car uncontrolled. We wanted to build a small car the way production vehicle networks are built: hard deadlines on every path, a defined safe state for every fault, and redundancy throughout.

**Description**: A three-node car driven from a steering wheel and pedals. A Raspberry Pi cockpit and two STM32 zone controllers (steering and drivetrain) talk over two redundant CAN buses, and any node can relay between the buses when a link fails. We designed the full stack ourselves:
- **Custom 4-layer PCB** (250 × 118 mm, 280+ parts) that carries the whole car's electronics: power, both zone controllers, six CAN interfaces, and the Pi interface
- **Real-time firmware** on Zephyr RTOS and Linux, with task priorities set from a worst-case response-time analysis
- **Distributed layer over CAN** with Raft consensus, message fragmentation, and global time sync across the nodes
- **Fail-safe behavior**: on any fault the car brakes, centers the steering, and flashes its hazards, then recovers on its own once the fault clears

Measured on the oscilloscope, a brake command reaches the motors in 700 µs end to end (1.18 ms when relayed through a third node), well within the 2 ms deadline.

<table>
<tr>
<td align="center" width="35%"><a href="./Drive_By_Wire_Car"><img src="./Drive_By_Wire_Car/media/demo.gif" width="200" alt="The car driving across the lab floor"></a><br><sub>Driving the car from a steering wheel.</sub></td>
<td align="center" width="65%"><a href="./Drive_By_Wire_Car#hardware-custom-pcb"><img src="./Drive_By_Wire_Car/images/pcb_3d_iso.png" width="440" alt="3D render of the custom 4-layer PCB"></a><br><sub>Our custom 4-layer PCB.</sub></td>
</tr>
</table>

**Skills Used**: PCB Design (KiCad), Embedded C, Zephyr RTOS, Linux SocketCAN, CAN Bus, Real-Time Scheduling and Response-Time Analysis, Distributed Consensus (Raft), Clock Synchronization, Fault-Tolerant Design, Motor Control (PID), Oscilloscope Debugging.

[Project Link](./Drive_By_Wire_Car)

### 4. Portrait Mode
**Motivation**: Have you ever taken a picture using Portrait Mode on an iPhone? Is it not cool that they are able to highlight the subject and foreground while blurring the background in real-time?

**Description**: Implemented the portrait mode in an Android application, featuring foreground-background segmentation and dynamic video feed manipulation. 

**Skills Used**: Java, Android SDK, Camera API, Real-Time Image Processing, Computer Vision, Embedded Systems.  

[Project Link](./Portrait_Mode)

### 5. Spy Camera Localization
**Motivation**: How can we locate a hidden spy camera? What if we could sniff the packets or messages transmitted by the camera with a portable device that locates the camera?

**Description**: In this project, we utilized an IMU (Inertial Measurement Unit), WiFi receiver, and a Raspberry Pi and developed code to process the IMU and RSSI data to estimate the location of hidden WiFi cameras or transmitters. Our code combined trajectory plotting, signal strength analysis, and real-time feedback for precise positioning.  

**Skills Used**: Python, Sensor Fusion, Sensor Data Processing, Trajectory Analysis, RSSI Integration, Real-Time Localization.  

[Project Link](./Spy_Camera_Localization)

### 6. Implementation of the game "Binding of Issac" on an FPGA
**Motivation**: "Binding of Issac" is an action-adventure 2D game which my partner and I both enjoyed and wanted to recreate with a twist.

**Description**: Our game, "Binding of an ECE Major", is a game designed purely with digital logic in an FPGA; i.e., no software was compiled or interpreted. The game only uses sequential and combinatorial digital circuits. 

**Skills Used**: SystemVerilog, System-on-Chip (SoC) solutions, Assembly, FPGAs, Digital Simulators, State Machines, Timing Analysis, Microprocessor Integration.  

[Project Link](./Binding_of_ECE_game)

### 7. Reproducing "Understanding Deep Learning Requires Rethinking Generalization" by Zhang et al., 2017.
**Motivation**: To get more experience with machine learning, my group and I decided to reproduce an influencial paper in the field.

**Description**: We reproduced the key experiments decribed in Zhang's paper, discussing deep learning generalization and the effects of regularization and data corruption on model performance.  

**Skills Used**: Python, PyTorch, Machine Learning, Data Augmentation, Neural Networks, Reproducibility in Research.  

[Project Link](./CNN_Reproducibility_Challenge)

### 8. Comparing JPEG vs JPEG2000
**Motivation**: JPEG2000 is an evolution of JPEG's image compression standard. However, it is not widely adopted. What are we missing my not adpoting JPEG2000?

**Description**: An in-depth analysis of image compression techniques comparing Progressive and Hierarchical JPEG formats with JPEG2000, focusing on compression efficiency, load times, and their impact on web performance.  

**Skills Used**: Image Compression, Web Performance Testing, Digital Archiving, Mobile Optimization.  

[Project Link](./JPEG_Comparison)



---

Thank you for visiting!

### Cheating Disclaimer
I am not responsible for the use of any of these projects in any class. **Please do not cheat.**

