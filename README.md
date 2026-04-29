# MARK-UP — Answer Sheet Details Extractor

<div align="center">

<img src="screenshots/logo.png" alt="MARK-UP Logo" width="200"/>

### A Real-Time Application for Extracting Handwritten Marks from Answer Scripts Using Image Processing and Machine Learning Techniques

<br/>

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-4.8+-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-2.0+-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Tesseract](https://img.shields.io/badge/Tesseract-OCR-4285F4?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-22C55E?style=flat-square)

<br/>

[Overview](#-overview) •
[Features](#-features) •
[Demo](#-demo) •
[Architecture](#-architecture) •
[Installation](#-installation) •
[Usage](#-usage) •
[Results](#-results) •
[Team](#-team)

</div>

---

## 🎯 Overview

MARK-UP is an AI-powered system that **automatically extracts handwritten marks and student details from scanned answer scripts** and converts them into a clean, structured Excel file — in approximately **1 second per script**.

Teachers spend hours manually transferring marks from hundreds of answer sheets into spreadsheets. One wrong entry can affect a student's entire academic record. MARK-UP was built to eliminate that problem entirely.

> *"After correcting 200 answer scripts, we still have to sit and manually enter every single mark into Excel. One distraction, one typo — and it's a problem."*
> — The real feedback from our teachers that inspired this project.

---

## ✨ Features

- 📸 &nbsp;**Flexible Input** — Accepts scanner images or mobile camera photos
- 🧹 &nbsp;**Smart Preprocessing** — Noise removal, binarization, skew correction
- ✂️ &nbsp;**Auto Segmentation** — Isolates student info fields and marks columns
- 🔤 &nbsp;**OCR Extraction** — Reads student names and roll numbers
- 🧠 &nbsp;**CNN Recognition** — Deep learning model for handwritten digit recognition
- ✅ &nbsp;**Data Validation** — Range checks, auto total calculation, missing value detection
- 📊 &nbsp;**Instant Excel Export** — Structured, ready-to-use `.xlsx` output
- ⚡ &nbsp;**Fast Processing** — ~1 second per answer script

---

## 🖥️ Demo

### User Interface

<img src="screenshots/ui.png" alt="MARK-UP UI" width="700"/>

> Upload single or multiple answer sheets, click Extract, and download your Excel instantly.

---

### Generated Excel Output

<img src="screenshots/excel.png" alt="Generated Excel Output" width="700"/>

> Automatically structured with student name, roll number, marks per question, total, and max marks.

---

## 🏗️ Architecture

### System Architecture

<img src="screenshots/system_architecture.png" alt="System Architecture" width="400"/>

The pipeline follows a clean modular flow:

```
 ┌─────────────────────┐
 │   User / Input Image │
 └──────────┬──────────┘
            │
            ▼
 ┌─────────────────────┐
 │    Preprocessing     │  ← Grayscale, Noise Removal, Binarization, Skew Correction
 └──────────┬──────────┘
            │
            ▼
 ┌─────────────────────┐
 │    Segmentation      │  ← Contour Detection, ROI Extraction
 └──────────┬──────────┘
            │
            ▼
 ┌─────────────────────┐
 │     Recognition      │  ← OCR (Text) + CNN (Handwritten Digits)
 └──────────┬──────────┘
            │
            ▼
 ┌─────────────────────┐
 │     Validation       │  ← Range Check, Total Calculation, Error Handling
 └──────────┬──────────┘
            │
            ▼
 ┌─────────────────────┐
 │   Excel Generation   │
 └──────────┬──────────┘
            │
            ▼
 ┌─────────────────────┐
 │     Excel Output     │
 └─────────────────────┘
```

---

### Data Flow Diagrams

**Level 0 — High Level Overview**

<img src="screenshots/dfd_level0.png" alt="DFD Level 0" width="400"/>

---

**Level 1 — Internal Process Flow**

<img src="screenshots/dfd_level1.png" alt="DFD Level 1" width="500"/>

---

**Level 2 — Detailed Module Breakdown**

<img src="screenshots/dfd_level2.png" alt="DFD Level 2" width="600"/>

---

## 📁 Project Structure

```
Mark-UP/
│
├── ImagePreprocessing.py    # Grayscale, noise removal, adaptive thresholding
├── Segmentation.py          # Contour detection, ROI extraction
├── Ocr.py                   # Tesseract OCR for text extraction
├── cnn.py                   # CNN model for handwritten digit recognition
├── Excel.py                 # Excel generation using Pandas
├── app.py                   # Main application entry point
│
├── models/                  # Saved model weights
├── datasets/                # MNIST, EMNIST, IAM dataset references
├── screenshots/             # All figures and screenshots
│   ├── ui.png
│   ├── excel.png
│   ├── system_architecture.png
│   ├── dfd_level0.png
│   ├── dfd_level1.png
│   ├── dfd_level2.png
│   ├── code_preprocessing.png
│   ├── code_segmentation.png
│   ├── code_ocr.png
│   ├── code_cnn.png
│   └── code_excel.png
│
├── requirements.txt
└── README.md
```

---

## ⚙️ Installation

### Prerequisites

- Python 3.10+
- Tesseract OCR → [Installation Guide](https://github.com/tesseract-ocr/tesseract)
- CUDA 11.8+ *(optional, for GPU acceleration)*

### Steps

```bash
# 1. Clone the repository
git clone https://github.com/Ryan-Jigo/Mark-UP.git
cd Mark-UP

# 2. Create a virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt
```

### requirements.txt

```
torch>=2.0
torchvision>=0.15
tensorflow>=2.0
opencv-python>=4.8
numpy>=1.24
pandas>=1.5
pytesseract
openpyxl
```

---

## 🚀 Usage

```bash
python app.py
```

1. Open the application in your browser
2. Click **Upload Answer Sheets** and select your images (JPG, PNG, PDF)
3. Click **Extract All Sheets**
4. Download the generated `.xlsx` file instantly

---

## 🔬 Code Walkthrough

### 1. Preprocessing

<img src="screenshots/code_preprocessing.png" alt="Preprocessing Code" width="650"/>

```python
def preprocess_image(path):
    img = cv2.imread(path)
    gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
    blur = cv2.GaussianBlur(gray, (5,5), 0)
    thresh = cv2.adaptiveThreshold(
        blur, 255,
        cv2.ADAPTIVE_THRESH_GAUSSIAN_C,
        cv2.THRESH_BINARY_INV,
        11, 2
    )
    return thresh
```

---

### 2. Segmentation

<img src="screenshots/code_segmentation.png" alt="Segmentation Code" width="650"/>

```python
def segment_table(thresh):
    contours, _ = cv2.findContours(
        thresh, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE
    )
    rois = []
    for cnt in contours:
        x, y, w, h = cv2.boundingRect(cnt)
        if w > 50 and h > 20:
            roi = thresh[y:y+h, x:x+w]
            rois.append(roi)
    return rois
```

---

### 3. OCR Extraction

<img src="screenshots/code_ocr.png" alt="OCR Code" width="650"/>

```python
def extract_text(image):
    config = '--psm 6'
    text = pytesseract.image_to_string(image, config=config)
    return text
```

---

### 4. CNN Model

<img src="screenshots/code_cnn.png" alt="CNN Code" width="650"/>

---

### 5. Excel Generation

<img src="screenshots/code_excel.png" alt="Excel Generation Code" width="650"/>

```python
def save_to_excel(data):
    df = pd.DataFrame(data)
    df.to_excel("output.xlsx", index=False)
```

---

## 📊 Results

### Training Performance

| Dataset | Type | Accuracy |
|---------|------|----------|
| MNIST | Handwritten digits (0–9) | **98.5%** |
| EMNIST | Printed letters and digits | **94.2%** |
| IAM | Handwritten words/sentences | **82.6%** |

### Threshold Tuning

| Threshold | Precision | Recall | F1 Score |
|-----------|-----------|--------|----------|
| 0.30 | 0.80 | 0.81 | 0.89 |
| 0.40 | 0.82 | 0.83 | 0.82 |
| **0.50** | **0.84** | **0.85** | **0.85** ✅ |
| 0.60 | 0.52 | 0.80 | 0.91 |

### Test Set Performance

| Metric | Value |
|--------|-------|
| Accuracy | **87.93%** |
| Error Rate | 12.07% |
| Processing Time | **~1 sec/script** |
| Recognition Method | OCR + CNN |

### Factors Affecting Accuracy

| Factor | Impact |
|--------|--------|
| ✅ Good handwriting | High accuracy |
| ⚠️ Poor lighting | Reduces accuracy |
| ⚠️ Blurred images | Causes errors |
| ⚠️ Ink variation | Affects OCR detection |

### Comparison with Base Paper

| Aspect | Base Paper | MARK-UP |
|--------|------------|---------|
| Technique | OCR + CNN | OCR + CNN + Preprocessing |
| Accuracy | ~80.9% | ~80–82% |
| Automation | Partial | **Fully automated** |
| Output | Marks only | **Excel + structured data** |
| Scalability | Medium | **High** |
| Error Handling | Limited | **Improved validation** |

---

## 🔧 System Requirements

### Server

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| CPU | Intel i5 / Ryzen 5 | Intel i7 / Ryzen 7 |
| RAM | 8 GB | 16 GB |
| Storage | 256 GB SSD | 512 GB SSD |
| GPU | None (CPU only) | NVIDIA 4GB+ VRAM |
| OS | Windows 10 / Ubuntu 20.04 | Windows 11 / Ubuntu 22.04 |

### Client

| Component | Requirement |
|-----------|-------------|
| Browser | Chrome / Firefox / Edge (latest) |
| RAM | 4 GB minimum |
| Display | 1280 × 720 minimum |
| Input | Scanner / Mobile Camera |

---

## 🔮 Future Scope

- [ ] Cursive handwriting support
- [ ] Mobile application for on-the-go scanning
- [ ] Cloud-based real-time processing
- [ ] AI-based answer content evaluation
- [ ] Multi-language support
- [ ] Model optimization for lower computational requirements
- [ ] Integration with Learning Management Systems (LMS)

---

## 👥 Team

Developed as **Mini Project ADD334** for the degree of
**B.Tech Computer Science and Engineering (Artificial Intelligence)**
at **Muthoot Institute of Technology and Science, Kochi**
*(Affiliated to APJ Abdul Kalam Technological University)*

| Name | Register Number |
|------|----------------|
| Muhammad Abdulla | MUT23CA048 |
| Ryan Jigo | MUT23CA062 |
| SooryaPrasad | MUT23CA064 |
| Varun S | MUT23CA071 |

**Project Guide:** Ms. Divya K S *(Asst. Professor, Dept. of AI&DS)*

**Project Coordinators:** Mr. Sumesh M S & Ms. Divya K S

**Head of Department:** Dr. Cerene Mariam Abraham *(Associate Professor)*

Academic Year: **2025–26**

---

---

<div align="center">

Made with ❤️ by Team MARK-UP | MITS Kochi 🎓

*Department of Artificial Intelligence and Data Science*

</div>
