# Facial Emotion, Age & Gender Detector

<p>
  <img src="https://img.shields.io/badge/Python-0B1221?style=flat-square&logo=python&logoColor=22D3EE" alt="Python" />
  <img src="https://img.shields.io/badge/DeepFace-0B1221?style=flat-square&logo=tensorflow&logoColor=3B82F6" alt="DeepFace" />
  <img src="https://img.shields.io/badge/OpenCV-0B1221?style=flat-square&logo=opencv&logoColor=8B5CF6" alt="OpenCV" />
  <img src="https://img.shields.io/badge/Google%20Colab-0B1221?style=flat-square&logo=googlecolab&logoColor=FACC15" alt="Google Colab" />
</p>

## Project Overview

A computer vision notebook built for **Google Colab** that detects faces and estimates **emotion, approximate age, and gender** using pretrained **DeepFace** models and **OpenCV**. Users can run analysis on a live webcam capture, uploaded image files, or both, with annotated bounding boxes and Matplotlib visual outputs.

## Problem Statement

Analysing facial attributes interactively typically requires combining face detection, pretrained classification weights, image annotation, and accessible input handling. This notebook packages those steps into a straightforward menu-driven workflow.

## Features

- **Three Input Modes**:
  1. Live webcam capture (via Colab JavaScript `getUserMedia`).
  2. Multi-image file upload.
  3. Combined webcam capture followed by image upload.
- **Pretrained Multi-Attribute Inference**: Runs DeepFace (`0.0.95`) for `emotion`, `age`, and `gender` classification.
- **Visual Annotation**: Uses OpenCV to draw bounding boxes and label overlays alongside emoji status indicators (`happy`, `sad`, `angry`, `disgusted`, `fearful`, `neutral`, `surprised`).
- **Comparative Display**: Uses Matplotlib to render analysed output images cleanly inside the notebook.

## Tech Stack

- **Language**: Python
- **Computer Vision / DL**: DeepFace (`0.0.95`), OpenCV (`cv2`)
- **Visualisation**: Matplotlib
- **Environment**: Google Colab (`google.colab`, `IPython.display`)

## Project Structure

```text
Facail-emotion-detector/
├── mldl_project.ipynb    # Main Google Colab notebook with code & sample outputs
└── README.md
```

## How to Run (Google Colab Recommended)

1. Open [Google Colab](https://colab.research.google.com/).
2. Upload `mldl_project.ipynb` (or open directly from GitHub).
3. Run cells in order:
   - Cell 1 installs `deepface`.
   - Cell 2 defines the Colab webcam `take_photo()` helper.
   - Cell 3 initializes `analyze_image()` and downloads pretrained weights on first run.
   - Cell 4 prompts you to choose `1` (webcam), `2` (upload), or `3` (both).

> **Note**: On first inference, DeepFace downloads pretrained model weights (~1.08 GB total for age and gender models plus ~6 MB for emotion).

## Sample Recorded Notebook Output

Results captured directly from the executed Colab run saved inside `mldl_project.ipynb` (Option `3`):

| Input | Result |
| :--- | :--- |
| Webcam capture (`photo.jpg`) | No face detected |
| Uploaded image #1 | `Gender: Woman`, `Approx. Age: 29`, `Emotion: happy` |
| Uploaded image #2 | `Gender: Man`, `Approx. Age: 27`, `Emotion: neutral` |
| Uploaded image #3 | `Gender: Man`, `Approx. Age: 32`, `Emotion: happy` |

*No benchmark accuracy or ground-truth evaluation dataset was measured in this notebook — outputs reflect qualitative inference on individual sample images.*

## Limitations & Future Improvements

- **Colab Dependency**: `google.colab.files`, `google.colab.output.eval_js`, and `cv2_imshow` are Colab-specific; running locally requires replacing them with standard OpenCV `VideoCapture` / file paths.
- **No Quantitative Evaluation**: Benchmark predictions on a labelled validation set (e.g., FER-2013 or UTKFace) to measure accuracy and bias across demographics.
- **Repository Naming**: Consider renaming this repository from `Facail-emotion-detector` to `facial-emotion-detector` (GitHub automatically redirects the old URL).
- **Local App Interface**: Wrap the detector in a lightweight Streamlit or Gradio app for local demos.
- **Ethical Note**: Age, gender, and emotion predictions from pretrained models are approximate and sensitive to lighting, pose, and dataset bias.

## Author

**Shaik Rameez** — [GitHub @12205120](https://github.com/12205120)
