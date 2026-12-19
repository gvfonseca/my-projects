# Gustavo's Portfolio
Welcome to my portfolio! This repository contains a collection of my past projects showcasing my skills in signal and image processing, embedded programming, and software development.

## About Me
- Name: Gustavo Fonseca
- Current Position: Electrical Engineering Student at University of Illinois at Urbana Champaign (To graduate in May 2025)
- Expertise: Embedded Signal Processing
- Contact: gvfonseca2003@gmail.com

## Projects
### 1. Fusion of Visual and Near-Infrared Images Using Multi-Step Wavelet Transform and Shadow Enhancement
**Published at IEEE ISM 2026** · with Prof. Pierre Moulin (UIUC)

**Motivation**: Near-infrared (NIR) images capture detail that visual photos lose to shadows, haze, saturation, or low contrast. Fusing the two can recover that detail for applications like remote sensing, surveillance, and photography.

**Description**: Building on Zhang et al. (CVPR 2008), I developed a VIS/NIR fusion method with two extensions: a shadow-enhanced weighting mask that uses NIR-based shadow detection to pull detail out of dark regions, and a multi-step wavelet decomposition that transfers contrast and texture at several scales instead of one. Only the brightness channel is changed, so colors stay true. On 473 image pairs from the EPFL RGB-NIR Scene Dataset, the method improves PSNR, SSIM, and LPIPS over the original approach (e.g., +4.5 dB PSNR gain on a shadowed wall scene, vs. +0.6 dB for the baseline).

<a href="https://github.com/gvfonseca/FusionVisNirEnhancement"><img src="https://raw.githubusercontent.com/gvfonseca/FusionVisNirEnhancement/main/examples/results/0005_oldbuilding/K4_E0.5.png" width="600" alt="Enhanced image of a shadowed stone wall and courtyard, with detail recovered in the dark regions"></a>

*Enhanced result on a shadowed wall scene (K = 4, E = 0.5). See the repository for side-by-side comparisons.*

**Skills Used**: Python, Wavelet Transform, Bilateral Filtering, Histogram Matching, Shadow Detection, Texture and Contrast Transfer, Image Quality Metrics (PSNR, SSIM, LPIPS), Research Writing.

[Project Repository: FusionVisNirEnhancement](https://github.com/gvfonseca/FusionVisNirEnhancement)

### 2. Portrait Mode
**Motivation**: Have you ever taken a picture using Portrait Mode on an iPhone? Is it not cool that they are able to highlight the subject and foreground while blurring the background in real-time?

**Description**: Implemented the portrait mode in an Android application, featuring foreground-background segmentation and dynamic video feed manipulation. 

**Skills Used**: Java, Android SDK, Camera API, Real-Time Image Processing, Computer Vision, Embedded Systems.  

[Project Link](./Portrait_Mode)

### 3. Spy Camera Localization
**Motivation**: How can we locate a hidden spy camera? What if we could sniff the packets or messages transmitted by the camera with a portable device that locates the camera?

**Description**: In this project, we utilized an IMU (Inertial Measurement Unit), WiFi receiver, and a Raspberry Pi and developed code to process the IMU and RSSI data to estimate the location of hidden WiFi cameras or transmitters. Our code combined trajectory plotting, signal strength analysis, and real-time feedback for precise positioning.  

**Skills Used**: Python, Sensor Fusion, Sensor Data Processing, Trajectory Analysis, RSSI Integration, Real-Time Localization.  

[Project Link](./Spy_Camera_Localization)

### 4. Implementation of the game "Binding of Issac" on an FPGA
**Motivation**: "Binding of Issac" is an action-adventure 2D game which my partner and I both enjoyed and wanted to recreate with a twist.

**Description**: Our game, "Binding of an ECE Major", is a game designed purely with digital logic in an FPGA; i.e., no software was compiled or interpreted. The game only uses sequential and combinatorial digital circuits. 

**Skills Used**: SystemVerilog, System-on-Chip (SoC) solutions, Assembly, FPGAs, Digital Simulators, State Machines, Timing Analysis, Microprocessor Integration.  

[Project Link](./Binding_of_ECE_game)

### 5. Reproducing "Understanding Deep Learning Requires Rethinking Generalization" by Zhang et al., 2017.
**Motivation**: To get more experience with machine learning, my group and I decided to reproduce an influencial paper in the field.

**Description**: We reproduced the key experiments decribed in Zhang's paper, discussing deep learning generalization and the effects of regularization and data corruption on model performance.  

**Skills Used**: Python, PyTorch, Machine Learning, Data Augmentation, Neural Networks, Reproducibility in Research.  

[Project Link](./CNN_Reproducibility_Challenge)

### 6. Comparing JPEG vs JPEG2000
**Motivation**: JPEG2000 is an evolution of JPEG's image compression standard. However, it is not widely adopted. What are we missing my not adpoting JPEG2000?

**Description**: An in-depth analysis of image compression techniques comparing Progressive and Hierarchical JPEG formats with JPEG2000, focusing on compression efficiency, load times, and their impact on web performance.  

**Skills Used**: Image Compression, Web Performance Testing, Digital Archiving, Mobile Optimization.  

[Project Link](./JPEG_Comparison)



---

Thank you for visiting!

### Cheating Disclaimer
I am not responsible for the use of any of these projects in any class. **Please do not cheat.**

