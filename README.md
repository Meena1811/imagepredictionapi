# Image Prediction API

A REST API built with Flask that classifies images using MobileNetV2, a deep learning model pretrained on ImageNet.

## Features
- Accepts an image file via HTTP POST request
- Returns the top-3 predicted labels with confidence scores
- Exposed publicly using ngrok for easy testing

## Model
MobileNetV2 (pretrained on ImageNet, 1000 classes)

## Endpoints

### `GET /`
Health check — confirms the API is running.

**Response:**
Image Prediction API is running
### `POST /predict`
Classifies an uploaded image.

**Request:**
- Method: POST
- Body: form-data with key `file` (image file)

**Response:**
```json
{
  "predictions": [
    {"label": "golden_retriever", "confidence": 0.87},
    {"label": "Brittany_spaniel", "confidence": 0.028},
    {"label": "tennis_ball", "confidence": 0.011}
  ]
}
```

## How to Run
1. Open the notebook in Google Colab
2. Run all cells in order (installs dependencies, loads model, starts Flask server)
3. The notebook generates a public ngrok URL to access the API

## Tech Stack
- Python
- Flask
- TensorFlow / Keras (MobileNetV2)
- Pillow (image processing)
- ngrok (public tunneling)

## Files
- `image_prediction_api.ipynb` — notebook with full implementation, training, and API code

## Notes
This is a development server for demonstration/testing purposes and is not intended for production deployment.
