# 🌿 AYURCASE — AI-Powered Digital Healthcare Platform

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=venom&height=220&color=0:0F766E,50:14B8A6,100:84CC16&text=AYURCASE&fontColor=FFFFFF&fontSize=65&fontAlignY=45&animation=fadeIn&stroke=FFFFFF&strokeWidth=1" width="100%" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=19&duration=3000&pause=1000&color=14B8A6&center=true&vCenter=true&width=700&lines=Your+Digital+Healthcare+Companion;Smarter+Patient+Case+Management;AI-Powered+Health+Recommendations;Bridging+Healthcare+and+Technology" alt="Typing SVG" />

<br/>

**Simplifying Healthcare. Empowering Patients. Connecting Technology.**

<br/>

[![GitHub Repo](https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github)](https://github.com/DeveloperR0nit/AYURCASE)
[![Python](https://img.shields.io/badge/Python-Backend-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-Framework-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![JavaScript](https://img.shields.io/badge/JavaScript-Frontend-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

</div>

---

## 🌱 About AYURCASE

**AYURCASE** is an AI-powered digital healthcare platform designed to make healthcare interactions more accessible, organized, and efficient.

It combines modern web technologies with artificial intelligence to provide an integrated environment for patient management, appointment handling, and AI-assisted health recommendations.

The platform aims to simplify interactions between patients and healthcare services through an intuitive interface and intelligent digital assistance.

---

## 📸 Application Preview

<div align="center">

<table>
<tr>
<td width="50%">
<img src="./screenshots/landing.png" width="100%" alt="AYURCASE Screenshot 1" />
</td>
<td width="50%">
<img src="./screenshots/login.png" width="100%" alt="AYURCASE Screenshot 2" />
</td>
</tr>
<tr>
<td width="50%">
<img src="./screenshots/patient-home.png" width="100%" alt="AYURCASE Screenshot 3" />
</td>
<td width="50%">
<img src="./screenshots/ai.png" width="100%" alt="AYURCASE Screenshot 4" />
</td>
</tr>
<tr>
<td width="50%">
<img src="./screenshots/appointment.png" width="100%" alt="AYURCASE Screenshot 3" />
</td>
<td width="50%">
<img src="./screenshots/doctor.png" width="100%" alt="AYURCASE Screenshot 4" />
</td>
</tr>
</table>

</div>

---

## ✨ Key Features

<table>
<tr>
<td width="50%">

### 🤖 AI Health Assistant

- AI-powered health recommendations.
- Google Gemini API integration.
- Symptom-based information processing.
- Interactive AI response interface.

</td>
<td width="50%">

### 👤 User Management

- User account management.
- Patient information handling.
- Account-related operations.
- Welcome and account notification emails.

</td>
</tr>
<tr>
<td width="50%">

### 📅 Appointment Management

- Appointment handling.
- Appointment confirmation emails.
- Organized patient interactions.
- Digital appointment workflow.

</td>
<td width="50%">

### 📧 Email Integration

- Automated welcome emails.
- Appointment confirmation notifications.
- Account deletion notifications.
- Brevo transactional email integration.

</td>
</tr>
</table>

### 🎨 User Experience

- Clean and intuitive interface.
- Responsive web design.
- Interactive components.
- Easy navigation and accessibility.

---

## 🛠️ Tech Stack

<div align="center">

### Frontend

<img src="https://skillicons.dev/icons?i=html,css,js" />

### Backend

<img src="https://skillicons.dev/icons?i=python,flask" />

### Database

<img src="https://skillicons.dev/icons?i=sqlite" />

### AI & Email Services

<img src="https://img.shields.io/badge/Google-Gemini%20API-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" />
<img src="https://img.shields.io/badge/Brevo-Email%20API-0B996E?style=for-the-badge" />

### Development & Deployment

<img src="https://skillicons.dev/icons?i=git,github,vscode,render" />

</div>

| Technology        | Purpose                        |
| ----------------- | ------------------------------ |
| HTML5             | Webpage structure              |
| CSS3              | Styling and responsive layouts |
| JavaScript        | Frontend interactivity         |
| Python            | Backend development            |
| Flask             | REST API and server-side logic |
| SQLite            | Database management            |
| Google Gemini API | AI-powered recommendations     |
| Brevo API         | Transactional email services   |
| Gunicorn          | Production WSGI server         |
| Render            | Backend deployment             |

---

## ⚙️ How It Works

AYURCASE connects the frontend, backend, database, and external services to create an integrated healthcare experience.

```mermaid
flowchart TD
    A["🌐 User Interface"] --> B["⚡ JavaScript Frontend"]
    B --> C["🐍 Flask Backend"]
    C --> D[("🗄️ SQLite Database")]
    C --> E["🤖 Gemini AI API"]
    C --> F["📧 Brevo Email API"]
    E --> C
    F --> C
    C --> B
    B --> G["👤 User Receives Response"]

    style A fill:#0F766E,color:#fff
    style C fill:#115E59,color:#fff
    style E fill:#6D28D9,color:#fff
    style D fill:#334155,color:#fff
    style F fill:#047857,color:#fff
```

### Application Workflow

1. Users interact with the AYURCASE frontend.
2. The frontend communicates with the Flask backend through API requests.
3. The backend processes user information and manages database operations.
4. Gemini AI handles supported AI-powered recommendation requests.
5. Brevo handles transactional email delivery.
6. The backend returns the appropriate response to the frontend.

---

## 🚀 Getting Started

Follow these steps to run AYURCASE locally.

### 1. Clone the Repository

```bash
git clone https://github.com/DeveloperR0nit/AYURCASE.git
```

### 2. Navigate to the Project

```bash
cd AYURCASE
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**

```bash
venv\Scripts\activate
```

**macOS / Linux:**

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure Environment Variables

Create a `.env` file in the project root and configure your API credentials.

```env
GEMINI_API_KEY=your_gemini_api_key

BREVO_API_KEY=your_brevo_api_key
BREVO_FROM_EMAIL=your_email
BREVO_FROM_NAME=AYURCASE
```

**Important:** Never commit your `.env` file or expose private API credentials.

### 6. Start the Backend

```bash
python backend/app.py
```

The backend should be available at:

```text
http://127.0.0.1:5000
```

### 7. Launch the Frontend

Open `index.html` using VS Code Live Server or your preferred local development server.

---

## 📂 Project Structure

```text
AYURCASE/
│
├── backend/
│   ├── app.py
│   ├── email_service.py
│   └── ayurcase.db
│
├── assets/
│   └── screenshots/
│       ├── homepage.png
│       ├── ai-assistant.png
│       ├── appointments.png
│       └── dashboard.png
│
├── index.html
├── style.css
├── script.js
├── learn-data.js
├── site.webmanifest
│
├── .env
├── .gitignore
├── requirements.txt
└── README.md
```

---

## ☁️ Deployment

The AYURCASE backend is deployed using **Render**.

| Component          | Platform / Service |
| ------------------ | ------------------ |
| Backend Hosting    | Render             |
| Application Server | Gunicorn           |
| AI Integration     | Google Gemini API  |
| Email Service      | Brevo API          |
| Database           | SQLite             |

**Backend Deployment:**

[https://ayurcase-u601.onrender.com/](https://ayurcase-u601.onrender.com/)

---

## 🔐 Security Considerations

- Environment variables are used for sensitive API credentials.
- API credentials should never be exposed in frontend code.
- Backend endpoints handle server-side operations.
- User and patient information should be handled responsibly.

---

## ⚠️ Disclaimer

AYURCASE is a technology project intended to demonstrate digital healthcare management and AI-assisted health information features.

AI-generated recommendations are informational and must not be considered a substitute for professional medical advice, diagnosis, or treatment. Always consult a qualified healthcare professional for medical concerns.

---

## 🔮 Future Improvements

- [ ] Enhanced patient dashboard and analytics.
- [ ] Advanced appointment scheduling.
- [ ] Improved AI-powered healthcare assistance.
- [ ] Multilingual support.
- [ ] Enhanced patient record management.
- [ ] Additional security and privacy improvements.

---

## 👨‍💻 Developed By

<div align="center">

### Ronit Saha

**Developer | CSE Student | Tech Enthusiast**

[![GitHub](https://img.shields.io/badge/GitHub-DeveloperR0nit-181717?style=for-the-badge&logo=github)](https://github.com/DeveloperR0nit)

---

### 🌿 AYURCASE

_Making Healthcare Smarter, Simpler & More Accessible._

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F766E,50:14B8A6,100:84CC16&height=120&section=footer" width="100%" />

</div>
