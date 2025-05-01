# Overview

This page provides an overview of **Darshan Salian**'s contribution to the AESD Final Project.
- I was responsible for Initial buildroot Setup for RPI and Setting up the socket programming infrastructure for real time communication between two Raspberry Pis. I configured a minimal embedded Linux system that could support Python, pip, and dependencies like OpenCV and EasyOCR for on-device OCR processing. I also developed the TCP socket communication pipeline that reliably streamed JPEG frames from the sender Pi to the receiver. Through this role, I ensured the system functioned efficiently

---

# Video Outline

🎥 See **[Project Demonstration Video](https://drive.google.com/file/d/1Lasz6FcwtqnsSoK-lusF4E8mrgBLMuT3/view?usp=drive_link)**

The video demonstrates:
- Setup of 2 RPI
- Demonstrating feature socket programming between 2 RPI
- Inital Buildroot Setup 
- TEXT Detection on OCR Stream

---

# Challenges

The most difficult challenges I faced during the implementation of this project were:

- Challenge 1: Establishing and maintaining a robust TCP/IP connection between two Raspberry Pis for real-time JPEG frame streaming.

- Challenge 2: Verifying real-time OCR output and ensuring test completeness.


---

# Lessons Learned

The most important lessons I learned from this project include:

- Lesson 1: How to implement reliable socket communication in Python using sendall() and custom binary packet headers.

- Lesson 2: How to handle real-time streaming and frame integrity over raw TCP sockets with manual header framing.


---


> _For more technical details, see the full README or source code in this repository._
