# Predictive Thermal-Aware Task Migration for Real-Time Multicore Embedded Systems

![Research](https://img.shields.io/badge/Research-Embedded%20Systems-blue)
![MATLAB](https://img.shields.io/badge/MATLAB-R2024-orange)
![Scheduling](https://img.shields.io/badge/Algorithm-EDF-success)
![Status](https://img.shields.io/badge/Status-Under%20Review-yellow)
![License](https://img.shields.io/badge/License-MIT-green)

## Table of Contents

- Overview
- Problem Statement
- Proposed Solution
- System Architecture
- Features
- Performance Results
- Repository Structure
- Future Work
- Author
- 
> A predictive thermal-aware scheduling framework for multicore embedded systems that proactively migrates tasks to improve thermal stability, reduce energy consumption, and enhance real-time performance.

## Overview

Modern multicore embedded systems execute multiple real-time tasks simultaneously, often leading to thermal hotspots, increased energy consumption, and missed deadlines.

This project presents a predictive thermal-aware task migration scheduler that forecasts processor temperatures and proactively migrates tasks before thermal violations occur.

The framework integrates:

- Earliest Deadline First (EDF) Scheduling
- Temperature Prediction
- Thermal-Aware Task Migration
- Power & Thermal Modeling
- Performance Evaluation

---
## Problem Statement

Traditional real-time scheduling algorithms, such as Earliest Deadline First (EDF), prioritize meeting task deadlines but do not account for thermal behavior in multicore processors. Continuous execution of high-priority tasks on the same core can lead to thermal hotspots, increased power consumption, thermal throttling, and reduced system reliability.

This project addresses these challenges by introducing a predictive thermal-aware task migration framework that forecasts future core temperatures and proactively redistributes workloads before thermal thresholds are exceeded.

## Proposed Solution

The proposed scheduling framework integrates predictive temperature estimation with EDF scheduling to improve thermal management in multicore embedded systems.

The scheduler continuously:

- Monitors processor workload
- Predicts future core temperatures
- Detects potential hotspots
- Selects an optimal destination core
- Migrates tasks before overheating occurs
- Evaluates thermal and energy performance

This proactive approach reduces thermal stress while maintaining real-time execution guarantees.
## Key Features

- Predictive temperature estimation
- EDF-based scheduling
- Thermal-aware task migration
- Energy-efficient workload balancing
- Reduced deadline misses
- Improved thermal stability

---

## Performance Results

| Metric | EDF Scheduler | Proposed Scheduler |
|---------|--------------:|-------------------:|
| Energy Consumption | 20000 J | **10010 J** |
| Energy Reduction | — | **49.9%** |
| Deadline Miss Ratio | 0.663 | **0.0198** |
| Deadline Miss Reduction | — | **97%** |
| Thermal Stability | Moderate | High |

## Technologies Used

- MATLAB
- Embedded Systems
- Real-Time Scheduling
- Multicore Processor Architecture
- Thermal Modeling

---
🚧 Current Status

- Conference paper submitted for peer review.
- MATLAB simulation completed.
- Hardware implementation planned as future work.

---
## Repository Structure

```
predictive-thermal-aware-task-migration/
│
├── README.md
├── docs/
├── images/
├── matlab/
├── results/
└── LICENSE
```

## Author

**Vishwanath Reddy Malekadi**

B.Tech Electronics & Communication Engineering

MLR Institute of Technology
