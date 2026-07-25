# A-framework-for-preventing-unauthorized-drone-intrusions-through-radar-detection-and-GPS-spoofing

This repository documents the implementation and reproduction of the work presented in the research paper:

**“A Framework for Preventing Unauthorized Drone Intrusions Through Radar Detection and GPS Spoofing”**

The paper was published in **2024** in the **Ain Shams Engineering Journal**.

## Project Overview

The project presents a framework for detecting unauthorized drones and preventing them from entering a protected area.

The complete system combines radar-based drone detection with GPS spoofing. The radar detects and estimates the position of an approaching drone, while the GPS-spoofing system transmits alternative GPS coordinates toward the drone.

The overall workflow is:

1. Detect an approaching drone using radar.
2. Estimate the drone’s range, velocity, azimuth and elevation angle.
3. Determine the direction in which the spoofing signal should be transmitted.
4. Generate a GPS signal containing selected coordinates.
5. Transmit the generated signal using a software-defined radio.
6. Observe how the GPS receiver responds to the generated coordinates.

## Main Parts of the Project

### 1. Radar Simulation

An L-band pulse-Doppler radar is simulated to detect the drone and estimate its range, velocity and azimuth.

### 2. Phased-Array Receiver

A linear phased-array receiver is added to the radar system to determine the drone’s elevation angle.

### 3. Digital Beamforming

Digital beamforming is used to process signals received by the phased-array antenna and estimate the direction of arrival of the reflected radar signal.

### 4. Target Detection and Position Estimation

Matched filtering, Doppler processing and CFAR detection are used to identify possible targets and estimate their position.

### 5. GPS Signal Generation

Satellite ephemeris data and selected coordinates are used to generate a GPS signal representing an alternative location.

### 6. Software-Defined Radio Transmission

The generated GPS signal is transmitted using a software-defined radio and tested with different GPS receivers.

### 7. Experimental Validation

The radar beamforming and GPS signal-generation components are tested using laboratory hardware, GPS modules, mobile devices and a GPS-equipped drone.

## Repository Purpose

This repository will provide a practical guide for reproducing selected results from the paper.

It will include:

- Required software and hardware
- Installation and build instructions
- Commands used to generate the GPS signal
- Radar and beamforming simulations
- Software-defined radio configuration
- Receiver testing procedures
- Results and troubleshooting information

Some implementation details included in this repository were not provided in the original paper. These additions will be clearly identified and documented.

## Project Status

This repository is currently under development. Detailed instructions for each part of the system will be added gradually.

## Responsible Use

The material in this repository is intended for authorized research, education and controlled laboratory testing. Radio-frequency experiments should only be performed in environments where transmission is permitted and cannot interfere with real navigation systems or nearby devices.
