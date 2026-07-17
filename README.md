<div align="center">

# 🎬 ASCII Video Player

### Convert any MP4 video into **real-time colorful ASCII art** directly inside your terminal.

![Python](https://img.shields.io/badge/Python-3.9+-blue?style=for-the-badge&logo=python)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-green?style=for-the-badge&logo=opencv)
![NumPy](https://img.shields.io/badge/NumPy-Scientific%20Computing-blue?style=for-the-badge&logo=numpy)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)

</div>

---

## 📖 Overview

**ASCII Video Player** is a Python-based terminal application that transforms video frames into colorful ASCII characters in real time. It combines computer vision, edge detection, ANSI RGB coloring, and adaptive terminal rendering to create a retro movie-playing experience entirely inside your terminal.

---

# ✨ Features

✅ Real-time MP4 video playback in the terminal

🎨 Full 24-bit ANSI RGB colored ASCII rendering

🖼 Automatic black-bar detection and cropping

⚡ Edge-enhanced ASCII character mapping using Sobel filters

📐 Dynamic terminal resizing

⏱ Smart frame synchronization and skipping

🚀 Optimized with NumPy and OpenCV

💻 Compatible with Windows Terminal, iTerm2 and modern terminals

---

# 🛠 Tech Stack

| Technology | Purpose |
|------------|---------|
| Python | Core programming language |
| OpenCV | Video processing |
| NumPy | Fast matrix operations |
| ANSI Escape Codes | Colored terminal rendering |

---

# ⚙️ Installation

Clone the repository

```bash
git clone https://github.com/rahulchavali3/ASCII-Video-Player.git
```

Move into the project

```bash
cd ASCII-Video-Player
```

Install dependencies

```bash
pip install opencv-python numpy
```

---

# ▶️ Usage

Place your video inside the project folder.

Rename it as

```text
mysong.mp4
```

Run

```bash
python ascii_player.py
```

---

# 🧠 How It Works

```text
MP4 Video
      │
      ▼
Read Frame (OpenCV)
      │
      ▼
Auto Crop Black Bars
      │
      ▼
Resize to Terminal
      │
      ▼
CLAHE Contrast Enhancement
      │
      ▼
Sobel Edge Detection
      │
      ▼
Brightness → ASCII Mapping
      │
      ▼
Color Quantization
      │
      ▼
ANSI RGB Rendering
      │
      ▼
Real-time Terminal Playback
```

---

# 📂 Project Structure

```text
ASCII-Video-Player
│
├── ascii_player.py
├── .gitignore
└── README.md
```

---

# 🚀 Future Improvements

- 🔊 Audio playback
- 🎵 Subtitle support
- 🎥 Webcam mode
- 🎨 Multiple ASCII character sets
- ⚡ GPU acceleration
- 🌈 Better color quantization

---

# 📸 Preview

> Replace this section with a GIF or screenshot of your terminal running the player.

```
@@@@@@@@@@@@@@@%%%%%%##########
######%%%%%%@@@@@@@&&&&&&&&&&&
&&&&&&&&@@@@%%%%%%%###########
```

---

# 🤝 Contributing

Contributions, issues and feature requests are welcome.

Feel free to fork the repository and submit a Pull Request.

---

# ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub!

---

<div align="center">

Made with ❤️ using Python, OpenCV and NumPy

</div>
