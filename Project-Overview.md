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
    C4Context
      title System Context diagram for Internet Banking System
      Enterprise_Boundary(b0, "BankBoundary0") {
        Person(customerA, "Banking Customer A", "A customer of the bank, with personal bank accounts.")
        Person(customerB, "Banking Customer B")
        Person_Ext(customerC, "Banking Customer C", "desc")

        Person(customerD, "Banking Customer D", "A customer of the bank, <br/> with personal bank accounts.")

        System(SystemAA, "Internet Banking System", "Allows customers to view information about their bank accounts, and make payments.")

        Enterprise_Boundary(b1, "BankBoundary") {

          SystemDb_Ext(SystemE, "Mainframe Banking System", "Stores all of the core banking information about customers, accounts, transactions, etc.")

          System_Boundary(b2, "BankBoundary2") {
            System(SystemA, "Banking System A")
            System(SystemB, "Banking System B", "A system of the bank, with personal bank accounts. next line.")
          }

          System_Ext(SystemC, "E-mail system", "The internal Microsoft Exchange e-mail system.")
          SystemDb(SystemD, "Banking System D Database", "A system of the bank, with personal bank accounts.")

          Boundary(b3, "BankBoundary3", "boundary") {
            SystemQueue(SystemF, "Banking System F Queue", "A system of the bank.")
            SystemQueue_Ext(SystemG, "Banking System G Queue", "A system of the bank, with personal bank accounts.")
          }
        }
      }

      BiRel(customerA, SystemAA, "Uses")
      BiRel(SystemAA, SystemE, "Uses")
      Rel(SystemAA, SystemC, "Sends e-mails", "SMTP")
      Rel(SystemC, customerA, "Sends e-mails to")

      UpdateElementStyle(customerA, $fontColor="red", $bgColor="grey", $borderColor="red")
      UpdateRelStyle(customerA, SystemAA, $textColor="blue", $lineColor="blue", $offsetX="5")
      UpdateRelStyle(SystemAA, SystemE, $textColor="blue", $lineColor="blue", $offsetY="-10")
      UpdateRelStyle(SystemAA, SystemC, $textColor="blue", $lineColor="blue", $offsetY="-40", $offsetX="-50")
      UpdateRelStyle(SystemC, customerA, $textColor="red", $lineColor="red", $offsetX="-50", $offsetY="20")

      UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")
```

# Target Build System
- Buildroot

# Hardware Platform
- 1 Raspberry Pi 3B+
- 1 Logitech Webcam C270

# Open Source Projects Used
- [OpenCV](https://opencv.org/)
- [Neovim](https://neovim.io/)
- []

# Previously Discussed Content
- Socket Server

# New Content
- Email server

# Shared Material
- [OpenCV in Buildroot](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/OpenCV-3-Setup-in-Buildroot)
- [RPI Hardware Support](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Support)
- [RPI in Buildroot](https://www.stefanocottafavi.com/raspberry_buildroot_xcompile/)

# Source Code Organization
- [Buildroot]()
- [Application]()

# [Schedule Page](https://github.com/users/nestoralfaro/projects/1/views/1?groupedBy%5BcolumnId%5D=125354434)