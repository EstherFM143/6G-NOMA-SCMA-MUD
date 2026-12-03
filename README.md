# Non-Orthogonal Multiple Access for Machine-Type Communications Towards 6G

**Bachelor's Thesis | University of Oulu | April 2026**

## Project Overview

This project investigates Non-Orthogonal Multiple Access (NOMA) techniques for enabling massive Machine-Type Communications (mMTC) in future 6G wireless networks, with a focus on Sparse Code Multiple Access (SCMA), grant-free transmission and deep learning-based multi-user detection (MUD).

## Technical Implementation

### 1. SCMA Performance Analysis - MATLAB

- Monte Carlo simulations of six users sharing four orthogonal resources, achieving a 150% overloading ratio.
- Sparse codebook-based encoding and Message Passing Algorithm (MPA) decoding.
- Rayleigh fading channel modelling with Additive White Gaussian Noise (AWGN).
- Bit Error Rate (BER) versus Eb/N0 performance evaluation.

### 2. Deep Learning-Based Multi-User Detection - Python

- Active device detection in grant-free uplink SCMA systems using the EDA-Net deep neural network.
- Performance evaluation using measured indoor factory channel data.
- Overloaded system configuration of 90 devices sharing 60 resources.
- Evaluation of accuracy, precision, recall and AUC for varying device activity levels.

## Key Results

- Similar BER performance across all six SCMA users at 150% overloading.
- Binary classification accuracy above 99.8% across the evaluated device activity scenarios.
- Active device detection recall ranging from 98.67% to 99.79%.

## Technologies and Technical Skills

MATLAB · Python · TensorFlow · Keras · Digital Communications · Wireless Channel Modelling · Signal Processing · Deep Learning · 6G Wireless Systems

## Thesis Publication

[Read the full Bachelor's Thesis - University of Oulu](https://urn.fi/URN:NBN:fi:oulu-202604132578)

## References and Acknowledgements

- **SCMA simulation:** Adapted from the original MATLAB implementation by Vyacheslav P. Klimentyev - [klimentyev/scma](https://github.com/klimentyev/scma).
- **Deep learning implementation:** Based on the EDA-Net framework and measurement dataset provided by Dr. Thushan Sivalingam - [Indoor Factory Multi-User Detection](https://github.com/thushanshiva/indoor-factory-mud).

Special thanks to my thesis supervisors, Dr. Thushan Sivalingam, Dr. Nurul Huda Mahmood and Prof. Nandana Rajatheva, for their guidance throughout this research.
