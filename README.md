# 🚗 Jaagran AI: Advanced Driver Assistance System (ADAS)

**[🚀 Try the Live Demo on Netlify!](https://jaagran-ai-b93506.netlify.app/)**

**Jaagran** is a real-time, browser-based driver monitoring system conceptualized for the Smart India Hackathon (SIH). It utilizes computer vision and machine learning to detect driver fatigue, drowsiness, and distraction in order to prevent road accidents.

## 🚨 The Problem
Driver fatigue and distraction are leading causes of fatal road accidents worldwide. Traditional safety systems only react *after* a collision occurs. There is a critical need for accessible, preventative systems that monitor the driver's state and issue alerts before an accident happens.

## 💡 The Solution
Jaagran AI acts as a preventative safety measure. It uses a standard webcam and lightweight browser-based machine learning to track facial landmarks in real-time. If the system detects dangerous behavior (falling asleep, excessive yawning, or looking away from the road), it triggers a high-frequency audio alarm to regain the driver's attention.

---

## ✨ Key Features
* **Real-Time Processing:** Operates seamlessly at 30+ FPS directly in the browser.
* **Privacy-First Architecture:** All machine learning inference happens locally on the client's device. No video data is ever recorded or sent to a server.
* **Multi-Factor Detection:** Monitors three distinct failure states:
  * 💤 **Drowsiness:** Tracks eye closures.
  * 🥱 **Fatigue:** Detects yawning patterns.
  * 📱 **Distraction:** Estimates head pose to ensure the driver's eyes are on the road.
* **Glassmorphism UI:** A clean, modern dashboard designed for low-light/night driving environments.

---

## 🛠️ Tech Stack & Under the Hood
This project is built using vanilla web technologies, eliminating the need for heavy backend Python servers.

* **Frontend:** HTML5, CSS3, Vanilla JavaScript
* **Machine Learning:** [Google MediaPipe Face Mesh](https://google.github.io/mediapipe/solutions/face_mesh.html)
* **Audio:** Web Audio API (Synthesized oscillator alarms)
* **Deployment:** Netlify

### The Mathematics of Detection
The system relies on geometric ratios calculated from the 468 3D facial landmarks provided by MediaPipe:
1. **Eye Aspect Ratio (EAR):** Calculates the distance between the upper and lower eyelids. If the ratio drops below `0.25` for more than 15 consecutive frames, a sleep alert is triggered.
2. **Mouth Aspect Ratio (MAR):** Measures the vertical vs. horizontal distance of the lips to detect yawning patterns.
3. **Head Pose Estimation:** Compares the distance from the nose tip to the left and right edges of the face to calculate yaw and detect if the driver is looking out the window or down at a phone.

---

## 🚀 How to Run Locally

*Note: Because this application requires access to the device webcam, modern browser security policies require it to be run on a secure context (localhost or HTTPS). You cannot simply double-click the HTML file.*

1. Clone this repository to your local machine:
   ```bash
   git clone [https://github.com/suhani-sabat/jaagran.git](https://github.com/suhani-sabat/jaagran.git)
