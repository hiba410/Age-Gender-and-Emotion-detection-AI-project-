# 🎭 Age, Gender, and Emotion Detection

This project is an AI-based application that can **detect age, gender, and emotions** from facial images using **Computer Vision** and **Deep Learning** techniques.  
It was developed during my **3rd semester** as part of my learning journey in AI and Machine Learning.

---

## 📌 Features
- 👶👩👨 **Age Detection** – Estimates the approximate age of a person.
- 🚹🚺 **Gender Detection** – Classifies the detected face as male or female.
- 😀😢😡 **Emotion Detection** – Identifies the person’s emotion (e.g., happy, sad, angry, surprised, neutral, etc.).
- 📷 **Real-Time Detection** – Works with live camera feed.

---

## 🛠️ Technologies Used
- **Python**
- **OpenCV** – For image processing and face detection.
- **TensorFlow / Keras** – For building and training deep learning models.
- **Pre-trained Models (CNNs)** – For accurate age, gender, and emotion recognition.
- **NumPy, Pandas, Matplotlib** – For data handling and visualization.

---

## 🚀 How It Works
1. Input is taken from a webcam.  
2. The system detects the face using **OpenCV Haar cascades** or **DNN models**.  
3. The cropped face is passed through pre-trained models for:
   - Age prediction  
   - Gender classification  
   - Emotion recognition  
4. Results are displayed in real time with labels on the detected face.


