# California Housing Price Prediction

A Flask web application that predicts California housing prices using a trained scikit-learn model.

## Features

- Web form generated from the model's input columns
- Joblib-based model loading
- HTML prediction result
- Dockerfile for containerized deployment

## Run Locally

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app2.py
```

Open `http://127.0.0.1:5000`.

## Project Files

- `app2.py` - Flask application
- `califianio.joblib` - serialized model and input columns
- `templates/index.html` - web interface
- `static/` - image and stylesheet assets
- `dockerfile` - container configuration

## Technologies

Python, Flask, NumPy, pandas, scikit-learn, Joblib
