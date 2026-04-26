# assignment1-computer-vision
# Computer Vision Assignment: Image Processing & Edge Detection
**Student Name:**(Youssef Anas)
**Student ID:** 223103664
**Institution:** GU

## Project Overview
This project implements a complete image processing pipeline, starting from raw image acquisition to advanced edge detection using the Canny and Marr-Hildreth algorithms. The project was developed as part of the Computer Science/Engineering curriculum to demonstrate the application of mathematical kernels in digital signal processing.

## Features
* **Image Pre-processing:** Resizing and RGB channel decomposition.
* **Manual Convolution:** Implementation of a 3x3 weighted smoothing kernel without using built-in filter functions.
* **Gaussian Smoothing:** Multi-scale noise reduction using varying Sigma (σ) values.
* **Marr-Hildreth:** Second-derivative edge detection using 7x7 LoG kernels and zero-crossing logic.
* **Canny Edge Detection:** A multi-stage pipeline including Sobel gradients, Orientation Mapping, Non-Maximum Suppression, and Hysteresis.

## Prerequisites
To run the code, ensure you have Python 3.x installed along with the following dependencies:

```bash
pip install opencv-python numpy matplotlib
python assignment_main.py


   1. Libraries Used
Include this list in the README so they know what to install:

opencv-python (cv2)

numpy

matplotlib (if used for plotting)

google-colab (only if you are submitting a Colab link)

2. Hardware/Software Requirements
Python Version: 3.8 or higher.

Recommended IDE: VS Code or PyCharm (or mention Google Colab).

Screen Resolution: Best viewed on a 1080p monitor (since your image is 1024x768).
