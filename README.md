<div align="center">

# Engineering Drawing OCR
### Automated Text & Annotation Extraction for Technical Blueprints

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![OCR](https://img.shields.io/badge/Computer_Vision-OCR-0EA5E9?style=for-the-badge&logo=python&logoColor=white)

</div>

---

### Overview

Technical engineering drawings mix dense geometric linework, rotated callouts, title blocks, and tolerances that cause standard full-page OCR to fail. **Engineering Drawing OCR** pairs computer vision preprocessing and region detection with targeted OCR extraction and SQL database persistence to automate technical document digitization.

---

### Architecture

<div align="center">
  <img src="./assets/architecture.svg?v=2" alt="Engineering Drawing OCR Architecture" width="100%" />
</div>

---

### Repository Structure

```text
engineering_drawing_ocr/
├── main.py             # Application entrypoint and extraction workflow
├── ocr_engine.py       # Image preprocessing and OCR text extraction engine
├── database.py         # Database connection and record persistence
├── create_user.py      # User provisioning utility
├── config.py           # Environment and pipeline configuration
├── models/             # Vision / OCR model artifacts
├── data/               # Sample drawings and intermediate outputs
├── sql/                # Database schema and SQL definitions
└── requirements.txt    # Python dependencies
```

---

### Quick Start

```bash
git clone https://github.com/Sayed-jibril/engineering_drawing_ocr.git
cd engineering_drawing_ocr
pip install -r requirements.txt
python main.py
```
