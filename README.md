# Handwritten Digit Recognition using OpenCV

A computer vision project for **real-time handwritten digit recognition** using **Python and OpenCV**.

The system processes handwritten digit input from images or a live visual interface, performs image preprocessing, extracts the digit region, and predicts the corresponding numerical class from **0 to 9**.

---

## Project Overview

Handwritten Digit Recognition is a computer vision application designed to identify handwritten numerical digits automatically.

The project demonstrates the complete image-processing workflow required for handwritten character recognition, including:

* Image acquisition
* Grayscale conversion
* Image preprocessing
* Thresholding
* Noise reduction
* Contour detection
* Region-of-interest extraction
* Digit normalization
* Real-time digit recognition

The implementation is available as a Jupyter Notebook:

```text
RealTime_Digit_Recognition.ipynb
```

---

## Key Features

* Real-time handwritten digit recognition
* OpenCV-based image processing
* Handwritten digit localization
* Image thresholding and preprocessing
* Contour-based digit extraction
* Region of Interest (ROI) processing
* Numerical digit classification from **0–9**
* Interactive implementation using Jupyter Notebook

---

## Technology Stack

| Technology           | Purpose                                         |
| -------------------- | ----------------------------------------------- |
| **Python**           | Core programming language                       |
| **OpenCV**           | Image processing and computer vision            |
| **NumPy**            | Numerical and matrix operations                 |
| **Jupyter Notebook** | Development and experimentation environment     |
| **Computer Vision**  | Handwritten digit preprocessing and recognition |

---

## Recognition Pipeline

```text
Input Image / Handwritten Digit
             │
             ▼
      Image Acquisition
             │
             ▼
      Grayscale Conversion
             │
             ▼
      Image Preprocessing
             │
             ▼
   Thresholding / Binarization
             │
             ▼
      Contour Detection
             │
             ▼
 Region of Interest Extraction
             │
             ▼
   Image Resize / Normalization
             │
             ▼
      Digit Recognition
             │
             ▼
       Predicted Digit
           (0–9)
```

---

## Image Preprocessing

Image preprocessing is an important stage of handwritten digit recognition because handwritten input can contain variations in:

* Stroke thickness
* Writing style
* Digit position
* Image brightness
* Background noise
* Digit size

OpenCV-based preprocessing helps transform the raw handwritten image into a representation suitable for recognition.

Typical processing operations include:

```python
cv2.cvtColor()
cv2.threshold()
cv2.findContours()
cv2.resize()
```

---

## Contour Detection

Contours are used to identify the boundaries of handwritten digit regions within an image.

The detected contour can be converted into a bounding region using OpenCV:

```python
x, y, w, h = cv2.boundingRect(contour)
```

The corresponding digit Region of Interest can then be extracted:

```python
roi = image[y:y+h, x:x+w]
```

This allows the recognition pipeline to process only the relevant handwritten digit rather than the entire image.

---

## Digit Normalization

Before recognition, extracted digits can be resized into a consistent image dimension.

Example:

```python
digit = cv2.resize(roi, (28, 28))
```

Normalizing the digit dimensions helps ensure consistent input representation during recognition.

---

## Repository Structure

```text
Handwritten-digit-recognition/
│
├── RealTime_Digit_Recognition.ipynb
├── LICENSE
└── README.md
```

---

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/Gowthamsekar05/Handwritten-digit-recognition.git
```

### 2. Navigate to the Project

```bash
cd Handwritten-digit-recognition
```

### 3. Install Required Libraries

```bash
pip install opencv-python numpy jupyter
```

### 4. Start Jupyter Notebook

```bash
jupyter notebook
```

Open:

```text
RealTime_Digit_Recognition.ipynb
```

and execute the cells sequentially.

---

## Example Workflow

The recognition process can be represented as:

```text
Handwritten Input
      ↓
OpenCV Image Capture
      ↓
Grayscale Conversion
      ↓
Thresholding
      ↓
Contour Detection
      ↓
Digit ROI Extraction
      ↓
Image Normalization
      ↓
Digit Recognition
      ↓
Prediction
```

Example output:

```text
Detected Digit: 7
```

---

## Applications

Handwritten digit recognition can be applied in several areas, including:

* Digitized handwritten forms
* Postal-code recognition
* Bank cheque processing
* Examination-paper digitization
* Automated document processing
* Numerical data extraction
* Optical Character Recognition systems

---

## Learning Outcomes

This project demonstrates practical knowledge of:

* Computer Vision
* OpenCV
* Image preprocessing
* Grayscale transformation
* Image thresholding
* Contour detection
* Bounding-box extraction
* Region of Interest processing
* Image resizing
* Real-time visual processing
* Jupyter-based experimentation

---

## Future Improvements

The project can be further extended with:

* CNN-based digit classification
* MNIST-trained deep learning models
* Webcam-based continuous recognition
* Multiple-digit recognition
* Handwritten number sequence recognition
* Automatic segmentation of multiple digits
* Confidence-score visualization
* GUI-based digit drawing interface
* Model performance evaluation using accuracy, precision, recall, and F1-score

---

## Author

**Gowtham Sekar**

GitHub: [@Gowthamsekar05](https://github.com/Gowthamsekar05)

---

## License

This project is licensed under the **MIT License**.

See the [LICENSE](LICENSE) file for additional information.

---

## Repository

[Handwritten Digit Recognition](https://github.com/Gowthamsekar05/Handwritten-digit-recognition)
