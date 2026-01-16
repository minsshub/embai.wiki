# Day 8 Activities

## Day 8 - Microphone (Audio Recording & Signal Analysis) + MQTT Sensor Streaming

# 1) Microphone (Audio Recording & Signal Analysis)

## What was completed in today's class?
Today's session focused on microphone audio processing:
- Understanding audio signals
- FFT / Spectrogram / MFCC concepts
- Recording audio using M5Core2 microphone
- Visualizing recorded audio using Python scripts

---

## 1-1. Explain audio signals
Audio signals can be analyzed in different domains:
- **Time domain**: waveform (amplitude changes over time)
- **Frequency domain**: FFT (frequency component distribution)
- **Time–frequency domain**: Spectrogram (frequency energy changes over time)

---

## 1-2. FFT, Spectrogram, MFCC
We practiced three major audio analysis techniques:

- **FFT (Fast Fourier Transform)**  
  Converts time-domain audio → frequency-domain representation  
  → useful for detecting dominant frequency components.

- **Spectrogram**  
  Shows frequency intensity over time  
  → helps to observe sound patterns such as speech/noise.

- **MFCC (Mel-Frequency Cepstral Coefficients)**  
  Extracts compact audio features (speech-oriented)  
  → widely used in speech recognition and audio ML models.

---

## 1-3. Hands-on Session (Microphone)

### (1) Record the audio using M5Core2
- Arduino sketch: `MIC_SD_serialtrigger.ino`
- Sample rate: `16000 Hz` (standard voice sampling rate)
- Output audio file: `rec_167919.wav` (saved on SD card)

### (2) Analyze recorded audio in Python
Recorded `.wav` file was transferred to PC and analyzed using:

- `spectrogram_display.py`  
  → waveform (time domain) + spectrogram (time-frequency)

- `myfilter.py`  
  → apply filters (lowpass/highpass/bandpass)  
  → show FFT + spectrogram after filtering

- `mfcc_display.py`  
  → extract and visualize MFCC spectrogram (13 coefficients)

---

## 1-4. Results (Example Output)
Audio file characteristics:
- Sample Rate (SR): **16000 Hz**
- Duration: **13.76 sec**
- Total Samples: **220160**
- Channel: **Mono**

---

## 1-5. Python Outputs (by Script)

### A) `spectrogram_display.py`
Waveform + Spectrogram output:

![Waveform+Spectrogram](https://raw.githubusercontent.com/minsshub/embai/main/Day8/images/plot_2026-01-15%2010-59-34_3.png)

---

### B) `myfilter.py`
FFT + Spectrogram output (after filtering):

![FFT](https://raw.githubusercontent.com/minsshub/embai/main/Day8/images/plot_2026-01-15%2010-59-34_1.png)

![Spectrogram](https://raw.githubusercontent.com/minsshub/embai/main/Day8/images/plot_2026-01-15%2010-59-34_2.png)

---

### C) `mfcc_display.py`
MFCC Spectrogram output:

![MFCC](https://raw.githubusercontent.com/minsshub/embai/main/Day8/images/plot_2026-01-15%2010-59-34_0.png)

---

# 2) MQTT Streaming Lab (Temperature & Humidity Data Pipeline)

## What was completed (Afternoon session)?
In the afternoon hands-on session, we built an IoT data streaming pipeline using MQTT:
- Read temperature/humidity from **AHT20 sensor**
- Publish sensor data from **M5Core2 → MQTT Broker (Raspberry Pi Zero W2)**
- Verify data reception through MQTT subscriber output

This is an end-to-end data pipeline:
**M5Core2 → Wi-Fi → MQTT Broker (RPi Zero W2) → Subscriber output**.

---

## 2-1. MQTT Publisher on M5Core2
We used Arduino sketch `M5Core2_AHT20_MQTT.ino` to:
1. Connect to Wi-Fi
2. Connect to MQTT broker (RPi)
3. Read AHT20 sensor values (Temp/Humidity)
4. Publish JSON payload to MQTT topic `lab/temphum`

Example JSON payload:
```json
{"loc":"team1", "temp":"22.75", "hum":"26.33"}
```

# 2-2) Key configuration
To send data to the instructor MQTT broker, key parameters were updated:

MQTT Broker IP (Instructor server)  
mqtt_server = "192.168.1.101";

Location tag  
location = "team1";

# 2-3) Verify MQTT data reception (Subscriber Output)
After publishing messages, we verified that the sensor data was received correctly:

Confirmed "loc": "team1" appeared in MQTT subscriber output  
Verified that temperature/humidity values were continuously delivered in JSON format  
Confirmed end-to-end transmission to the instructor server succeeded

📌 Evidence: subscriber console displayed multiple JSON messages including team1.

Screenshot Placeholder (To be added later)  
(Subscriber output screenshot will be added after re-testing)

# 2-4) Outcome
Successfully transmitted temperature/humidity sensor data using MQTT  
Confirmed end-to-end IoT streaming pipeline worked with instructor MQTT broker  
Verified multi-device identification using JSON payload with loc tag (team-based streaming)