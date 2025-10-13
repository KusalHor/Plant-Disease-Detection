Project Overview

Plant diseases can cause severe losses in agricultural productivity. This project aims to detect and classify plant diseases from leaf images using Convolutional Neural Networks (CNNs).
By analyzing the visual symptoms on leaves, the system helps farmers and researchers identify diseases early and take preventive actions efficiently.

Abstract

This project utilizes deep learning (CNN) techniques to identify different plant diseases through leaf images. A dataset containing healthy and diseased leaves of various crops was preprocessed and used to train the model. The model extracts features automatically, performs classification, and outputs the predicted disease name with confidence.
The application is built with Python, TensorFlow/Keras, OpenCV, and a web front-end powered by Flask/Streamlit for interactive prediction.

Objective

To develop a machine learning model capable of predicting plant diseases from leaf images.
To assist farmers in quick disease diagnosis, reducing crop loss and improving yield quality.
To provide an easy-to-use web interface for uploading leaf images and receiving instant results.

System Architecture

Dataset Collection – Gather images of healthy and diseased leaves.
Data Preprocessing – Resize, normalize, and augment images for better training.
Model Training – CNN model learns to identify disease patterns.
Prediction – The trained model predicts the class of a new leaf image.
Web Interface – User uploads a leaf image → Model predicts disease → Displays result.
