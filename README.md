# Deepfake Detection Web App

This is a Flask-based web application for detecting deepfakes in videos using PyTorch models. The app allows users to upload videos, processes them with a pre-trained model to classify as "REAL" or "FAKE," and displays results with extracted frames and faces.

## Key Components

- **Main App**: `app.py` - A Flask web server that handles routing, video upload, model inference, and result rendering.
- **Dependencies**: Listed in `requirements.txt` (includes Flask, PyTorch, OpenCV, etc.).
- **Models**: Pre-trained PyTorch models in the `models/` folder (e.g., `model_90_acc_60_frames_final_data.pt`).
- **Web Interface**: HTML templates in `templates/` (e.g., uploader, results pages) with CSS/JS in `static/`.
- **Processing**: Extracts frames from uploaded videos, detects faces, runs inference on a ResNeXt-50 + LSTM model, and generates heatmaps/confidence scores.

The app runs on CPU (no GPU required) and saves temporary files (videos, frames, faces) to `static/video/` and `static/images/`.

## Prerequisites

- Python 3.7+ installed (check with `python --version`).
- Pip package manager installed.
- Sufficient disk space for video processing and temporary files.
- The `static/video/` and `static/images/` directories exist (they do based on the repo structure).

## Installation and Setup

1. **Clone or Download the Repository**:
   - Ensure you have the project files in a directory, e.g., `c:\Dhanush\DEEPFAKE DETECTION\Code`.

2. **Navigate to the Project Directory**:
   - Open a terminal (PowerShell) and run:
     ```
     cd "c:\Dhanush\DEEPFAKE DETECTION\Code"
     ```

3. **Install Dependencies**:
   - Run the following command to install required packages:
     ```
     pip install -r requirements.txt
     ```
   - This installs packages like Flask, torch, torchvision, opencv-python, face_recognition, etc. It may take a few minutes.

## Running the Application

1. **Start the Flask Server**:
   - Run the app with:
     ```
     python app.py
     ```
   - The app will run in debug mode and output something like:
     ```
     * Running on http://127.0.0.1:5000/ (Press CTRL+C to quit)
     ```

2. **Access the Web App**:
   - Open a web browser and go to `http://127.0.0.1:5000/`.
   - Navigate the app:
     - Start at `/first` (first.html) or `/index1` (LandingPage.html).
     - Go to `/index` (uploader.html) to upload a video.
     - Upload a video file, select the number of frames to process (via a slider), and submit.
     - View results on `/results` (results.html), showing prediction (REAL/FAKE), confidence, extracted frames, and faces with bounding boxes.

3. **Stop the App**:
   - Press `Ctrl+C` in the terminal to stop the server.

## Notes

- **Video Upload**: Only video files are supported. The app processes them locally and may take time depending on video length and frame count.
- **Model Selection**: The code hardcodes `model_90_acc_60_frames_final_data.pt`. You can change `path_to_model` in `app.py` if needed.
- **Errors**: If you encounter issues (e.g., missing modules), ensure all dependencies are installed. The app assumes face detection works (via `face_recognition`).
- **No Build/Test Scripts**: No additional build steps or tests are defined. If you modify code, restart the app.
- **Security**: This is a local demo app; do not deploy publicly without security hardening.
