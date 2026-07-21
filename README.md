# 🧠 EEG-Based Brain Controlled Racing Game

A Brain-Computer Interface (BCI) system that uses Electroencephalography (EEG) signals and Machine Learning to detect concentration levels from Beta brainwave activity (13–30 Hz) and control a racing game in real time through Arduino Uno integration.

The project demonstrates how human brain activity can be translated into actionable commands, enabling hands-free interaction with a video game.

---

## 🚀 Overview

This project captures EEG signals from the user, processes the brainwave data, extracts relevant features, and predicts the user's mental state using a trained Machine Learning model.

Based on the detected concentration level:

- 🧘 Calm / Relaxed State → Car Stops
- 🎯 Focused / Concentrated State → Car Moves Forward

The generated command is transmitted to an Arduino Uno, which controls the racing game in real time.

---

## ✨ Key Features

- Real-time EEG signal acquisition
- Beta brainwave analysis (13–30 Hz)
- Machine Learning-based concentration detection
- Brain-controlled racing game
- Arduino Uno integration
- Real-time prediction pipeline
- Hands-free game control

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
- Feature Extraction
- Machine Learning
- Real-Time Systems

---

## ⚙️ System Architecture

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
EEG-Based-Brain-Controlled-Racing-Game/
│
├── data/
│   ├── signal.csv
│   └── sample.csv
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

## 📊 Dataset

The dataset was collected using EEG recordings from two different mental states:

| Mental State | Game Action |
|-------------|-------------|
| Calm / Relaxed | Stop |
| Focused / Concentrated | Move Forward |

The recorded EEG signals were processed and used to train a Machine Learning model capable of predicting concentration levels in real time.

---

## 🎮 Demo Video of training the data

Full EEG recording:

https://drive.google.com/file/d/1IJbq6gc3XTdlXqb5wrj3JFSd-bNUoMtt/view?usp=drive_link

---

## 🔬 Results

- Successfully classified EEG concentration states.
- Achieved real-time command generation from brain activity.
- Controlled racing game actions using EEG-based inputs.
- Demonstrated seamless communication between Machine Learning model and Arduino Uno.
- Enabled hands-free gameplay using brain signals.

---

## 📈 Applications

- Brain-Controlled Gaming
- Human-Computer Interaction
- Neurofeedback Systems
- Assistive Technology
- Smart Device Control
- Robotics and Automation

---

## 🔮 Future Enhancements

- Deep Learning-based EEG Classification
- Multi-command Game Controls
- Wireless EEG Integration
- Brain-Controlled IoT Devices
- Improved Prediction Accuracy
- Mobile Application Integration

---

## 👨‍💻 Developed By

### Ovais Patel

Electronics Engineering Student | Machine Learning Enthusiast | Embedded Systems Developer

---

⭐ If you found this project interesting, consider starring the repository.
