# DeepFER - Facial Emotion Recognition

DeepFER is a computer vision project that utilizes Deep Learning to identify human emotions from facial expressions. Built with **TensorFlow** and **Keras**, the model is trained on grayscale images to classify faces into seven distinct emotional categories. The project also includes a web-based interface powered by **Gradio** for real-time predictions.

## Features

* **CNN Architecture**: A custom Convolutional Neural Network designed for efficient image classification.
* **Real-time Inference**: Integrated Gradio UI for easy drag-and-drop image testing.
* **Data Pipeline**: Automated data extraction and preprocessing (rescaling and grayscale conversion).
* **Optimized Performance**: Uses `tf.data` API with caching and prefetching for faster training.

---

## Dataset

The model is trained on a facial expression dataset (formatted for the FER-2013 standard) consisting of **48x48 pixel grayscale images**. The categories include:

1. Angry
2. Disgust
3. Fear
4. Happy
5. Neutral
6. Sad
7. Surprise

---

## Tech Stack

* **Language**: Python
* **Deep Learning**: TensorFlow, Keras
* **Data Visualization**: Matplotlib, Seaborn
* **UI Framework**: Gradio
* **Environment**: Google Colab / Jupyter Notebook

---

## Model Architecture

The model uses a Sequential approach with the following layers:

* **Input Layer**: $48 \times 48 \times 1$ (Grayscale)
* **Convolutional Layers**: Three `Conv2D` layers with ReLU activation for feature extraction.
* **Pooling**: `MaxPooling2D` layers to reduce spatial dimensions.
* **Regularization**: `Dropout(0.5)` to prevent overfitting.
* **Output**: `Dense` layer with **Softmax** activation for 7-class probability distribution.

## Results

The model achieves steady convergence over 20 epochs.

* **Training Accuracy**: ~61%
* **Validation Accuracy**: ~55%
* **Loss Function**: Sparse Categorical Crossentropy
* **Optimizer**: Adam

## 👤 Author

**Nagesh Sarode**

* GitHub: [@nageshsarode52](https://github.com/nageshsarode52)

Would you like me to add a section on how to improve the model accuracy using Transfer Learning?
