# Object_Detection_and_Visualization_with_Florence-2
This repository contains a Jupyter notebook that uses the Microsoft Florence-2 model for a computer vision task. The notebook demonstrates how to download and use the model to perform object detection, specifically on the Flickr Image Dataset, to identify and visualize bounding boxes around people and pets.

Prerequisites

    A Google Colab environment with GPU acceleration enabled.

    Access to a Google Drive account to store annotation files.

Dependencies

The following Python libraries are required to run the code. The notebook installs most of these automatically.

    roboflow

    tqdm

    opencv-python-headless

    transformers and accelerate

    torch and torchvision

    matplotlib

    kagglehub

    Pillow (PIL)

Execution

    Open the file in Google Colab.

    Run the first cell to mount your Google Drive.

    Execute the subsequent cells to install the necessary libraries and set up the environment.

    The notebook will automatically download the Flickr Image Dataset via kagglehub.

    Ensure that a file named annotations.json exists in your Google Drive at the path /content/drive/MyDrive/annotations.json. The notebook will count the number of person and pet annotations in this file.

    The final cells will demonstrate the visualization of bounding boxes by plotting bounding boxes on sample images from the dataset.
