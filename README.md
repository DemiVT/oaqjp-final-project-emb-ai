# Final project

An AI-based emotion detection web application built with Python, Flask and the Watson NLP emotion prediction service.

## About

The application analyses a piece of text and returns scores for five emotions: anger, disgust, fear, joy and sadness. It also reports the dominant emotion, which is the one with the highest score.

## Features

- Emotion detection using the Watson NLP library
- Formatted output with all five scores and the dominant emotion
- Python package named `EmotionDetection`
- Unit tests for joy, anger, disgust, sadness and fear
- Flask web interface served on port 5000
- Error handling for blank input, with the message "Invalid text! Please try again!"
- Static code analysis with Pylint

## Project structure

```text
oaqjp-final-project-emb-ai/
├── EmotionDetection/
│   ├── __init__.py
│   └── emotion_detection.py
├── static/
│   └── mywebscript.js
├── templates/
│   └── index.html
├── server.py
├── test_emotion_detection.py
├── requirements.txt
└── README.md
```

## How to run

1. Install dependencies:
   ```bash
   python3 -m pip install -r requirements.txt
   ```
2. Start the application:
   ```bash
   python3 server.py
   ```
3. Open the application on port 5000 and enter some text to analyse.

## Testing

```bash
python3 test_emotion_detection.py
```

## Static code analysis

```bash
python3 -m pylint server.py
```

## Usage example

```python
from EmotionDetection import emotion_detector

emotion_detector("I hate working long hours")
```

The result is a dictionary containing `anger`, `disgust`, `fear`, `joy`, `sadness` and `dominant_emotion`.

## Note

Live predictions need access to the Watson NLP service endpoint.
