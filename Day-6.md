# Day 6 Activities

# HandsOn Day 6 – IMU Smooth Data Classification (M5Stack Core2)

## 1. Objective
The goal of this hands-on task is to collect **smoothed IMU sensor data** from M5Stack Core2 using the Arduino code provided in the repository and evaluate multiple classification algorithms on the collected dataset.

Repository reference: http://github.com/venki666/embai

---

## 2. Data Collection (IMU Smooth Logging)

### 2.1 Sensor Signals
The IMU system outputs **9 smoothed signals** per timestamp:
- Accelerometer (smooth): ax, ay, az
- Gyroscope (smooth): gx, gy, gz
- Orientation (Madgwick filter): roll, pitch, yaw

Each CSV file contains the following format:

timestamp, ax_smooth, ay_smooth, az_smooth, gx_smooth, gy_smooth, gz_smooth, roll, pitch, yaw

---

### 2.2 Recording Method
We recorded smooth IMU data using the Arduino sketch:

**IMU_SD_ST_AGEQ.ino**

To create a dataset for classification:
1. The M5Stack Core2 was connected and used to record motion data.
2. Each action was recorded for ~30 seconds.
3. The stored file name was changed for each action (m0–m4) to ensure each class was saved separately.
4. CSV files were extracted from the SD card and moved to the Python workspace.

---

## 3. Action Classes (5 motions)
We collected **5 slow-moving actions** that can be useful for activity classification.

| Class Label | Action Description |
|-----------|---------------------|
| m0 (static) | Up-down motion (moderate first 15s, fast last 15s) |
| m1 (shortdmbl) | Left-right shaking with small angle |
| m2 (longdmbl) | Left-right shaking (moderate first 15s, fast last 15s) |
| m3 (underdmbl) | Slow rotation |
| m4 (rotationdmbl) | Drinking water action |

Each action was stored in separate files:
- imu_smooth_m0.csv
- imu_smooth_m1.csv
- imu_smooth_m2.csv
- imu_smooth_m3.csv
- imu_smooth_m4.csv

---

## 4. Feature Extraction (Windowing)
To transform time-series signals into machine learning input vectors, we used window-based features:

- Sampling rate: 100 Hz
- Window size: 100 samples (1 second)
- Stride: 50 samples (0.5 second overlap)

Each window produces **45 features**:
- 9 channels × 5 statistics per channel  
(mean, std, min, max, mean-square energy)

Total extracted windows:
- Total windows: 296
- Feature dimension: 45
- Windows per class: approximately balanced (~59–60 each)

Dataset split:
- Train: 60%
- Validation: 20%
- Test: 20%

---

## 5. Classification Algorithms Tested
We evaluated classification accuracy for the following classifiers:

1. Decision Tree
2. Random Forest
3. SVM (RBF kernel)
4. MLP Neural Network
5. MLP-BP Neural Network (backpropagation version)

---

## 6. Results Summary (Test Set Performance)

| Model | Accuracy | Precision | Recall | F1-score |
|------|----------|-----------|--------|----------|
| Decision Tree | 0.80 | 0.70 | 0.80 | 0.733 |
| Random Forest | 1.00 | 1.00 | 1.00 | 1.00 |
| SVM (RBF) | 1.00 | 1.00 | 1.00 | 1.00 |
| MLP NN | 1.00 | 1.00 | 1.00 | 1.00 |
| MLP-BP NN | 1.00 | 1.00 | 1.00 | 1.00 |

---

## 7. Discussion / Comments on Performance

### 7.1 Decision Tree (DT) – Accuracy = 0.80
Decision Tree uses a single tree structure with hard thresholds.  
Although it performed reasonably well, it showed misclassification between some classes.

From the confusion matrix:
- One class ("static") was incorrectly classified as "longdmbl" multiple times.

This indicates that some motion patterns overlap in feature space, and DT is sensitive to such overlap because it relies on a limited number of splits.

---

### 7.2 Random Forest (RF) – Accuracy = 1.00
Random Forest achieved perfect classification performance.  
This is expected because RF is an ensemble of multiple decision trees, which reduces overfitting and increases robustness.

RF also produced feature importance plots showing that yaw/pitch-related features were highly informative for separating classes.

---

### 7.3 SVM (RBF) – Accuracy = 1.00
SVM performed perfectly due to strong nonlinear separation ability in a high-dimensional feature space.
The PCA decision region plot shows clearly separable clusters for the 5 actions.

---

### 7.4 MLP NN and MLP-BP NN – Accuracy = 1.00
Both neural network models achieved 100% accuracy and near-zero log loss.  
The learning curves show that training and validation losses decrease steadily, indicating stable convergence.

Neural networks can model complex nonlinear boundaries, so they easily separated the collected actions.

---

### 7.5 Overall Interpretation
- DT performed slightly worse due to limited model complexity.
- RF, SVM, and MLP models achieved perfect results because the extracted features separate the actions strongly.
- The dataset is relatively small, and the action patterns may be highly distinct, enabling overfitting for complex models.

In real-world conditions, performance may drop due to:
- varying execution speed of actions
- different body positions
- noise and irregular motion patterns
- different users performing actions

Therefore, DT provides a weaker baseline, while RF/SVM/MLP provide stronger classification capability.

---

## 8. Conclusion
We successfully collected smoothed IMU sensor data for 5 different actions using M5Stack Core2 and evaluated multiple classification methods.

The best-performing models were:
- Random Forest
- SVM (RBF)
- MLP NN
- MLP-BP NN

Decision Tree showed lower performance due to confusion between similar actions, but it remains a useful interpretable baseline model.

This completes the required evaluation for HandsOn Day 6.
