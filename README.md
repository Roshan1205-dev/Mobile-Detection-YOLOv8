# Mobile Detection YOLOv8

## Description
This project implements a real-time mobile phone detection system using YOLOv8. A custom dataset was annotated using Roboflow and used to train a YOLOv8s model on Google Colab with GPU acceleration. The trained model (best.pt) is then deployed locally for image and real-time webcam-based detection.

The project demonstrates an end-to-end pipeline including dataset preparation, model training, evaluation, and deployment on a local system.

## Screenshots
> Note: Screenshots will be added here.

## Setup & Installation
1. Clone the repository:
   cd repo-name  

2. Create a virtual environment:
   python -m venv yoloenv  

3. Activate the environment:
   Windows:
   yoloenv\Scripts\activate  

4. Install dependencies:
   pip install -r requirements.txt  

5. Place your trained model file (`best.pt`) inside the project folder.

## Usage

- Run real-time detection using webcam:
  python run_webcam.py  

