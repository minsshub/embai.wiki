# Day 8 Activities

## Day 8 - Microphone (Audio Recording & Signal Analysis)

## Microphone
### 1) Explain audio signals
Today we studied how microphone audio signals can be represented and analyzed.
Audio signals can be viewed in different domains:
- **Time domain**: waveform (amplitude changes over time)
- **Frequency domain**: FFT (frequency components)
- **Time–frequency domain**: Spectrogram (frequency changes over time)

---

### 2) FFT, Spectrogram, MFCC
We learned and practiced three major audio analysis methods:

- **FFT (Fast Fourier Transform)**  
  Converts raw audio from time domain into frequency domain  
  → helps identify dominant frequency components in the recorded audio.

- **Spectrogram**  
  Shows frequency energy distribution over time  
  → useful to observe changing sound patterns (speech/noise/etc.).

- **MFCC (Mel-Frequency Cepstral Coefficients)**  
  Extracts compact speech-related features  
  → widely used in speech recognition / audio ML classification.

---

### 3) Analysis of audio signals recorded using Spectrogram and MFCC spectrogram
We recorded real audio and analyzed it using spectrogram and MFCC visualization tools.

---

## Hands-on Session (Microphone)

### 1) Test microphone devices
We tested microphone input from two devices:
- **M5Core2 microphone**
- **RPI Zero W2 microphone**

---

### 2) Record the audio
Audio was recorded using **M5Core2** and saved as a `.wav` file.
- Arduino sketch used: `MIC_SD_serialtrigger.ino`
- Sample rate: `16000 Hz`
- Output file example: `rec_167919.wav`

---

### 3) Analyze the audio file (Spectrogram & MFCC coefficients)
The recorded `.wav` file was transferred to PC and analyzed using Python scripts:

- `spectrogram_display.py` → waveform + spectrogram visualization  
- `mfcc_display.py` → MFCC spectrogram (13 coefficients) visualization  
- `myfilter.py` → lowpass/highpass/bandpass filtering + spectrogram 확인  

---

## Results (Example Output)
- Sample Rate (SR): **16000 Hz**
- Duration: **13.76 sec**
- Total Samples: **220160**
- Channel: **Mono**

---

## Visualizations (Python Output by Script)

### 1) `spectrogram_display.py`
This script visualizes the recorded audio in:
- **Waveform (Time Domain)**
- **Spectrogram (Time–Frequency Domain)**

![Waveform+Spectrogram](./images/plot_2026-01-15%2010-59-34_3.png)

---

### 2) `myfilter.py`
This script applies audio filters (lowpass / highpass / bandpass) and analyzes the filtered signal.
It produces:
- **FFT (Frequency Domain)**
- **Spectrogram after filtering**

![FFT](./images/plot_2026-01-15%2010-59-34_1.png)

![Spectrogram](./images/plot_2026-01-15%2010-59-34_2.png)

---

### 3) `mfcc_display.py`
This script extracts audio features used in speech/audio ML:
- **MFCC Spectrogram (13 coefficients)**

![MFCC](./images/plot_2026-01-15%2010-59-34_0.png)