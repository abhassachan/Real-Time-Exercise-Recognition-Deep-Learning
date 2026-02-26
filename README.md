\# Real-Time Exercise Recognition Deep Learning



A real-time computer vision system that recognizes bodyweight exercises from webcam input using MediaPipe Pose and a Random Forest classifier. The model is optimized for edge deployment and has been tested on Raspberry Pi for low-latency inference.


---


## Overview



This project builds an end-to-end pipeline for vision-based exercise recognition without requiring wearable sensors. Human pose landmarks are extracted using MediaPipe, converted into joint-angle features, and classified using a trained Random Forest model.



The system supports real-time prediction and is designed to be lightweight, interpretable, and deployable on resource-constrained devices.



---



\## Key Features



\- Real-time human pose detection using MediaPipe  

\- Joint-angle based feature engineering (32 angles)  

\- Random Forest classifier with high accuracy  

\- Edge deployment compatible (Raspberry Pi tested)  

\- Webcam-based live exercise prediction  

\- Lightweight classical ML approach (no heavy deep learning required)



---



\## Supported Exercises



The model is trained to recognize the following exercises:



\- Squats  

\- Pushups  

\- Lunges  

\- Planks  

\- Lateral Raises  

\- Shoulder Press  

\- Bicep Curls  

\- Leg Raises  



---



\## Model Performance



| Metric    | Value |

|----------|-------|

| Accuracy | ~98%  |

| Precision | >97% |

| Recall | >97% |

| F1 Score | 0.97–0.99 |



The model shows strong class separation, with minor confusion between exercises involving similar shoulder movements.



---



\## Project Structure

Exercise\_Recognition/

│

├── src/ # Core notebooks and scripts

├── models/ # Trained model artifacts

├── data/ # Sample dataset

├── results/ # Output images/results

├── requirements.txt # Python dependencies

├── README.md

└── .gitignore



---



\## Installation



Clone the repository:



```bash

git clone https://github.com/YOUR\_USERNAME/real-time-exercise-recognition.git

cd real-time-exercise-recognition



---



Install dependencies:

pip install -r requirements.txt



---



Methodology



1. Pose landmarks extracted using MediaPipe (33 keypoints)
2. 32 joint angles computed using cosine geometry
3. Features normalized using StandardScaler
4. Random Forest (100 estimators) trained on labeled dataset
5. Real-time inference performed using OpenCV webcam stream



This angle-based representation provides robustness to scale, lighting, and camera position.



---



Deployment



The trained pipeline has been successfully deployed on Raspberry Pi 4, demonstrating:



* Low latency inference
* No cloud dependency
* Edge-device compatibility
* Privacy-preserving local processing



---



Current Limitations



Some confusion may occur between exercises with similar joint patterns, such as:



* Lateral Raises vs Shoulder Press
* Pushups vs Burpees



Future improvements may include temporal modeling and form-correction feedback.



---



Future Work



* Repetition counting using temporal tracking
* Real-time form correction
* Streamlit or web dashboard
* Mobile deployment using TensorFlow Lite
* Larger and more diverse dataset



