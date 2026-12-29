# EXPT-2-DSB-SC-AM-MODULATOR-AND-DEMODULATOR-
Simulation of DSB-SC AM modulator and demodulator using SCILAB. This experiment demonstrates the generation of a Double Sideband Suppressed Carrier signal and recovery of the original message signal using coherent detection. Includes signal generation, modulation, demodulation and waveform analysis.
# AIM: 
DSB-SC-AM MODULATOR AND DEMODULATOR 
To write a program to perform DSBSC modulation and demodulation using 
SCI LAB and study its spectral characteristics 
# EQUIPMENTS REQUIRED 
 Computer with i3 Processor 
 SCI LAB  
Note: Keep all the switch faults in off position 
# Algorithm: 
1. Define Parameters: 
 Fs: Sampling frequency. 
 T: Duration of the signal. 
 Fc: Carrier frequency. 
 Fm: Frequency of the message signal. 
 Amplitude: Maximum amplitude of the message signal. 
2. Generate Signals: 
 Message Signal: A sinusoidal signal that will be modulated. 
 Carrier Signal: A high-frequency sinusoidal signal used for modulation. 
3. DSBSC Modulation: 
 Modulated Signal: Multiply the message signal by the carrier signal to 
produce the DSBSC signal. 
4. DSBSC Demodulation: 
 Multiplication: Multiply the modulated signal by the carrier signal to get the 
product of the message signal with itself (i.e., the original message signal plus 
high-frequency components). 
 Low-pass Filtering: Apply a Butterworth low-pass filter to remove the high
frequency components and recover the original message signal. 
5. Visualization: 
Plot the message signal, carrier signal, DSBSC modulated signal, and the recovered signal 
after demodulation. 
# Procedure 
 Refer Algorithms and write code for the experiment. 
 Open SCILAB in System 
 Type your code in New Editor 
 Save the file 
 Execute the code 
 If any Error, correct it in code and execute again 
 Verify the generated waveform using Tabulation and Model Waveform 
# CODE
```
clc
clear
close;

Em=15;
Fm=400;
Ec=30;
Fc=4000;
Fs=40000;

t=0:1/Fs:3/Fm;

am=Em*sin(2*%pi*Fm*t);
subplot(3,1,1);
plot(t,am);
title("Message signal");

c=Ec*sin(2*%pi*Fc*t);
subplot(3,1,2);
plot(t,c);
title("Carrier signal");

dsb=am .*c;
subplot(3,1,3);
plot(t,dsb);
title("DSB-SC signal");
```
# TABULATION
<img width="1598" height="716" alt="image" src="https://github.com/user-attachments/assets/4deb9bfb-1523-4e6b-ac4a-efc199897156" />


# CALCULATION
<img width="1285" height="1550" alt="image" src="https://github.com/user-attachments/assets/28309894-61dd-4672-8dd1-674a63672589" />
<img width="966" height="1600" alt="image" src="https://github.com/user-attachments/assets/bb3cf6ad-964f-4ee9-b556-7186c360b2d6" />


# MODEL GRAPH
<img width="609" height="579" alt="image" src="https://github.com/user-attachments/assets/2b7e9c4f-6a51-4386-b71b-5b224192af63" />

# RESULT
Thus, the double sideband suppressed carrier (DSB-SC) signal was successfully generated using SCILAB. 
