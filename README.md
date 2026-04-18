


# AI-Based Intelligent System for Skin Disease Detection and Healthcare Recommendation

## 📌 Project Overview

This project is a web-based intelligent system designed to detect common skin diseases from uploaded skin images using deep learning techniques. The system provides basic healthcare recommendations and helps users locate nearby dermatology services using location-based features.

The goal is to assist in **early identification of skin conditions** and demonstrate the **practical application of AI in healthcare**.




## 🛠️ Tech Stack

### Frontend

* React
* TypeScript
* HTML, CSS

### Backend

* FastAPI (Python)
* REST APIs

### Machine Learning

* Convolutional Neural Network (CNN)
* Image classification for skin disease detection
* Extensible design for future ensemble models

### Database & Storage

* Supabase (PostgreSQL)
* Supabase Object Storage (for images)

### External Services

* Google Maps API (nearby dermatology services)

---

## ⚙️ System Features

* Upload skin images through web interface
* AI-based disease prediction using CNN
* Basic healthcare recommendations
* Location-based dermatologist suggestions
* Secure backend API handling
* Clean and modular architecture

---

## 🧩 Project Architecture

```
Frontend (React + TypeScript)
        |
        | REST API
        |
Backend (FastAPI - Python)
        |
Machine Learning Model (CNN)
        |
Database & Storage (Supabase)
```

---

## 🚀 How to Run the Project

### 1️⃣ Backend Setup

```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload
```

### 2️⃣ Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

### 3️⃣ Environment Variables

Create a `.env` file and configure:

* Supabase credentials
* Google Maps API key

---

## 📈 Future Enhancements

* User authentication
* Multiple disease prediction models
* Improved recommendation system
* Mobile application support
* Payment & appointment booking integration

---

## 📚 Learning Outcomes

* Practical implementation of AI/ML in healthcare
* Full-stack development experience
* API integration and data handling
* Working with cloud databases and storage
* Team-based project workflow using Git

---

## 🙏 Acknowledgment

We would like to thank our mentors for their guidance and support throughout the development of this project.

---

