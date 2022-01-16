Welcome to the FreeDSP_Catamaran_AB wiki!
![Stereo Image](https://github.com/freeDSP/FreeDSP_Catamaran_AB/blob/main/Photo/FreeDSP_CatamaranStackedImage.jpg)
# Overview
FreeDSP Catamaran A/B board is a DSP board that uses ADAU1701. A mono construction board enables to the improvement of the sound performance and programmable size of the DSP process.

# Design Concepts
This project will be sticking to the following concepts.
* Use the ADAU1701 for better quality sound creation. (Not the BEST)
* Get the best sound performance from the ADAU1701 embedded Codecs.
* Dual-mono construction stereo linked equipment design. (Less crosstalk)
* Against the GND level problems. (Especially for RCA-pin Cable users)
* Simple onboard design.
* A/B selectable boot feature for the easy tuning/modification trial.
* Single-Wall power supply 
* Use the SMD parts basically, but use through-hole caps for the audio path.
* Unti-pops
* 10cm x 10cm PCB

# Features
* 1in4out RCA jacks on each PCB (2 boards requires for stereo use)
* High-Performance Differential monaural ADAU1701 ADC circuit
* GND lift-able Differential RCA-pin Input circuit
* GND lift-able Diffrential RCA-pin Ouput circui
* A/B Selectable Dual boot EEPROMs
* A/B Program Select switch
* Common-mode Choke filtered Power Supply Input
* 0805(2.0mm x 1.25mm) SMD Resistors & Capacitors
* Through-Hole Ele-Caps on the Audio Path
* Unity Gain Analog Audio Input and Output (2V RMS)
* Absolute Phase transparent. (No need to invert Output Phase)
* Power-ON/OFF/Reboot Anti-Pop Audio Mute
* Buffered TDM Interlink I/O Header (with Enable control)
* Rotary Pots x4 for AUXADC
* Mains Power Switch
* Reset(Reboot) Push Switch
* MP0/MP7 controlled LED Indicators
* LED Power Indicator
* Connectors for Optional XLR output driver board.

# Technical Design Topics
