# 📝 QuizApp

[![Python](https://img.shields.io/badge/python-3.11-blue?logo=python&logoColor=white)](https://www.python.org/) 
[![Django](https://img.shields.io/badge/django-4.x-green?logo=django&logoColor=white)](https://www.djangoproject.com/) 
[![TailwindCSS](https://img.shields.io/badge/tailwindcss-3.x-blue?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/) 

A **modern, web-based Quiz Application** built with **Django** and **TailwindCSS**. Users can take quizzes, see their scores, and view a live leaderboard with all participants.  

---

## 🌟 Features

- ✅ Multiple-choice quizzes with real-time scoring  
- ✅ Personalized score page with motivational messages 
- ✅ Fully responsive and modern UI with TailwindCSS  
- ✅ Hover effects, shadows, and smooth animations for interactive experience  

## 🚀 Installation

 **1. Clone the repo**  
```bash
git clone https://github.com/your-username/quizapp.git
cd quizapp
```
**2. Create a virtual environment**
```bash
python -m venv venv
source venv/bin/activate   # Linux / Mac
venv\Scripts\activate      # Windows
```
**3. Apply migrations**
```bash
python manage.py migrate
```
**4. Create a superuser**
```bash
python manage.py createsuperuser
```
>The admin can create and update the quiz questions. So, this section is only for them who wants to do that.

**5. Run the development server**
```bash
python manage.py runserver
```
>Open `http://127.0.0.1:8000` in your browser.

## 📂 Project Structure
```csharp
quizapp/
├── quiz/
│   ├── templates/
│   │   ├── quiz.html
│   │   └── score.html
│   ├── models.py
│   ├── views.py
│   └── urls.py
├── quizapp/
│   ├── settings.py
│   └── urls.py
├── static/
├── manage.py
└── templates
     └── base.html
```
## 📝 Usage
- Anyone can create quiz questions through admin pannel

- Take quizzes with multiple-choice questions.

- Submit answers to see your score page.

## 🛡️ License
MIT License © 2025 Turjo