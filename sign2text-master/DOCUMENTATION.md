# Sign2Text — Project Documentation

## Overview
This repository implements a real-time sign language recognition system using hand landmark extraction (MediaPipe), feature processing, and a classifier served by a Flask web app. The web app displays a webcam feed, recognizes gestures, and converts them to text (and optionally speech).

## Repository structure
- `app.py` — Flask application serving the web UI and webcam processing.
- `collect_imgs.py` — Utility to capture images from webcam into `data/<label>/` directories.
- `create_dataset.py` — Script to preprocess images and create training data/features.
- `train_classifier.py` — Trains the classifier and saves `model.p`.
- `inference_classifier.py` — Runs model inference from saved `model.p` on image(s).
- `model.p` — Trained classifier (pickle) used by the app.
- `data/` — Per-class image folders (0, 1, 2, ...).
- `static/`, `templates/` — Frontend resources for the Flask app.

## Requirements
Install project dependencies (recommended in a virtual environment):

```bash
python -m venv venv
# Windows
venv\Scripts\activate
# Unix / macOS
source venv/bin/activate

pip install -r requirements.txt
```

If `requirements.txt` is missing packages, common ones used here include: `opencv-python`, `mediapipe`, `flask`, `scikit-learn`, `numpy`, `pandas`, `flask-socketio`.

## Quickstart — Run the web app
1. Make sure your webcam is connected and dependencies installed.
2. Start the Flask server:

```bash
python app.py
```

3. Open a browser at `http://127.0.0.1:5000/` and allow webcam access.

## Collecting data
Use `collect_imgs.py` to capture labeled images for each sign. Typical usage:

```bash
python collect_imgs.py --label 0 --count 200
```

Adjust the script's arguments or code to set the label name and number of images. The script stores captures under `data/<label>/`.

## Create dataset & train
1. Run `create_dataset.py` to convert images into feature vectors (landmarks, angles, or other features).
2. Run `train_classifier.py` to train a model and save it as `model.p`.

Example:

```bash
python create_dataset.py
python train_classifier.py
```

Check the scripts for available CLI options (label mapping, feature choices, test split, model parameters).

## Inference
- `inference_classifier.py` can be used to test the trained classifier on images or frames.
- The Flask app (`app.py`) loads `model.p` to perform real-time inference on webcam frames.

## Web UI
- Templates are in the `templates/` folder. The main page is `templates/index.html`.
- Static JS/CSS files are in `static/`.
- The app captures frames from the browser, sends them to the server (or performs client-side processing depending on implementation), and displays recognized text.

## Model file
`model.p` is a pickle file that contains the trained classifier. If you retrain the model with updated data or a different algorithm, replace `model.p` with the new file.

## Tips & Troubleshooting
- If the webcam doesn't open, check camera permissions and try a different camera index in the scripts.
- If recognition is poor, collect more diverse examples per label (different lighting, hand positions, users).
- Ensure `mediapipe` is installed and compatible with your Python version.
- If you get errors importing packages, verify the virtual environment is activated and reinstall via `pip install -r requirements.txt`.

## Extending the project
- Swap the classifier (e.g., use a neural network instead of Random Forest).
- Add sentence-level modeling to combine gestures into words/phrases.
- Add language translation or export recognized text to other services.

## License & Contact
See `LICENSE` for licensing. For questions, refer to the original contributors listed in `README.md`.


---

If you'd like, I can:
- Update `README.md` to link this `DOCUMENTATION.md`.
- Add command-line examples tailored to the exact argument names in the scripts.
- Open any of the scripts and annotate them with usage notes.
