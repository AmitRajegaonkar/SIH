# Tri-Netra Surveillance and Face Recognition System

Tri-Netra is a Flask-based police surveillance platform for face recognition, criminal and missing-person management, live camera monitoring, alerting, and a women safety portal. The application is organized around a plugin-based recognition pipeline, so the active face model and camera source can be switched through `config/config.yaml`.

## What the system does

- Face recognition for criminal, missing-person, and wanted-person records
- Admin dashboard for database management and surveillance control
- Officer portal for photo search, surveillance requests, and reporting
- Live webcam surveillance and background surveillance modes
- Crowd detection and weapon detection views
- Alert management with system alerts, match alerts, and PDF export
- Women safety portal with SOS, safe route, incident reporting, contacts, and nearby help flows
- Map and route persistence for women safety features

## Tech Stack

- Python 3.10 to 3.12
- Flask
- OpenCV
- dlib
- InsightFace
- ONNX Runtime
- Ultralytics YOLO
- ReportLab for PDF generation
- YAML-based configuration

## Project Layout

- `app.py` - main Flask application and route definitions
- `face_utils.py` - face embedding and recognition helpers
- `core/` - plugin manager and surveillance engine
- `plugins/` - camera and model plugins
- `templates/` - HTML templates for admin, officer, surveillance, alerts, and women safety pages
- `static/` - CSS, JavaScript, and images
- `data/` - persistent JSON files and uploaded images
- `models/` - model assets required by the configured plugins

## Requirements

- Windows 10 or 11 is recommended
- Python installed and available on PATH
- VS Code or another terminal with shell access
- A webcam for live surveillance features
- The required model files in the `models/` folder

### Model files required for dlib mode

If you use the dlib-based model, place these files in `models/`:

- `shape_predictor_68_face_landmarks.dat`
- `dlib_face_recognition_resnet_model_v1.dat`

## Installation

1. Clone or open the project folder.
2. Create and activate a virtual environment:

```bash
python -m venv venv
.\venv\Scripts\activate
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. If you hit compatibility issues with NumPy, install the version used by the project:

```bash
pip install numpy==1.26.4
```

5. Verify that the required model files exist in `models/`.

## Configuration

The active model and camera source are defined in `config/config.yaml`.

Current default configuration:

- `face_model`: `arcface_standard`
- `camera`: `local_webcam`

To switch models or cameras, edit the relevant entries in the YAML file and make sure the plugin module path and class name match the implementation in `plugins/`.

## Running the Application

Start the Flask app with:

```bash
python app.py
```

The server runs on:

```text
http://127.0.0.1:5000
```

The app is configured to bind to `0.0.0.0`, which also supports access from other devices on the same network for mobile testing.

## Default Logins

The app creates these default users on first run:

- Admin: `admin` / `admin123`
- Officer: `officer` / `officer123`
- Women portal user: `women` / `women123`

Change these credentials after the first login.

## Main Areas of the App

### Admin portal

The admin interface includes:

- Criminal database management
- Missing-person database management
- Surveillance controls
- Alert database and PDF export
- System alerts and activity logs
- Surveillance request review
- Settings for form and system features
- Officer account management

### Officer portal

The officer portal supports:

- Searching the person database
- Photo-based search
- Creating surveillance requests
- Submitting reports
- Viewing alerts

### Surveillance features

The application exposes routes for:

- Background surveillance
- Live video surveillance
- Target checking and match generation
- Crowd detection
- Weapon detection
- Camera capture and video feed endpoints

### Women safety portal

The women portal includes:

- Emergency SOS alerts
- Safe route submission
- Incident reporting
- Emergency contacts
- Nearby help view
- Travel monitoring and urgent travel alerts

## Data Storage

The application stores records and runtime data in JSON files under `data/`, including:

- user accounts
- alerts and system alerts
- surveillance requests
- saved routes and map data
- criminal, missing-person, and wanted-person records

Uploaded images and alert captures are also stored under the `data/` subfolders.

## Troubleshooting

### dlib build errors

If installation fails with a CMake or compiler error, install:

- CMake
- Visual Studio Community with Desktop development with C++

### NumPy API mismatch

If you see an error about a compiled API version mismatch, reinstall the project-compatible NumPy version:

```bash
pip install numpy==1.26.4
```

### Missing model file errors

If the app cannot find a `.dat` model file, confirm that the required assets are present in `models/` and that the paths in `config/config.yaml` are correct.

## Notes

- Email alerts are enabled in the current application code and use SMTP settings defined in `app.py`.
- The project loads the active face model at startup through the plugin manager.
- `app.py` runs in debug mode by default, so switch that off before production use.

## License

No license file is included in this workspace. Add one if you plan to distribute or publish the project.
