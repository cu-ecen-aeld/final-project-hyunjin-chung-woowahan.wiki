# Overview
## Motivation
Log is very important in computer engineering, especially on embedded systems, where there are no interfaces such as keyboards, mouse, and monitors, making it difficult to notice the problem immediately. Therefore, it is inevitable to store and manage log data in order to analyze issues later.

## Goal
I want to save the system monitoring data in this project. Because embedded operates the system in a variety of environments, checking and recording the temperature, cpu usage, memory, and the status of peripherals is a great help to analyze the issue. Therefore, I would like to develop this and use it in my other projects in the future.

Various system monitoring data such as cpu usage, memory usage, disk throughput will be collect and saved in real time. This data will be sent to the specific server. Server saved this data in the specific file. So if issues occur, we can analyze it with this system monitoring data.

## Diagram
![image](https://github.com/cu-ecen-aeld/final-project-hyunjin-chung-woowahan/assets/131136080/58060a5a-963b-45e2-bdf7-f48d76c02b2b)

# Target Build System
buildroot

# Hardware Platform
Qemu will be used because I have no embedded system board. For qemu, I will use the target system with cortex-a53.

# Open Source Projects Used
In this project, Linux Kernel, Buildroot build environment are the open-source components.

Link: [Buildroot](https://github.com/buildroot/buildroot)

# Previously Discussed Content
* The knowledge related to Buildroot build system
* The scripting skills for daemon
* Understanding about Linux kernel for executing daemon
* Server-Client communication for sending data

# New Content
* Collect system monitoring data
* A lots of system resources
* Client-side programming to send system monitoring data
* Communication method between server and client

# Shared Material
I don't have any plan to use other coursework.

# Source Code Organization
Buildroot will be hosted at [cu-ecen-aeld/final-project-hyunjin-chung-woowahan](https://github.com/cu-ecen-aeld/final-project-hyunjin-chung-woowahan/)

# Schedule Page
Shared schedule wiki page located at [Schedule Page](https://github.com/users/hyunjin-chung-woowahan/projects/1/views/1?groupedBy%5BcolumnId%5D=62185106)

# QEMU (Device)
Also, the system monitoring data are saved in QEMU.
![Screenshot from 2023-10-29 22-18-34](https://github.com/cu-ecen-aeld/final-project-hyunjin-chung-woowahan/assets/131136080/972e4989-e24e-4e53-987b-0b95baa7e3b7)

# HOST (Server)
Server receive system monitoring data and saved it in this file.
![Screenshot from 2023-10-29 22-52-14](https://github.com/cu-ecen-aeld/final-project-hyunjin-chung-woowahan/assets/131136080/56bafb9c-9ade-4bb0-9ae7-a063efe9ee14)

the saved data is like below.

![Screenshot from 2023-10-29 22-51-39](https://github.com/cu-ecen-aeld/final-project-hyunjin-chung-woowahan/assets/131136080/126ab7d6-78b3-4cac-83d0-c3a54ca85202)

# Demo Video
[Video Link](https://github.com/cu-ecen-aeld/final-project-hyunjin-chung-woowahan/wiki/Final-Project-Video)

# Future Work
* Use systemd service for system data collector
* Include to monitor device temperatures
* Include to collect logs such as syslog or standard output