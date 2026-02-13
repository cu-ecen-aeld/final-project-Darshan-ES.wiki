# Distributed Visual Keyword Detection System Using Buildroot Linux & OCR

## Overview
This project implements a real-time OCR-based visual keyword detection system using a dual-Raspberry Pi setup. The system is designed to capture and analyze visual data from a live camera feed to detect and validate the appearance of specific target words. It leverages the capabilities of  Optical Character Recognition (OCR) to interpret text displayed in the environment, such as handwritten or printed labels. The sender Raspberry Pi is responsible for acquiring video frames and transmitting them over a network connection, while the receiver Raspberry Pi decodes the images, processes them with EasyOCR, and continuously monitors the extracted text for occurrences of words.

## Block Diagram
![Text Detection Block Diagram](https://github.com/user-attachments/assets/aa7be466-7bd3-4a42-ae04-7ca9b9b7df98)


## Target Build System
We plan to use Buildroot v2024.02.x to deploy to Raspberry Pi 4

## Hardware Platform
By using an SD card to load a custom buildroot Linux image, our project intends to support the Raspberry Pi 4 and Pycam for image capturing hardware. We will further use our final project package as the aesd-assignments package along with the Linux buildroot image. All of this is based on our buildroot repository for Assignment 5.

## Open-Source Projects Used
We plan to use the [EasyOCR](https://github.com/JaidedAI/EasyOCR) library.

## Previously Discussed Content
includes socket programming from Assignment 6  
building a custom Linux image using Buildroot from assignment 4

## New Content
Involves deploying the Linux image to a Raspberry Pi, interfacing a USB camera through an in-tree kernel module.
performing frame-level processing in user space using OpenCV
text detection using OCR techniques in user space with OpenCV and EasyOCR
   
## Shared Material
N/A

## Source Code Organization
Buildroot Repository: [Sriram final Project](https://github.com/cu-ecen-aeld/final-project-Sriramz2002)

Application Repository: [Darshan final project](https://github.com/cu-ecen-aeld/final-project-Darshan-ES)  

## Team project member
Darshan Salian: Responsible for Buildroot and Socket programming  
Sriram Kumar: Responsible for Device Driver and Ai implementation

## Schedule Page
Project Schedule:[Here](https://github.com/users/Sriramz2002/projects/3)


## Student Demo Videos

## Future Work
-Multi-language OCR Support  
-Extend EasyOCR or Tesseract to support detection of other scripts (e.g., Spanish, Tamil, etc.)  
-Automatically switch languages based on location or input


