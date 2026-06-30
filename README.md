# Detecting Web Attacks with End-to-End Deep Learning

This project provides a desktop GUI for detecting web attacks using machine learning and deep learning models. The application loads a web attack dataset, preprocesses categorical fields, trains multiple classifiers, and displays evaluation metrics such as precision, recall, F-score, and accuracy.

## Features

- Tkinter-based graphical user interface
- Dataset upload from the `dataset` folder
- Web attack classification using:
  - Support Vector Machine
  - Naive Bayes
  - Autoencoder-based neural network
  - LSTM neural network
  - Quantum SVM using Qiskit Machine Learning
- Metric comparison graphs for precision, recall, and F-score

## Project Structure

```text
.
├── WebAttack.py
├── run.bat
├── requirement.txt
├── dataset/
│   └── rsmt_traces_dataset.txt
├── Detecting web attacks with end-to-end deep learning.docx
└── Extension_screens.docx
```

## Requirements

Install Python dependencies before running the project. The original requirement file includes Qiskit Machine Learning:

```bash
pip install qiskit-machine-learning
```

The code also imports packages such as:

```bash
pip install numpy pandas scikit-learn matplotlib keras tensorflow qiskit
```

Depending on your Python version, Qiskit and TensorFlow compatibility may require using a virtual environment with supported package versions.

## How to Run

Clone the repository:

```bash
git clone https://github.com/aksharareddy-cmyk/Detecting-Web-Attacks-with-End-to-End-Deep-Learning.git
cd Detecting-Web-Attacks-with-End-to-End-Deep-Learning
```

Install dependencies:

```bash
pip install -r requirement.txt
pip install numpy pandas scikit-learn matplotlib keras tensorflow qiskit
```

Run the application:

```bash
python WebAttack.py
```

On Windows, you can also run:

```bat
run.bat
```

## Dataset

The sample dataset is included at:

```text
dataset/rsmt_traces_dataset.txt
```

Use the GUI's upload option to select the dataset file before generating models or running algorithms.

## Output

The application displays model results inside the GUI and can generate comparison graphs for:

- Precision
- Recall
- F-score

## Notes

- This is a research/academic project and may require dependency adjustments on newer Python environments.
- The GUI uses Tkinter, so run it in an environment with desktop display support.
