# 🎭 Deepfake Detection Web App

A Flask-based web application that detects deepfake videos using a deep learning pipeline built with PyTorch. The system processes uploaded videos, extracts frames and faces, and classifies them as **REAL** or **FAKE** with confidence scores and visual outputs.

---

## 🚀 Features

* Upload and analyze video files via a web interface
* Deepfake classification using a **ResNeXt-50 + LSTM** model
* Frame extraction and face detection
* Visualization of:

  * Extracted frames
  * Detected faces with bounding boxes
  * Prediction confidence scores
* CPU-compatible (no GPU required)

---

## 🧠 Model Details

* Architecture: **ResNeXt-50 + LSTM**
* Framework: **PyTorch**
* Pretrained model:

  ```
  models/model_90_acc_60_frames_final_data.pt
  ```

---

## 📁 Project Structure

```
Deep-Fake-Detection/
│
├── app.py                  # Main Flask application
├── requirements.txt       # Dependencies
├── models/                # Pretrained models
├── templates/             # HTML templates
├── static/
│   ├── video/             # Uploaded videos
│   └── images/            # Extracted frames & faces
```

---

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/dhanusherramuri/Deep-Fake-Detection.git
cd Deep-Fake-Detection
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Running the Application

```bash
python app.py
```

Then open your browser and go to:

```
http://127.0.0.1:5000/
```

---

## 🖥️ Usage

1. Navigate to the upload page
2. Upload a video file
3. Select number of frames to process
4. Submit and wait for processing
5. View results:

   * Prediction (REAL / FAKE)
   * Confidence score
   * Extracted frames & faces

---

## ⚠️ Notes

* Processing time depends on video length and frame count
* Ensure required folders exist:

  ```
  static/video/
  static/images/
  ```
* Default model path is hardcoded in `app.py`
* This is a **local demo project** — not production-ready

---

## 🛠️ Tech Stack

* Python
* Flask
* PyTorch
* OpenCV
* face_recognition

---

## 📌 Future Improvements

* GPU support for faster inference
* Better UI/UX
* Support for multiple models
* API endpoints for external integration
* Deployment (Docker / Cloud)

---

## 📄 License

This project is for educational and research purposes.

---

## 👨‍💻 Author

**Dhanush Erramuri**

---

⭐ If you found this useful, consider giving the repo a star!
