# 🧠 EEG-Based Brain Controlled Racing Game

A Brain-Computer Interface (BCI) system that uses Electroencephalography (EEG) signals and Machine Learning to detect user concentration levels from Beta brainwave activity (13–30 Hz) and control a racing game in real time through Arduino Uno integration.

---

## 🚀 Overview

This project demonstrates how EEG brain signals can be transformed into real-time game control commands. The system acquires EEG data, processes brainwave activity, extracts relevant features, and classifies the user's concentration level using Machine Learning.

Based on the predicted mental state, control commands are generated and transmitted through Arduino Uno, enabling hands-free interaction with a racing game.

---

## ✨ Key Features

- Real-time EEG signal acquisition
- Beta wave (13–30 Hz) analysis
- Concentration level detection using Machine Learning
- Brain-controlled racing game navigation
- Arduino Uno integration
- Real-time command generation
- Low-latency system response

---

## 🛠️ Technology Stack

### Software
- Python
- NumPy
- Pandas
- Scikit-learn
- Jupyter Notebook

### Hardware
- EEG Headset
- Arduino Uno

### Concepts
- Brain-Computer Interface (BCI)
- EEG Signal Processing
- Machine Learning
- Feature Extraction
- Real-Time Systems

---

## ⚙️ System Workflow

```text
EEG Headset
     ↓
Signal Acquisition
     ↓
Signal Preprocessing
     ↓
Feature Extraction
     ↓
Machine Learning Model
     ↓
Command Generation
     ↓
Arduino Uno
     ↓
Racing Game Control
```

---

## 📂 Project Structure

```text
BCI-main/
│
├── signal/
├── collect.py
├── jaw_clench.py
├── prediction.py
├── Prediction.ipynb
├── model.pkl
├── scaler.pkl
├── requirements.txt
└── README.md
```


---

## 📈 Applications

- Brain-Controlled Gaming
- Human-Computer Interaction
- Assistive Technology
- Neurofeedback Systems
- Smart Device Control
- Robotics and Automation

---

## 🔬 Results

- Successfully classified EEG concentration states.
- Achieved real-time command generation from brain activity.
- Controlled racing game actions using EEG-based inputs.
- Demonstrated seamless communication between Machine Learning model and Arduino Uno.

---

## 🔮 Future Enhancements

- Deep Learning-based EEG Classification
- Multi-command Control System
- Wireless EEG Integration
- Brain-Controlled IoT Devices
- Improved Accuracy and Robustness
- Mobile Application Integration

---

## 👨‍💻 Author

**Ovais Patel**

Electronics Engineering Student | Machine Learning Enthusiast | Embedded Systems Developer

---

⭐ If you found this project interesting, consider giving the repository a star.