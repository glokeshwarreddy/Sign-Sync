# Sign-Sync: Sign Language Fingerspelling

This folder contains a webcam-based gesture-recognition prototype. MediaPipe
extracts 21 hand landmarks (63 coordinates), and a scikit-learn Random Forest
classifies them as labels from the training dataset. Stable predictions are
joined into words and read aloud with text-to-speech.

The classifier learns the labels present as subfolders in `dataset/`. To add a
gesture, collect examples into a folder named for that label, retrain, then
run the live recognizer. Use `SPACE` as a gesture label to insert word
separators.

## Requirements

- Python 3.9 or newer
- A working webcam
- A system speech engine supported by `pyttsx3` for spoken output

Python packages:

- `opencv-python`
- `mediapipe`
- `numpy`
- `scikit-learn`
- `pyttsx3`

## Setup

From this directory, create and activate a virtual environment:

```bash
python -m venv .venv
```

On macOS or Linux:

```bash
source .venv/bin/activate
```

On Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Install the packages and download the MediaPipe hand-landmarker asset:

```bash
python -m pip install opencv-python mediapipe numpy scikit-learn pyttsx3
python download_model.py
```

The downloaded asset is saved to `models/hand_landmarker.task`. The trained
classifier is saved separately as `models/sign_model.pkl`.

## Train the gesture classifier

1. Collect examples for each label you want the recognizer to learn:

   ```bash
   python collect_data.py
   ```

   Enter a label such as `A`, `B`, or `SPACE`, then show that hand sign to the
   webcam. Press **Esc** to stop. Samples are saved as landmark arrays under
   `dataset/<LABEL>/`; the project does not save webcam frames.

2. Repeat data collection for each label, aiming for a varied and reasonably
   balanced set of examples. Training uses a stratified train/test split, so
   each label needs enough samples to appear in both splits.

3. Train and evaluate the classifier:

   ```bash
   python train_model.py
   ```

   The script prints the test accuracy and writes the model to
   `models/sign_model.pkl`.

## Run live recognition

```bash
python predict_sign.py
```

Hold a gesture steadily for recognition. The app uses recent predictions and
a short delay between letters to reduce accidental repeats. Press **Esc** to
exit or **c** to clear the current word. Use the `SPACE` gesture to finish a
word and insert a separator; recognized words are spoken aloud. If no hand is
detected for a few seconds, the current word is spoken and cleared.

## Data and generated files

- `dataset/<LABEL>/sample_*.npy` contains collected hand-landmark features.
- `models/hand_landmarker.task` is downloaded by `download_model.py`.
- `models/sign_model.pkl` is created by `train_model.py`.

The repository's `.gitignore` excludes untracked dataset and model files, but
some dataset samples are already tracked. Collect and train locally before
running recognition if the required model files are not present.

## Troubleshooting

- **Camera does not open:** check OS camera permissions and close other apps
  using the webcam.
- **Hand-landmarker asset is missing:** run `python download_model.py`.
- **Trained classifier is missing:** collect samples and run
  `python train_model.py`.
- **Speech output does not work:** install/configure a speech engine supported
  by `pyttsx3` for your operating system.
