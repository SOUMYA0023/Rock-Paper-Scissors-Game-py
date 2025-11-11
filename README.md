# 🎮 Rock-Paper-Scissors Game with Hand Tracking ✋✌️✊

![Python](https://img.shields.io/badge/Python-3.11-blue.svg?style=flat-square&logo=python)
![OpenCV](https://img.shields.io/badge/OpenCV-4.x-green.svg?style=flat-square&logo=opencv)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Latest-red.svg?style=flat-square&logo=google)
![License](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)

Welcome to the **Rock-Paper-Scissors Game with Hand Tracking**! This interactive game uses your webcam to detect hand gestures and play Rock-Paper-Scissors against the computer in real-time.

## 🚀 Features

- 🖐️ **Real-time Hand Gesture Recognition**: Uses MediaPipe to detect hand gestures
- 🎯 **Accurate Detection**: Advanced computer vision for precise gesture recognition
- 🔊 **Sound Effects**: Enjoy immersive sound effects during gameplay
- 💻 **Cross-platform**: Works on Windows, macOS, and Linux
- 📷 **Webcam Integration**: Utilizes your built-in webcam for gesture input

## 📋 Prerequisites

- Python 3.11
- Webcam (built-in or external)
- Virtual environment (recommended)

## 🛠️ Setup Instructions

### 1. 📦 Install Dependencies

Create and activate a virtual environment (recommended):

```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\Activate.ps1
```

Install required packages:

```bash
pip install -r requirements.txt
```

### 2. 🖼️ Generate Assets

Run the asset generator to create placeholder images:

```bash
python generate_assets.py
```

### 3. ▶️ Run the Game

Start the game:

```bash
python Run.py
```

## 🎮 How to Play

1. Position your hand in front of the webcam
2. Make one of the following gestures:
   - ✊ **Rock** - Closed fist
   - ✋ **Paper** - Open hand
   - ✌️ **Scissors** - Two fingers (V-shape)
3. The computer will randomly select its move
4. The winner is determined by classic Rock-Paper-Scissors rules
5. Press 'q' to quit the game

## ⚠️ Troubleshooting

- **Camera Issues**: If your camera isn't detected, try changing the camera index in [Run.py](file:///Users/soumyasumankar/Desktop/Rock-Paper-Scissors/Run.py) (`cv2.VideoCapture(0)` → `cv2.VideoCapture(1)`)
- **Installation Problems**: If MediaPipe installation fails, ensure you have the latest pip version: `pip install --upgrade pip`

## 👨‍💻 Author and Copyright

This project is authored by **Soumya Suman Kar** (GitHub username: `SOUMYA0023`).

## 📄 License

This project is provided under the MIT License. See [LICENSE](file:///Users/soumyasumankar/Desktop/Rock-Paper-Scissors/LICENSE) for details.

## 🤝 Contributing

Feel free to fork this repository and contribute by submitting a pull request. For major changes, please open an issue first to discuss what you would like to change.

---

🎮 **Enjoy the game!**