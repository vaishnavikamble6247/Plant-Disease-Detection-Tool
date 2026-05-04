# 🌿 Plant Disease Detection Tool

A web-based application that detects plant diseases from uploaded images using Deep Learning. It allows users to upload plant leaf images and get real-time predictions with confidence scores

---

## 🚀 Features

- 📷 Upload plant leaf images  
- 🤖 Disease detection using CNN model  
- 📊 Displays prediction with confidence score  
- 🌐 Flask-based web interface  
- 💬 Chatbot for plant care advice  
- 🌍 Language translation support  
- 📱 Responsive design  

---

## 🛠️ Technologies Used

- **Frontend:** HTML, CSS, JavaScript  
- **Backend:** Flask (Python)  
- **Machine Learning:** TensorFlow, Keras  
- **Image Processing:** OpenCV  

---

## 🧠 How It Works

1. User uploads plant leaf image  
2. Image is preprocessed using OpenCV  
3. CNN model predicts disease  
4. Result + confidence score is displayed  

---

## 📂 Project Structure
Plant-Disease-Detection/
│── app.py
│── model/
│     └── model.h5
│── static/
│     └── style.css
│── templates/
│     └── index.html
│── requirements.txt

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the repository

```bash
git clone https://github.com/your-username/plant-disease-detection.git
cd plant-disease-detection
```

### 2️⃣ Create virtual environment
```bash
pyhon -m venv venv
source venv/bin/activate   # Linux/Mac
venv\Scripts\activate      # Windows
```

### 3️⃣ Install dependencies
```bash
pip install -r requirements.txt

flask==2.3.2
tensorflow==2.12.0
opencv-python==4.8.0.74
numpy==1.23.5
```

### 4️⃣ Run the application
```bash
python app.py
```

### 5️⃣ Open in browser
```bash
http://127.0.0.1:5000/
```
