# Eye Blink Detection using Computer Vision

## Description

This project detects faces and eyes in real-time using a webcam and identifies eye blinks.

## ▶️ How to Run

### 💻 On Windows

Step 1: Install dependencies

```bash
python -m pip install -r requirements.txt
```

Step 2: Run the project

```bash
python main.py
```

---

### 🍎 On macOS

Step 1: Install dependencies

```bash
python3 -m pip install -r requirements.txt
```

Step 2: Run the project

```bash
python3 main.py
```

---

### ⚠️ Notes

* If webcam does not open, change:

```python
cv2.VideoCapture(0)
```

to:

```python
cv2.VideoCapture(1)
```

* On macOS, allow camera access:
  System Settings → Privacy & Security → Camera


## Features

* Face detection
* Eye detection
* Blink detection
* Blink counter

## Technologies

* Python
* OpenCV
* Haar Cascade

## Author

* Shreya Goyal
* CV Project
