# Automatic License Plate Recognition (YOLOv8 + OCR + FastAPI + SQLite)

End-to-end **Automatic License Plate Detection & Recognition (ALPR)** system featuring custom-trained **YOLO (`best_licence_patedt15.pt`)**, OCR text extraction, **SQLite** plate logging (`license_plate.db`, `sqldb.py`), a **FastAPI** web server (`main.py`, `index.html`), and a batch video CLI runner (`app.py`).

## Key Features
- **Custom Plate Detector**: Trained weights (`Projects/notebook/best_licence_patedt15.pt`) tailored for license plate localization (`conf_threshold=0.5`).
- **Dual Entrypoints**: Run offline video processing via `app.py` (`LicensePlateDetector`) or launch the FastAPI upload/dashboard web app via `main.py`.
- **Persistent Plate Logs**: Stores recognized plates and timestamps in `license_plate.db` (`sqldb.py`).

![Sample Output](./output_sample.png)

## Project Structure
```
License_Plate_Detection/
├── main.py                      # FastAPI web server & template routes
├── app.py                       # CLI batch video LicensePlateDetector runner
├── index.html                   # Web frontend
├── sqldb.py / license_plate.db  # SQLite persistence for detected plates
├── Projects/notebook/           # Training notebook & best_licence_patedt15.pt weights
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
