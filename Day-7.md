# Day 7 – Sensor Interface Hands-on (BMI160 IMU + INMP441 Audio) on RPI Zero W2

## 1. Objective
This hands-on session focused on exploring sensor interfaces on **Raspberry Pi Zero W2** using the official Day7 GitHub codes.
We performed end-to-end data collection and analysis for:
- **BMI160 IMU** (motion sensing + sensor fusion)
- **INMP441 microphone** (audio recording + signal visualization for KWS preprocessing)

**Reference code (GitHub):**
- BMI160: https://github.com/venki666/embai/tree/main/Day7/BMI160
- INMP441: https://github.com/venki666/embai/tree/main/Day7/INMP441

---

## 2. Environment
- Board: Raspberry Pi Zero W2
- Tools: PuTTY (SSH), FileZilla (file transfer)
- Python environments:
  - `imu_env` for BMI160
  - `audio_proj` for INMP441

---

# Part A. IMU – BMI160

## A-1. Goal
Interface the BMI160 IMU with RPI Zero W2, record real motion data, and perform sensor fusion analysis (same analysis style as Day5).

## A-2. Procedure
### (1) Verify sensor connection (I2C)
```bash
sudo i2cdetect -y 1 
```
## (2) Run data collection script
```cd ~/imu_logs
python bmi160_screen_fusion.py
```

### Recording control
- Press `Enter` → start recording  
- Press `Enter` again → stop recording  
- Type `q` → exit  

### (3) Run analysis script
```bash
python analyze_bmi160.py ~/imu_logs/bmi160_fusion_20260114_151056.csv
```
## A-3. Results
The fusion analysis generated the following plots:
- Acceleration magnitude & gravity reference
- Gyroscope magnitude
- Euler angles (Roll / Pitch / Yaw)
- Quaternion values
- Motion distribution (stationary / slow / fast)

 **BMI160 Sensor Fusion Analysis Output**
![BMI160 Analysis](https://github.com/minsshub/embai/blob/main/Day7/BMI160%20Analysis.png?raw=true)

## A-4. Discussion
The sensor fusion output successfully converted raw IMU signals into stable orientation features (**Euler angles, quaternions**).  
This confirmed that the BMI160 interface worked correctly on Raspberry Pi Zero W2 and that **Day5-style analysis could be reproduced** on the new hardware platform.

# Part B. Audio – INMP441 Microphone

## B-1. Goal
Enable I2S microphone input on RPI Zero W2, record audio samples, and visualize them for **KWS preprocessing**.


## B-2. Procedure

### (1) Enable I2S interface
Edited `/boot/firmware/config.txt` to enable I2S and microphone overlay:

```txt
dtparam=i2s=on
dtparam=audio=off
dtoverlay=googlevoicehat-soundcard
```
### (2) Record audio samples
```bash
python record.py
```

### (3) Analyze & visualize audio
```bash
python analyze_audio.py rec_key_1768431585_lp.wav
python visualize_audio.py rec_key_1768431585_lp.wav
```
## B-3. Results
The script produced key preprocessing visualizations:
- Waveform (time domain)
- FFT spectrum (frequency domain)
- Spectrogram (time-frequency)

✅ **Audio Analysis Output**
![INMP441 Analysis](https://github.com/minsshub/embai/blob/main/Day7/INMP441%20Analysis.png?raw=true)

## B-4. Discussion
Audio recording on Raspberry Pi Zero W2 worked successfully through the **I2S interface**.  
Waveform/FFT/Spectrogram visualization confirmed valid microphone data acquisition and provided a basic preprocessing pipeline for **Keyword Spotting (KWS)** tasks.


# 3. Summary
- **BMI160 IMU**: Successfully recorded IMU data and reproduced Day5-style fusion analysis plots (Euler/quaternion + motion distribution).
- **INMP441 Audio**: Successfully recorded `.wav` audio data and generated waveform/FFT/spectrogram for KWS preprocessing.


# 4. Notes
Since Raspberry Pi does not always support GUI display through SSH:
- plots were saved as image files (`.png`), or  
- alternatively can be displayed using **X11 forwarding**.
