# California Housing Price Prediction

A Flask web application that estimates California house values from property features using a trained scikit-learn model. The input form is generated from the feature columns bundled with the model.

## Features

- Web form built from the model's expected input columns
- Prediction using a serialized scikit-learn model
- Estimated value displayed in dollars
- Flask web interface with static styling
- Dockerfile included for containerized setup

## Tech Stack

- Python 3.11
- Flask
- scikit-learn
- NumPy
- Joblib
- pandas

## Project Structure

```text
california_house/
├── app2.py                 # Flask routes and prediction logic
├── califianio.joblib       # Trained model and expected feature columns
├── requirements.txt        # Python dependencies
├── dockerfile              # Docker image configuration
├── templates/
│   └── index.html          # Prediction form and results page
└── static/                 # Styles and image assets
```

## Prerequisites

- Python 3.11 recommended
- Internet access to install dependencies

## Run Locally

Clone the repository:

```bash
git clone https://github.com/manikantavinay/california_house.git
cd california_house
```

Create and activate a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate
```

On Windows, activate it with:

```bash
.venv\Scripts\activate
```

Install dependencies and start the application:

```bash
pip install -r requirements.txt
python app2.py
```

Open [http://127.0.0.1:5000](http://127.0.0.1:5000) in your browser.

## Usage

1. Open the home page.
2. Enter a numeric value for each feature shown in the form.
3. Select **Predict House Price**.
4. View the estimated house value on the results page.

The displayed input columns come from the bundled model file. Use realistic values in the units expected by that model.

## How It Works

1. At startup, `app2.py` loads the model and its expected feature columns from `califianio.joblib`.
2. The home route passes those columns to the HTML template to build the form.
3. On submission, the prediction route reads each feature value and arranges them in the model's expected order.
4. The model generates a prediction, which is rounded to two decimal places and rendered as an estimated dollar value.

## Docker

A Dockerfile is included. Note that the Flask app currently binds to `127.0.0.1`, which prevents access from outside a container. To use the Dockerfile and reach the app from the host, configure Flask to bind to `0.0.0.0` first, then build and run:

```bash
docker build -f dockerfile -t california-house .
docker run --rm -p 5000:5000 california-house
```

Then open [http://localhost:5000](http://localhost:5000).

## Limitations

- The app expects every feature included in the bundled model and currently accepts numeric values without additional validation.
- Prediction quality depends on the training data and model; estimates are for demonstration and should not be treated as financial advice.
- The repository does not currently document model training, dataset provenance, or evaluation metrics.
- Only one prediction form is supported; there is no batch prediction or prediction history.
- Only load Joblib model files from trusted sources, since serialized model files can execute code when loaded.

## Possible Improvements

- Document feature definitions, units, and valid ranges
- Add input validation and user-friendly error handling
- Include the training process, data source, and evaluation metrics
- Add automated tests for form submission and model predictions
- Add batch prediction and CSV export
- Add production deployment configuration and a health-check endpoint

## License

No license is currently specified. Add a license before using this project for public distribution or reuse.
