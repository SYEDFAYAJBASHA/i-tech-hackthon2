# Sensitive Information Masking Tool

This project is an **AI-powered redaction tool** that detects and masks sensitive information from images and text files.  
It uses **Tesseract OCR** for text extraction from images and **BERT Named Entity Recognition (NER)** for detecting sensitive entities like names, organizations, locations, emails, dates, and financial data.

---

## 🚀 Features
- **Image Processing:** Detects and masks sensitive text directly in images.
- **Text File Processing:** Scans `.txt` files and replaces sensitive words with `[REDACTED]`.
- **AI-Powered Detection:** Uses `dslim/bert-base-NER` for Named Entity Recognition.
- **Custom Regex Rules:** Identifies emails, dates, and numeric/financial data.
- **Interactive UI:** Powered by **Gradio** for easy file uploads and real-time results.
- **OCR Support:** Extracts text from `.png`, `.jpg`, and `.jpeg` files using Tesseract OCR.

---

## 📦 Installation

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>

pip install opencv-python pytesseract transformers pillow numpy gradio
sudo apt-get install tesseract-ocr -y

#🛠 How It Works

Image Files

OCR extracts text using Tesseract.

NER + Regex rules detect sensitive entities.

Sensitive text areas are black-boxed in the image.

Text Files

Text is read line by line.

Sensitive words are replaced with [REDACTED]

.

📜 Example Output

Original Image


Masked Output


Redaction Log Example:

Word: John, Reason: Contains PER entity
Word: 2024-12-05, Reason: Contains a date
Word: info@example.com, Reason: Contains an email address

⚡ Technologies Used

Python

OpenCV

Tesseract OCR

HuggingFace Transformers

Gradio

Pillow

NumPy

NumPy

📌 Future Improvements

Add support for PDF files.

Improve accuracy for multi-word entities.

Add user-selectable redaction styles (blur, hash, etc.).

Integrate GPU acceleration for faster NER processing.
