# 🧘‍♂️ PoseMaster: AI Fitness & Pose Detection

**PoseMaster** is a real-time, computer vision-based fitness application that utilizes machine learning to track, analyze, and count your exercises. Built purely in Python, it uses **MediaPipe** for high-precision human pose estimation and **OpenCV** for live video feed rendering. 

It acts as your personal AI trainer by monitoring your form, counting your reps, and giving you live text and audio feedback.

---

## ✨ Features

- **Real-Time Body Tracking:** Utilizes Google's MediaPipe framework to detect 33 3D body landmarks in real-time.
- **Bicep Curl Counter (`curlsFlask.py`):** 
  - Calculates the angle between your shoulder, elbow, and wrist.
  - Automatically counts your repetitions (recognizing "up" and "down" stages).
  - Provides **real-time audio feedback** using Text-to-Speech (`pyttsx3`), verbally counting out your reps.
  - Congratulates you with an audio chime and on-screen text when you hit your target goal.
- **Warrior Pose Analyzer (`detection.py`):** 
  - Analyzes specific joint angles (shoulders, elbows, hips, and knees) for proper Warrior Pose alignment.
  - Real-time on-screen corrections (e.g., "please, raise your both hands upwards" or "please, bend your knee").
  - Visually rewarding feedback ("perfect, you are doing great") once the correct form is achieved.

---

## 🛠️ Tech Stack

- **Python 3.x**
- **MediaPipe:** For blazingly fast and accurate pose tracking.
- **OpenCV (`cv2`):** For capturing webcam feeds and drawing visual overlays.
- **NumPy:** For calculating vector angles and trigonometric operations.
- **pyttsx3:** For offline, real-time audio voice feedback.
- **Pygame:** (Optional/Included) For playing congratulatory audio cues.

---

## 🚀 Installation & Setup

1. **Clone the repository / Enter the directory:**
   ```bash
   cd PoseMaster-main
   ```

2. **Install the required dependencies:**
   Make sure you have a Python virtual environment set up, then install the required packages:
   ```bash
   pip install opencv-python mediapipe numpy pyttsx3 pygame
   ```
   *(Note: Depending on your OS, `pyttsx3` may require additional system packages like `espeak` on Linux, or standard Windows/macOS native text-to-speech engines).*

---

## 💻 Usage

To run the tools, ensure your webcam is connected and unblocked, then run the respective python scripts.

### 1. Bicep Curl Counter
Run the bicep curl tracker. Stand far enough back so your arm is visible.
```bash
python curlsFlask.py
```
- **How it works:** The script tracks your left arm. Fully extend your arm (>160 degrees) to hit the "down" stage, then curl it up (<30 degrees) to complete a rep. The AI will speak out your rep count locally!
- **Quit:** Press `q` to exit the camera window.

### 2. Warrior Pose Analysis
Run the yoga/warrior pose analyzer.
```bash
python detection.py
```
- **How it works:** Perform the Warrior Pose. The app will calculate the angles of your arms and legs. Look at the text overlay on your camera feed for live adjustments.
- **Quit:** Press `q` to exit the camera window.

---

## 💡 Future Scope
- Combining modules into a unified Flask Web Dashboard.
- Adding historical tracking and workout data storage.
- Implementing more exercises (Squats, Pushups, Planks, etc.).
- Adding dynamic difficulty adjustments based on user height and limb length.

---

## 📝 License
This project is open-source. Feel free to modify, extend, and use it to build your own personal fitness AI!
