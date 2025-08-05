# SafeFall - Fall Detection System for Elderly People

SafeFall is an intelligent fall detection system designed to monitor and detect falls among elderly individuals using machine learning techniques. This project focuses on enhancing safety and timely assistance for elderly people by analyzing sensor data effectively.

## Project Description

This repository contains the implementation of a fall detection model trained on sensor datasets. The model utilizes advanced deep learning architectures, including **Parallel CNN with Transformer layers**, to classify fall and non-fall activities from time-series data collected through accelerometers and gyroscopes.

## Features
- Detects fall events with high accuracy using sensor data.
- Preprocessed raw sensor readings for effective training.
- Implemented Parallel CNN and Transformer-based hybrid model for better performance.
- Visualizations for model performance and data analysis.
- Easy to extend with new data or different ML models.

## Technologies Used
- Python
- Jupyter Notebook
- NumPy, Pandas, Matplotlib, Seaborn
- Scikit-learn
- TensorFlow / Keras (Deep Learning)
- SisFall Dataset (for fall detection)

## Dataset
- **SisFall Dataset**: Contains sensor readings (accelerometer, gyroscope) for various physical activities and simulated fall events.

##  Model Highlights
- Parallel CNN layers for feature extraction.
- Transformer blocks for temporal sequence modeling.
- Multi-class classification approach for activity recognition.

## Future Improvements
- Real-time deployment on wearable devices.
- Optimize for low-power edge devices.
- Integration with alert systems for emergency responses.
