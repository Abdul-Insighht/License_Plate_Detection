# Automatic License Plate Recognition (YOLOv8 + OCR + FastAPI + SQLite)

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-Web%20API-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)


End-to-end **Automatic License Plate Detection & Recognition (ALPR)** system featuring custom-trained **YOLO plate weights**, OCR text extraction, **SQLite** plate logging, a **FastAPI** web interface, and a batch video CLI runner.

## Key Features
- **Custom-Trained Plate Localization**: Uses fine-tuned YOLO weights tailored for license plate detection across 1080p traffic footage.
- **Dual Execution Modes**: Supports both offline batch video processing and an interactive FastAPI web upload frontend.
- **Persistent Plate Logging**: Stores recognized license plate strings and timestamps in a local SQLite database.

![Sample Output](./output_sample.png)

## System Pipeline
```mermaid
flowchart LR
  A["Traffic Video / Image Upload"] --> B["Custom YOLO Plate Detector"]
  B --> C["OCR Text Extraction"]
  C --> D["SQLite Plate Log & Web UI"]
```

## Project Structure
```
License_Plate_Detection/
├── main.py                      # FastAPI web server & template routes
├── app.py                       # CLI batch video detector runner
├── index.html                   # Web frontend
├── sqldb.py / license_plate.db  # SQLite persistence for detected plates
├── Projects/notebook/           # Training notebook & custom YOLO weights
├── Projects/video/              # Sample 1080p test videos
├── output_sample.png            # Sample detection output
└── requirements.txt
```

## Tech Stack
Python · FastAPI · Uvicorn · Ultralytics YOLO · OpenCV · SQLite3 · HTML/Jinja2

## Installation & Usage
```bash
git clone https://github.com/Abdul-Insighht/License_Plate_Detection.git
cd License_Plate_Detection
pip install -r requirements.txt

# Option 1: Launch FastAPI Web App
uvicorn main:app --reload

# Option 2: Run CLI Video Detector
python app.py
```

## Author
**Hafiz Abdul Rehman** — [GitHub](https://github.com/Abdul-Insighht) · [LinkedIn](https://www.linkedin.com/in/hafiz-abdul-rehman-9990ab329/)

## License
Licensed under the **MIT License** ([`LICENSE`](./LICENSE)).
