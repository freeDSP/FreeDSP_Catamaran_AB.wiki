# Welcome to the FreeDSP_Catamaran_AB wiki!
![Stereo Image](https://github.com/freeDSP/FreeDSP_Catamaran_AB/blob/main/Photo/FreeDSP_CatamaranStackedImage.jpg)
# Overview
FreeDSP Catamaran A/B board is a DSP board that uses ADAU1701. A mono construction board enables high cross-talk performance, drastically improves the ADC's sound performance, 3dB SNR improvement, and increases the programmable size of the DSP process.

Ordinary ADAU1701 Embedded ADC-DAC Overall Distortion:
![Single End Ordinary ADAU1701 ADC](https://github.com/freeDSP/FreeDSP_Catamaran_AB/blob/main/Photo/0v21_SIngleEnd-ADC_THD.png)

FreeDSP Catamaran A/B Differential ADC-DAC Overall Distortion:
![FreeDSP Catamaran A/B ADC to DAC DIstortion](https://github.com/freeDSP/FreeDSP_Catamaran_AB/blob/main/Photo/0v21_Differential-ADC_THD.png) 

# Design Concepts
This project will be sticking to the following concepts.
* Use the ADAU1701 embedded codecs.
* Get the best sound performance from the ADAU1701 embedded Codecs.
* Dual-mono construction, stereo-linked equipment design. (Minimum crosstalk)
* Against GND level problems. (Especially for Unbalanced RCA-pin Cable users)
* Simple onboard design.
* A/B selectable boot feature for easy firmware tuning/modification trial.
* Single-Wall Power supply (DC12V)
* Use SMD parts basically, but use through-hole caps for the audio path.
* Anti-pop circuitry
* 10cm x 10cm size PCB

# Features
* 1in4out RCA jacks on each PCB (2 boards required for stereo use)
* High-Performance Differential monaural input ADAU1701 ADC circuit
* GND liftable Differential RCA-pin Input circuit (Tie to GND Jumper-land is provided)
* GND liftable Differential RCA-pin Output circuit (Tie to GND Jumper-lands are provided)
* A/B Selectable Dual boot EEPROMs
* A/B Program Select toggle switch
* Common-mode choke-filtered power supply input
* 0805(2.0mm x 1.25mm) SMD Resistors & Capacitors
* Through-Hole Ele-Caps on the critical Audio Path
* Unity Gain Analog Audio Input and Output (2V RMS)
* Absolute Phase transparent. (No need to invert Output Phase)
* Power-ON/OFF/Reboot Anti-Pop Audio Mute
* Buffered TDM Interlink I/O Header (with Enable control)
* Rotary Pots x4 for AUXADC
* Mains Power Switch
* Reset(Reboot) Push Switch
* MP1/MP7 controlled LED Indicators
* LED Power Indicator
* JST EH type Header Connectors for Optional XLR output driver board.

# Technical Design Topics
The audio input circuit uses OPA1632 for high-quality fully-balanced differential input and ADC driver. Two ADCs are driven with inverted signals to eliminate their non-linear characteristics. As a result of this, odd-order harmonics were reduced drastically. Additionally, it decreases the noise floor by 3dB. Subtracting two ADCs data in the digital domain accumulates the differential ADC performances.
The output stage has GND shiftable (within the power supply voltage) circuitry called "Differential RCA Outputs". This supports using multiple power amplifiers, which have some different GND levels each. An optional balanced output board design is provided for XLR-input-provided amplifier users.

### [The Interlink Cable](https://github.com/freeDSP/FreeDSP_Catamaran_AB/wiki/The-Interlink-Cable) 

A TDM-Interlink enables transmitting and receiving 8-Channel data between the boards. So you can feed audio data, POT position, DSP parameter, or GPIO status information to another board.
Dual-mono construction enables higher stereo separation and double-sized DSP processing steps. So you can use 192kHz or 96KHz fs settings easily.

Here is 4-way Crossover Channel Divider Frequency Reponse  
<img width="975" height="641" alt="FreqResp4wayCD" src="https://github.com/user-attachments/assets/b085b997-9d6b-4b87-97ab-d7e765fc30e3" />

(https://github.com/user-attachments/assets/c252307d-bf0e-45bb-9b08-65547e0b6432)

I hope you can enjoy high-quality embedded audio codecs on ADAU1701 as well.

CyberPit
