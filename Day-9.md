# Day 9 Activities

## Day 9 – Synthetic Sensor Data + Data Processing + Simple ANN + Audio Dataset Collection (In Progress)

## 1) Synthetic Sensor Data Generation (MQTT Practice Dataset)

### What was completed in today's class?
In the morning session, I generated a synthetic temperature/humidity dataset for MQTT pipeline practice. The goal was to simulate realistic IoT sensor streams that contain noise, outliers, and missing gaps. This dataset can be used to practice visualization and preprocessing steps before applying MQTT streaming.

### 1-1) Generate raw synthetic dataset
I executed the script `generate_synthetic_data_mqtt.py` to generate time-series sensor data with multiple locations (e.g., Lab / Outdoor / Server Room). The generated dataset includes `Timestamp`, `Location`, `Temperature`, and `Humidity` columns.

Command:
```bash
C:\Users\LG\PycharmProjects\PythonProject\embai\.venv\Scripts\python.exe C:\Users\LG\PycharmProjects\PythonProject\embai\generate_synthetic_data_mqtt.py
```
### 1-2) Output files

The script produced the following outputs:
- `synthetic_sensor_data.csv` (generated dataset)
- `synthetic_data_visualization.png` (raw visualization)

Console output confirmed successful generation:
- Dataset successfully saved to: `synthetic_sensor_data.csv`
- Visualization saved to: `synthetic_data_visualization.png`

### 1-3) Dataset preview (first 5 rows)

| Timestamp | Location | Temperature | Humidity |
|---|---|---:|---:|
| 2024-01-01 00:00:00 | Lab_A | 20.800215 | 60.202007 |
| 2024-01-01 00:15:00 | Outdoor_Unit | 21.478035 | 56.527924 |
| 2024-01-01 00:30:00 | Server_Room | 21.633506 | 59.144576 |
| 2024-01-01 00:45:00 | Lab_A | 21.107381 | 55.546652 |
| 2024-01-01 01:00:00 | Server_Room | 22.005587 | 55.589890 |

### 1-4) Result (raw visualization)

From the raw visualization image (`synthetic_data_visualization.png`), I confirmed realistic artifacts such as **temperature spikes (outliers)**, **abnormal humidity drops**, and **missing segments (gaps)**. These issues were intentionally included to simulate real-world sensor noise and data loss.

## 2) Data Processing (Cleaning + Encoding + Scaling Comparison)

### What was completed in today's class?
After generating the raw dataset, I performed preprocessing to make the data model-ready. This included cleaning outliers, filling missing values, converting categorical features into numeric form (one-hot encoding), and comparing scaling methods (Normalization vs Standardization).

### 2-1) Run preprocessing script
I executed `data_processing_comparison.py` to process the raw dataset and produce cleaned + scaled outputs.

Command:
```bash
C:\Users\LG\PycharmProjects\PythonProject\embai\.venv\Scripts\python.exe C:\Users\LG\PycharmProjects\PythonProject\embai\data_processing_comparison.py
```

### 2-2) Output files

The script produced:
- `processed_sensor_data.csv` (processed dataset)
- `data_processing_comparison.png` (visual comparison)

Console output confirmed:
- Processed data saved to: `processed_sensor_data.csv`
- Visualization saved to: `data_processing_comparison.png`

### 2-3) Processed dataset preview (first 5 rows)

After processing, the `Location` column was transformed into dummy variables (one-hot encoding).

| Timestamp | Temperature | ... | Loc_Outdoor_Unit | Loc_Server_Room |
|---|---:|---|---|---|
| 2024-01-01 00:00:00 | 20.800215 | ... | False | False |
| 2024-01-01 00:15:00 | 21.478035 | ... | True | False |
| 2024-01-01 00:30:00 | 21.633506 | ... | False | True |
| 2024-01-01 00:45:00 | 21.107381 | ... | False | False |
| 2024-01-01 01:00:00 | 22.005587 | ... | False | True |

### 2-4) Result (comparison visualization)

From the comparison figure (`data_processing_comparison.png`), I observed that raw outliers and abnormal values were reduced after preprocessing. I also compared scaling methods:

- **Normalization [0–1]**: values are mapped into a fixed range  
- **Standardization (Z-score)**: values are centered at mean=0 with std=1  

This confirmed that scaling significantly changes how the same sensor signals appear and behave during modeling.

---

## 3) Simple ANN (MLP) Architecture Review (10 → 64 → 32 → 1)

### What was completed in today's class?

I reviewed a simple ANN (MLP) architecture consisting of 3 Dense layers and verified parameter counts and kernel/bias shapes. This helped understand how fully-connected networks are structured for classification tasks.

### 3-1) Model structure

The network architecture is:
- Input: 10 features
- Dense(64)
- Dense(32)
- Dense(1)

### 3-2) Kernel/bias shapes and parameter count

For each layer:
- **Dense(64)**: kernel (10×64), bias (64) → params = 10×64 + 64 = 704  
- **Dense(32)**: kernel (64×32), bias (32) → params = 64×32 + 32 = 2080  
- **Dense(1)**: kernel (32×1), bias (1) → params = 32×1 + 1 = 33  

✅ **Total parameters = 704 + 2080 + 33 = 2817**

---

## 4) Audio Dataset Collection (USB Mic on Raspberry Pi) – In Progress

### What was completed (Afternoon session)?

In the afternoon session, we began building an audio classification pipeline. We set up a USB microphone on Raspberry Pi Zero 2 W and started collecting class-wise audio clips (WAV) such as clap/knock. Our team finished at the dataset collection stage, but training and inference were not completed.

### 4-1) USB microphone setup (Raspberry Pi / ALSA)

To use a USB microphone, ALSA must be configured for capture input.

Device detection:
```bash
lsusb
arecord -l
```

ALSA configuration:
```bash
nano ~/.asoundrc
```
Set the correct hw:X,Y based on the detected card/device. 

Adjust capture volume:
```
alsamixer
```
- Press F6 → select USB Audio Device
- Press F4 → Capture view
- Increase volume (80–90%) and unmute if needed

Quick recording test:
```
arecord -D pcm.mic -d 5 -f cd test.wav
``` 

### 4-2) Dataset collection status (Our team)
✅ We collected short WAV clips by class (dataset building).  
❗ CNN training / evaluation (confusion matrix) / model export (`.h5`/`.tflite`) / Raspberry Pi inference will be done in the next session.

### 4-3) Pipeline overview
The target end-to-end pipeline is:  
**RPI (Record WAV dataset) → PC (Train CNN + Evaluate) → Export model (`.h5`/`.tflite`) → RPI (Inference script)**

Screenshot placeholders (to be added later):
- (Whiteboard photo)
- (RPI terminal output / dataset folder screenshot)
