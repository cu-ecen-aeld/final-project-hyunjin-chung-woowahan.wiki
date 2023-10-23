# Overview
## Motivation
Log is very important in computer engineering, especially on embedded systems, where there are no interfaces such as keyboards, mouse, and monitors, making it difficult to notice the problem immediately. Therefore, it is inevitable to store and manage log data in order to analyze issues later.

## Goal
I want to save the system monitoring data in this project. Because embedded operates the system in a variety of environments, checking and recording the temperature, cpu usage, memory, and the status of peripherals is a great help to analyze the issue. Therefore, I would like to develop this and use it in my other projects in the future.

First, various system monitoring data such as cpu usage, memory usage, amd temperature will be collect and saved in real time. This data will be sent to the specific server.

## Diagram
![Screenshot from 2023-10-23 22-23-39](https://github.com/cu-ecen-aeld/final-project-hyunjin-chung-woowahan/assets/131136080/452c01f4-cf31-40eb-9e3f-663e68562500)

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