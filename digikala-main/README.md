# 🛒 Digikala Clone – Django Shopping Platform

A simple and functional shopping website built with **Django (Python)** on the backend and **Bootstrap** on the frontend.

---

## ✨ Features

* User authentication (signup, login, logout)
* Product listing and categories
* Shopping cart and order management
* Responsive design with **Bootstrap**

---

## ⚙️ Tech Stack

* **Backend:** Django (Python)
* **Frontend:** HTML, CSS, Bootstrap
* **Database:** SQLite (default) – can be replaced with PostgreSQL/MySQL

---

## 📥 Installation & Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/imrrobat/digikala.git
   cd digikala
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv venv
   # On Linux/Mac
   source venv/bin/activate
   # On Windows
   .\venv\Scripts\activate
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Run migrations:

   ```bash
   python manage.py migrate
   ```

5. Create a superuser (for the admin panel):

   ```bash
   python manage.py createsuperuser
   ```

6. Start the development server:

   ```bash
   python manage.py runserver
   ```

   Then open: [http://localhost:8000](http://localhost:8000)


