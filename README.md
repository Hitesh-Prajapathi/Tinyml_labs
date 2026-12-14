# TinyML Labs

A collection of hands-on labs exploring machine learning for resource-constrained devices. The work spans motion sensing, model quantization, keyword spotting, visual wake words, and ESP32-based inference.

## Labs

| Lab | Topic | Materials |
| --- | --- | --- |
| 1 & 2 | Payload safety classification using phone gyroscope data | [Notebook](lab_1%262/2548525_TinyML_Lab1%262.ipynb) |
| 3 | Human activity recognition and quantization analysis | [Notebook](lab_3/2548525_Lab_3_TinyML.ipynb) |
| 4 | Quantization-aware training and post-training quantization | [Notebook](lab_4/2548525_lab4_tinyMl%20%281%29.ipynb) |
| 5 | “Stop” keyword spotting with a DS-CNN | [Notebook](lab_5/2548525_lab5_tinyml.ipynb) |
| 6 | Teaching a phone to hear “Stop” | [Handout](lab_6/HITESH_KUMAR_Lab%206B%20%20Handout_%20Teach%20Your%20Phone%20to%20Hear%20_Stop_.docx) |
| 7 | Visual wake words with transfer learning | [Notebook](lab_7/2547525_Lab_7_Tinyml.ipynb) |
| 8 | “On” and “off” keyword spotting for ESP32 | [Notebook](lab_8/2548525_Lab8_tinyml.ipynb) |
| 9 | Webcam-to-ESP32 visual inference and scene observations | [Lab folder](lab_9/) |

The Lab 3 notebook is titled “Lab 2” internally. The folder names follow the lab organization in this repository.

## Getting started

Open a notebook in GitHub to inspect its code and saved output, or open it in Jupyter or Google Colab to run it. Follow the notebook cells for its specific dependencies, datasets and runtime instructions. Some exercises require sensor recordings, a microphone or ESP32 hardware.

Lab 9 includes a Python script that streams webcam frames to an ESP32 over serial and records observations. It requires Python, OpenCV, NumPy, PySerial, a webcam and a compatible ESP32 setup. Install the Python packages and inspect the available options with:

```bash
python -m pip install opencv-python numpy pyserial
python lab_9/laptop_camera.py --help
```

The [Lab 9 folder](lab_9/) also contains a demonstration video and an observations CSV. The CSV currently contains column headers without recorded observations.

## Repository layout

The default branch, `tinyml_christ`, collects the labs. Separate lab branches contain the corresponding lab work, and the folders on the default branch provide a single place to browse all materials.
