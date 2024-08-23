# Overview
OpenSpot involves the development of an embedded system hosted on a Raspberry Pi using Buildroot, designed to detect available parking spots in a parking lot using a Logitech C270 webcam. The system captures live video frames and processes them to identify free parking spaces. The core functionality is implemented in C++ using the OpenCV library for image processing tasks. It captures an image frame from the webcam, processes it to detect parking spots, and determines if these spots are free based on placeholder logic. The results are then pushed via email, indicating the number of available parking spots. This project is the culmination of my coursework, demonstrating my knowledge in embedded systems by integrating hardware and software to create a practical, real-time parking spot detection solution.

# Goals
- Build custom Linux image for the Raspberry Pi using Buildroot.
- Capture live video frames using a Logitech C270 webcam through a kernel driver.
- Push notifications via email with real-time updates on parking availability.

# Motivation
OpenSpot aims to provide a practical solution for parking spot detection, thereby enhancing the overall parking experience by reducing the time and frustration associated with finding available spaces. This system addresses the common issue of overcrowded parking lots and inefficient space utilization, leading to a more streamlined and user-friendly experience for drivers. By leveraging embedded systems technology, OpenSpot is not only a standalone solution but also possesses the potential to be integrated into larger, more complex systems. This includes applications in smart vehicles equipped with automated parking assistance and urban surveillance networks that monitor and manage public parking facilities. Additionally, the system sends email notifications to users, providing real-time updates on parking availability, further enhancing convenience. Ultimately, OpenSpot represents a significant step towards smarter, more efficient urban infrastructure and contributes to the broader goal of developing intelligent transportation systems.

# Block Diagram (WIP)
```mermaid
sequenceDiagram
    RaspberryPi ->> Webcam: Initialize and capture frame
    Webcam -->> RaspberryPi: Send captured frame
    RaspberryPi ->> OpenCV: Process frame for parking spot detection
    OpenCV -->> RaspberryPi: Return processed data
    RaspberryPi ->> PlaceholderLogic: Check if spots are free
    PlaceholderLogic -->> RaspberryPi: Return free spots count
    RaspberryPi ->> Listener: Push notification with spots count
    RaspberryPi ->> EmailService: Send email notification with spots count
    EmailService -->> User: Receive email notification
```

# Target Build System
- Buildroot

# Hardware Platform
- 1 Raspberry Pi 3B+
- 1 Logitech Webcam C270

# Open Source Projects Used
- [OpenCV](https://opencv.org/)
- [Neovim](https://neovim.io/)
- [Buildroot](https://buildroot.org/downloads/manual/manual.html)
- Something for the email service (TBD)

# Previously Discussed Content
- Socket Server: for turning the application as a daemon, handling multiple threads, and implementing a simple server.
- Assignment 3 & 9: to use a similar structure-e.g., external tree, testing, etc.

# New Content
- Email service

# Shared Material
- [OpenCV in Buildroot](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/OpenCV-3-Setup-in-Buildroot)
- [RPI Hardware Support](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Support)
- [RPI in Buildroot](https://www.stefanocottafavi.com/raspberry_buildroot_xcompile/)

# Source Code Organization
- [Buildroot](https://github.com/cu-ecen-aeld/final-project-nestoralfaro)
- [Application](https://github.com/nestoralfaro/final-project-assignment-nestoralfaro)

# [Schedule Page](https://github.com/users/nestoralfaro/projects/1/views/1?groupedBy%5BcolumnId%5D=125354434)