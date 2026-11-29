# Engineering Project Overview: 3-Band Digital Audio Equalizer
## 1. Problem Definition 
_(Requirement R1)_
### Background & Motivation
Sound output across audio systems has its limitations. Some include The room acoustics, peripheral limitations, and even human hearing impairment.

### System Definition & Modeling Assumptions
The basic idea is to take some input _x(n)_, scale it by gains g<sub>B</sub>, g<sub>M</sub>, and g<sub>T</sub>, then produce some output y(n). 
- **Input Signal (x[n]):** Discrete-time audio signal sampled at Fs = 44.1 kHz, represented as a real-valued sample vector.
- **Output Signal (y[n]):** Digitally equalized audio reconstructed from gain-modified frequency bands.
- **System Assumptions:** The system is modeled as a discrete Linear Time-Invariant (LTI) parallel filter bank operating within the audible frequency spectrum (20 Hz to 20 kHz).

------

## 2. Project Objective 
_(Requirement R1)_

Design, simulate, and implement a software-based 3-band digital audio equalizer in MATLAB/Python to:
1. Decompose an input audio signal x[n] into three complementary frequency bands: **Bass (0-500 Hz)**, **Midrange (500-3000 Hz)**, and **Treble (>3000 Hz)** using 4th-order Butterworth IIR filters.
2. Apply independent user-defined gain multipliers (g<sub>B</sub>, g<sub>M</sub>, and g<sub>T</sub>) to adjust tonal balance.
3. Derive mathematical models for Z-domain transfer functions H(z), time-domain difference equations, and equivalent discrete state-space representations (A, B, C, D).
4. Quantitatively validate band separation, frequency magnitude response predictions, and signal reconstruction integrity using synthetic test signals and real audio recordings.

------

## 3. Mathematical Plan 
_(Requirement R2)_

### Filter Design & Transfer Functions
Each band is separated using 4th-order Butterworth Infinite Impulse Response (IIR) filters chosen for their maximally flat passband magnitude response (no ripple or audible coloration).

1. **Difference Equation (Time-Domain):**
   $$y[n] = \sum_{k=0}^{M} b_k x[n-k] - \sum_{k=1}^{N} a_k y[n-k]   (where M = N = 4)$$

2. **Transfer Function (Z-Domain):**
   $$H(z) = Y(z) / X(z) = (\sum_{k=0}^{4} b_k z^{-k}) / (1 + \sum_{k=1}^{4} a_k z^{-k})$$

3. **Reconstructed System Transfer Function:**
   $$H_EQ(z) = g_B * H_B(z) + g_M * H_M(z) + g_T * H_T(z)$$
   *Note:* When g_B = g_M = g_T = 1.0, H_EQ(z) is approximately 1 across the audible spectrum.

4. **State-Space Representation (Controllable Canonical Form):**
   x[n+1] = A x[n] + B u[n],   y[n] = C x[n] + D u[n]
   Where A is an N x N companion matrix constructed from denominator coefficients a_k, B = [1, 0, 0, 0]^T, and C, D vectors are computed from numerator coefficients b_k.

### ACTION ITEMS & STEPS FOR MATHEMATICAL PLAN

4th-order Infinite Impulse Response (IIR) discrete filter ($M = N = 4$), the general difference equation relating input audio samples $x[n]$ to output samples $y[n]$

$$y[n] = b_0 x[n] + b_1 x[n-1] + b_2 x[n-2] + b_3 x[n-3] + b_4 x[n-4] - a_1 y[n-1] - a_2 y[n-2] - a_3 y[n-3] - a_4 y[n-4]$$

Z-transform time shift property:

$$Z(x[n-k])=z^{-k}X(z)$$

So, applying this we get:

$$Y(z) = b_0 X(z) + b_1 z^{-1} X(z) + b_2 z^{-2} X(z) + b_3 z^{-3} X(z) + b_4 z^{-4} X(z) - a_1 z^{-1} Y(z) - a_2 z^{-2} Y(z) - a_3 z^{-3} Y(z) - a_4 z^{-4} Y(z)$$

We need:

$$H(z)=\frac{Y(z)}{X(z)}$$

So we have to move the terms to one side first:

$$Y(z) \left(1 + a_1 z^{-1} + a_2 z^{-2} + a_3 z^{-3} + a_4 z^{-4}\right) = X(z) \left(b_0 + b_1 z^{-1} + b_2 z^{-2} + b_3 z^{-3} + b_4 z^{-4}\right)$$

Now we divide to get:

$$H(z) = \frac{Y(z)}{X(z)} = \frac{b_0 + b_1 z^{-1} + b_2 z^{-2} + b_3 z^{-3} + b_4 z^{-4}}{1 + a_1 z^{-1} + a_2 z^{-2} + a_3 z^{-3} + a_4 z^{-4}} = \frac{\sum_{k=0}^{4} b_k z^{-k}}{1 + \sum_{k=1}^{4} a_k z^{-k}}$$

Now for the state-space matrix. This will convert our 4th order recursion equation into a system of 1st order linear equations.

$$\mathbf{x}[n+1] = \mathbf{A}\mathbf{x}[n] + \mathbf{B}u[n]$$

and

$$y[n] = \mathbf{C}\mathbf{x}[n] + D u[n]$$

The resulting companion matrix A is:

$$\mathbf{A} = \begin{bmatrix} 
-a_1 & -a_2 & -a_3 & -a_4 \\ 
1 & 0 & 0 & 0 \\  
0 & 1 & 0 & 0 \\  
0 & 0 & 1 & 0 \end{bmatrix},
\quad \mathbf{B} = \begin{bmatrix} 
1 \\  
0 \\  
0 \\  
0 \end{bmatrix}$$

------

## 4. Software Methods & Implementation Pipeline 
_(Requirement R3)_

First, I should explain why we would even want to test this like this. With music, there are so many different "moving parts" or more accurately, shifting frequencies. To **qualitatively** test this, we need real numbers and data rather than just listening for a change. This "controlled lab test" will help us properly see the change. 

### Processing Steps in MATLAB/Python
1. **Audio Ingestion & Pre-processing:**
   - Read audio file using `audioread('audio.wav')`.
   - Convert multi-channel/stereo audio to mono by averaging channels.
   - Scale input array to unit peak amplitude (max|x[n]| = 1.0).

2. **Filter Bank Execution:**
   - Design Bass LPF, Mid BPF, and Treble HPF coefficients using `butter(4, ...)`.
   - Apply filters to input vector x[n] using `filter(b, a, x)` to extract isolated signals x_B[n], x_M[n], and x_T[n].

3. **Gain Multiplication & Summation:**
   - Scale isolated signals: y_B[n] = g_B * x_B[n], y_M[n] = g_M * x_M[n], y_T[n] = g_T * x_T[n].
   - Reconstruct composite signal: y_raw[n] = y_B[n] + y_M[n] + y_T[n].

4. **Peak Re-normalization & Export:**
   - Normalize y_raw[n] if peak amplitude exceeds 1.0 to prevent digital clipping distortion.
   - Save output audio using `audiowrite('equalized_output.wav', y, Fs)`.

------

## 5. Theory vs. Software Validation Results 
_(Requirement R4)_

### Synthetic Test Signal Strategy
To evaluate theoretical performance independently of complex music signals, test the system using a **synthetic 3-tone signal** composed of three pure sines representing each band:
x_synth(t) = sin(2*pi*200*t) + sin(2*pi*1000*t) + sin(2*pi*5000*t)

### Quantitative Validation Tasks
1. **Magnitude Spectrum Analysis (FFT):** Compute Discrete Fourier Transform (`fft`) to verify that the Bass filter isolates 200 Hz, Mid filter isolates 1000 Hz, and Treble filter isolates 5000 Hz with minimal cross-contamination.
2. **RMS Amplitude Verification:** Calculate RMS values at each stage. Confirm that band RMS values scale exactly by gain factors g_B, g_M, g_T.
3. **Frequency Response Overlay:** Use MATLAB `freqz` to plot analytical magnitude response curves (|H(f)| in dB) and overlay simulated FFT spectral peaks.

### The MATLAB Code output:

=== STEP 1: COMPUTING FILTER COEFFICIENTS & STATE-SPACE MATRICES ===
Bass Filter Numerator Coefficients (b_B):
   1.0e-05 * 

    0.1469    0.5876    0.8814    0.5876    0.1469
    
Bass Filter Denominator Coefficients (a_B):

    1.0000   -3.8139    5.4587   -3.4749    0.8301

Bass State-Space Companion Matrix (A_B):

    3.8139   -5.4587    3.4749   -0.8301
    1.0000         0         0         0
         0    1.0000         0         0
         0         0    1.0000         0

=== STEP 2: GENERATING SYNTHETIC TEST SIGNAL ===

Notice: Re-normalization applied to prevent clipping (Factor = 0.9970)

=== STEP 3: QUANTITATIVE RMS VALIDATION TABLE ===

Processing Stage          | Gain     | RMS Amplitude  

---------------------------------------------------------

Original Signal (x)       | 1.0      | 0.4088         

Separated Bass (0-500Hz)  | 1.0      | 0.2354         

Separated Mid (500-3kHz)  | 1.0      | 0.2440         

Separated Treble (>3kHz)  | 1.0      | 0.2342         

Modified Bass             | 1.5      | 0.3532         

Modified Mid              | 1        | 0.2440         

Modified Treble           | 0.7      | 0.1640         

Final Equalized Output    | Re-norm  | 0.4318         

![3-Band Equalizer Performance Plots](3band\_eq\_matlab\_graphs.png)

------

## 6. Additional Engineering Investigation 
_(Requirement R5)_

### Case Study: High-Frequency Hearing Loss (Presbycusis) Compensation
- **Engineering Application:** Age-related presbycusis causes high-frequency attenuation (~30 dB loss at 2 kHz, 45-60 dB loss at 4-8 kHz), impairing speech clarity.
- **Experimental Configuration:** Configure asymmetric gain factors (g_B = 1.0, g_M = 1.3, g_T = 2.0) to boost midrange and high frequencies while keeping bass neutral.
- **Evaluation:** Process a speech recording, compare pre- and post-equalization FFT spectra, and evaluate energy enhancement above 2 kHz.

### The MATLAB Code output
Notice: Presbycusis output re-normalized (Scaling Factor = 0.7431)

=================== STEP 6 COMPARATIVE RMS VALIDATION TABLE ===================

Frequency Band / Stage       | Baseline RMS (1x) | Presbycusis RMS  | dB Change 

---------------------------------------------------------------------------------------

Bass Band (150 Hz Component) | 0.2399           | 0.2399           | 0.00       dB

Mid Band (1200 Hz Component) | 0.2527           | 0.3285           | +2.28 dB  

Treble Band (4500 Hz Component) | 0.2363           | 0.4725           | +6.02 dB  

---------------------------------------------------------------------------------------

Reconstructed Output Total   | 0.3888           | 0.4258           | Re-normalized

=======================================================================================

![3-Band Equalizer Comparison to Hearing Loss Compensation](3band\_eq\_matlab\_graphs2.png)

------

## 7. Discussion & Limitations 
_(Requirement R6)_
1. **IIR Phase Non-Linearity:** 4th-order Butterworth IIR filters introduce non-linear phase shifts around crossover boundary frequencies (500 Hz and 3000 Hz), causing slight phase dispersion compared to linear-phase FIR filters.
2. **Fixed Crossover Boundaries:** Fixed cutoff frequencies cannot adapt dynamically to varying musical genres or narrow noise interference.
3. **Offline vs. Real-Time Processing:** Current software processes file arrays in batch mode rather than real-time audio streams.
4. **Summation Clipping:** Boosting multiple frequency bands simultaneously increases peak signal voltage, requiring digital attenuation/re-normalization.

------

## 8. Links, Repository & References 
_(Requirements R7 & R8)_

### Repository Structure Placeholder
- **GitHub Repository:** [Insert GitHub Repo Link Here]
- **Contents:**
  - `README.md` (Project Overview & Report)
  - `code/equalizer_main.m` (MATLAB implementation)
  - `code/state_space_model.m` (State-space matrix derivations)
  - `data/sample_input.wav`, `data/equalized_output.wav` (Audio samples)

### References
1. Systems and Signals Final Project Guide v2, Course Project Specifications.
2. S. Thete, Y. Kaldate, and A. Zade, 'Design and Implementation of a 3-Band Digital Audio Equalizer Using MATLAB,' S.P.I.T. Research Paper.
3. DESC9115, '3-Band Tone Control / 7-Band Parametric Equalizer,' Digital Audio Systems Project Report, University of Sydney, 2020.
4. U. Zölzer, Digital Audio Effects (DAFX), 2nd ed. Chichester, UK: Wiley, 2011.
5. A. V. Oppenheim and R. W. Schafer, Discrete-Time Signal Processing, 3rd ed. Pearson, 2010.
