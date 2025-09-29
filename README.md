# 📱 SMS Chatbot (Flask)

A lightweight **Python Flask** application that responds to user messages with a simple reply.  
This can be used as the backend for an SMS chatbot or a basic API.

---

## 🚀 Features
- REST API with a single `/chat` endpoint  
- Accepts **POST** requests with JSON payload  
- Echoes the user’s message as a reply  
- Simple root (`/`) route for testing

---

## 🛠️ Tech Stack
- **Python 3.11.9**  
- **Flask 3.1.2**  
- **Werkzeug 3.1.3**

---

## 📂 Project Structure
```
.
├─ app.py            # Main Flask app
├─ requirements.txt  # Dependencies
└─ README.md         # Project documentation
```

---

## ⚡ Setup & Installation (Local)
1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/sms-chatbot.git
   cd sms-chatbot
   ```

2. **Create a virtual environment (optional but recommended)**
   ```bash
   python3 -m venv venv
   source venv/bin/activate   # Linux/Mac
   venv\Scripts\activate      # Windows
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

---

## ▶️ Running the App Locally
Start the Flask development server:
```bash
python app.py
```

The app will run on:
```
http://127.0.0.1:5000
```

---

## 💬 API Usage

**Endpoint:** `POST /chat`  
**Headers:** `Content-Type: application/json`  
**Body Example:**
```json
{
  "message": "Hello chatbot!"
}
```

**Sample Response:**
```json
{
  "reply": "You said: Hello chatbot!"
}
```

---

## 🌐 Deployment on Render

You can deploy this app to **Render** for free in just a few steps.

### 1️⃣ Prepare Your Repo
Make sure your repository contains:
- `app.py` (main Flask file)
- `requirements.txt` with:
  ```
  Flask==3.1.2
  Werkzeug==3.1.3
  ```

### 2️⃣ Create a New Web Service
1. Go to [Render](https://render.com/).
2. Click **New → Web Service**.
3. Connect your GitHub repo and choose the branch to deploy.

### 3️⃣ Configure the Service
- **Environment:** `Python`
- **Build Command:** *(leave blank, Render will use `pip install -r requirements.txt`)*
- **Start Command:**
  ```
  python app.py
  ```
- **Instance Type:** Free

### 4️⃣ Deploy
Click **Create Web Service** and wait for Render to build and deploy your app.  
You’ll get a live URL like:
```
https://your-app-name.onrender.com
```

### 5️⃣ Test Your API
Send a POST request to:
```
https://your-app-name.onrender.com/chat
```
with a JSON body:
```json
{"message": "Hello from Render!"}
```

---

## ⚡ Tips
- If you want to run on a specific port for Render, modify the `app.run()` in `app.py`:
  ```python
  import os
  app.run(host="0.0.0.0", port=int(os.environ.get("PORT", 5000)))
  ```
- Render automatically sets the `PORT` environment variable.

---

## 📄 License
This project is open-source under the [MIT License](LICENSE).
