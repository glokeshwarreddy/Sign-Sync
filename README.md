# Sign-Sync

Sign-Sync is a Python prototype for recognizing static sign-language hand
gestures from a webcam. It uses MediaPipe to find hand landmarks, a
Random Forest classifier to recognize trained gestures, and text-to-speech
to read completed words aloud.

The application supports fingerspelling: hold a hand sign to add its label,
and use the `SPACE` gesture to separate words. You can collect examples for
your own gesture labels and train the classifier locally.

## Project files

The application scripts and dataset are in
[`mini project/mini pro12/sign-language-ai/`](./mini%20project/mini%20pro12/sign-language-ai/).
See its [README](./mini%20project/mini%20pro12/sign-language-ai/README.md) for
installation, model setup, and usage instructions.

The scripts are:

- `download_model.py` downloads the MediaPipe hand-landmarker asset.
- `collect_data.py` records hand-landmark examples for a gesture.
- `train_model.py` trains and evaluates a Random Forest classifier.
- `predict_sign.py` recognizes gestures from the webcam and speaks completed
  words.
- `speech_output.py` provides text-to-speech for the prediction script.

## Requirements

- Python 3.9 or newer
- A webcam
- Microphone-free operation is possible; audio output requires a working
  system text-to-speech engine

For complete installation and usage steps, start with the
[application guide](./mini%20project/mini%20pro12/sign-language-ai/README.md).
