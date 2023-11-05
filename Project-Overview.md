# Overview

The goal of this project is to add aesd-char-driver configuration parameters through sysfs. To do so, the base code will be the latest developed code from assignment 9. In addition, this code will be run in a Raspberry Pi 3 Model B+. It will be an individual developed project.

```mermaid
graph TD;
    A[Base Code from Assignment 9]-->C[Raspberry Pi 3 Model B+];
    B[Driver configuration parameter through sysfs]-->C[Raspberry Pi 3 Model B+];
    C[Raspberry Pi 3 Model B+]-->D[Final project];
```

# Target Build System

Buildroot will be used as target build system.

# Hardware Platform

Raspberry Pi 3 Model B+ (I will provide it myself).

# Open Source Projects Used

No open source projects will be used.

# Previously Discussed Content

I plan to use all the development done by now. I will base my new development in the previously lectures about sysfs and kernel modules.

# New Content

The new content will be related with adapting the build system to the new hardware board Raspberry Pi. In addition to this, a new paremeter to configure aesd-char-driver will be implemented. This parameter will be able to configure the size of the circular buffer array.

# Shared Material

N/A.

# Source Code Organization

- Buildroot Repository will be hosted at https://github.com/cu-ecen-aeld/final-project-iker-conde-ziv
- Application code will be hosted in a repository at https://github.com/cu-ecen-aeld/assignments-3-and-later-iker-conde-ziv

# Team members

This project will be developed just by myself.

# Schedule Page

Link to the schedule wiki page: https://github.com/users/iker-conde-ziv/projects/2
