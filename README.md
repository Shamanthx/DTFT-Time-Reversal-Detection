# DTFT-Time-Reversal-Detection
MATLAB simulation and analysis of time reversal using DTFT.

# Can Time Reversal Be Detected from the DTFT?

## Project Overview
This project investigates how time reversal affects the
Discrete-Time Fourier Transform (DTFT) of real-valued
discrete-time signals.

## Objectives
- Study the time-reversal property of DTFT.
- Compare original and reversed sequences.
- Analyse magnitude and phase spectra.
- Verify theoretical properties using MATLAB.

## MATLAB Implementation
The MATLAB program:
1. Generates a discrete-time signal.
2. Produces its time-reversed version.
3. Calculates both DTFTs.
4. Plots magnitude and phase spectra.
5. Compares the magnitude spectra.

## Theoretical Property

x[-n] <-> X(e^(-jω))

For a real-valued sequence:

X(e^(-jω)) = X*(e^(jω))

Therefore, the magnitude spectrum remains unchanged,
while the phase spectrum is reversed modulo 2π.

## Project Team
- Noothan R S
- Sakshith Poojary
- Shamanth R Bhat
- Thushar Baithadka

## Tools Used
- MATLAB
- GitHub
