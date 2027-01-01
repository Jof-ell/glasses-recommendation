# Face Shape Classifier & Virtual Glasses Try-On

A Python project that detects face shape from a photo or webcam, recommends glasses frames, and overlays transparent PNG frames onto the face automatically.

## Features
- Face shape detection (Heart, Oblong, Oval, Round, Square) using MediaPipe landmarks and Scikit-Learn
- Automatic glasses frame recommendation based on face shape
- Virtual try-on overlay with OpenCV (auto-scale & rotation)
- Simple Gradio web UI with photo upload and webcam support

## Tech Stack
Python, MediaPipe, Scikit-Learn, OpenCV, NumPy, Gradio

## Project Structure
```text
├── assets/                      # Transparent PNG frames (round, square, browline, half_rim)
├── screenshots/                 # Try-on results, model comparison & confusion matrix
├── glasses_recommendation.ipynb # Main Google Colab notebook
├── requirements.txt             # Dependencies
└── README.md
```

## Frame Mapping
| Face Shape | Recommended Frame | PNG Asset |
| :--- | :--- | :--- |
| Heart | Round, oval, or aviators | `round.png` |
| Square | Round, oval, or thin frames | `round.png` |
| Round | Angular, rectangular, or square | `square.png` |
| Oblong | Wide, oversized, or browline | `browline.png` |
| Oval | Half-rim, rectangular, or wayfarers | `half_rim.png` |

## Demo & Evaluation

### Virtual Try-On Results
<p align="center">
  <img src="screenshots/Try-on%201.png" width="280" alt="Try-on 1">
  <img src="screenshots/Try-on%202.png" width="280" alt="Try-on 2">
  <img src="screenshots/Try-on%203.png" width="280" alt="Try-on 3">
</p>

### Model Comparison
<p align="center">
  <img src="screenshots/Model%20Comparison.png" width="500" alt="Model Comparison">
</p>

### Confusion Matrix
<p align="center">
  <img src="screenshots/Confusion%20Matrix.png" width="500" alt="Confusion Matrix">
</p>

## How to Run (Google Colab)
1. Open `glasses_recommendation.ipynb` in Google Colab.
2. Upload the 4 PNG files from `assets/` to `/content/`.
3. Replace `'YOUR_KAGGLE_API_TOKEN'` in Cell 1 with your own Kaggle API token to download the dataset (`niten19/face-shape-dataset`).
4. Run all cells and open the generated Gradio link.

## Limitations
- Predictions are sensitive to head tilt, lighting, camera angle, and facial hair.
- Both facial ratios and frame overlays are calculated in 2D, so front-facing photos give the best result.
