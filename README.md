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
# TABULATION
<img width="1600" height="1037" alt="image" src="https://github.com/user-attachments/assets/95663dcc-a3c2-404f-a258-ef6a0c056907" />


# CALCULATION
<img width="1600" height="1198" alt="image" src="https://github.com/user-attachments/assets/ebcf2516-4cc2-45a3-9a0e-e761fef3a157" />


# MODEL GRAPH
<img width="1600" height="1485" alt="image" src="https://github.com/user-attachments/assets/728164ab-5363-4558-8dad-9ed825efc615" />

# OUTPUT
<img width="1600" height="1493" alt="image" src="https://github.com/user-attachments/assets/7567ad88-fca7-4690-89df-33018899a8e5" />


# RESULT
<img width="1600" height="734" alt="image" src="https://github.com/user-attachments/assets/7d75c7ee-dc13-4556-9ddf-c66592ea8747" />

