# 📝 BlogCenter — Full Stack Blog Application

A full-stack blog platform built with Django and Python, featuring user authentication, post management, and a clean responsive UI styled with Tailwind CSS. Deployed and live on PythonAnywhere.

**Live Demo → [vamshi.pythonanywhere.com](https://vamshi.pythonanywhere.com)**

<img width="1270" height="714" alt="blog1" src="https://github.com/user-attachments/assets/e62a9c20-5ed9-4ef6-b7f8-88250c45b3bf" />
<img width="1274" height="713" alt="blog2" src="https://github.com/user-attachments/assets/41f571bc-aa71-492c-b1b8-b48eea27b1d3" />
<img width="1272" height="716" alt="blog4" src="https://github.com/user-attachments/assets/68e3ccc1-5a25-4746-8190-319dc09d81bf" />
<img width="1275" height="716" alt="blog7" src="https://github.com/user-attachments/assets/3f5c4ad3-b1b2-4bfd-9328-ef198d338f34" />


---

## ✨ Features

- 🔐 **User Authentication** — Register, login, logout with Django's auth system
- ✍️ **Blog Posts** — Create, read, update, and delete blog posts (CRUD)
- 👤 **User Profiles** — Author-linked posts with profile management
- 🗂️ **Post Listing** — Paginated post feed with author and date info
- 📱 **Responsive UI** — Mobile-friendly layout built with Tailwind CSS
- 🔒 **Access Control** — Only post authors can edit or delete their content
- 🗄️ **Database** — SQLite with Django ORM for data management

---

## 🧰 Tech Stack

| Technology | Purpose |
|---|---|
| Python 3 | Core programming language |
| Django | Full-stack web framework (MVT architecture) |
| Django ORM | Database queries and schema management |
| SQLite | Relational database |
| Tailwind CSS | Utility-first responsive styling |
| Django Templates | Server-side HTML rendering |
| PythonAnywhere | Cloud deployment and hosting |

---

## 📁 Project Structure

```
Django_blog/
├── blog/                  # Main blog app
│   ├── models.py          # Post and Profile models
│   ├── views.py           # CRUD view logic
│   ├── urls.py            # URL routing
│   └── forms.py           # Django forms
├── blog_center/           # Project configuration
│   ├── settings.py        # App settings
│   └── urls.py            # Root URL config
├── templates/             # HTML templates (Django template engine)
├── static/css/            # Static assets
├── tailwind/              # Tailwind CSS config
├── manage.py              # Django management CLI
└── requirements.txt       # Python dependencies
```

---

## 🔌 Core URLs

```
GET    /                    — Home page, all blog posts
GET    /post/<id>/          — Single post detail view
GET    /post/create/        — Create new post (auth required)
GET    /post/<id>/update/   — Edit post (author only)
POST   /post/<id>/delete/   — Delete post (author only)
GET    /register/           — User registration
GET    /login/              — User login
GET    /profile/            — User profile
```

---

## ⚙️ Getting Started

### Prerequisites
- Python 3.8+
- pip

### Installation

```bash
# Clone the repository
git clone https://github.com/VamshivamcV/Django_blog.git
cd Django_blog

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run database migrations
python manage.py migrate

# Create superuser (optional)
python manage.py createsuperuser

# Start development server
python manage.py runserver
```

Open [http://localhost:8000](http://localhost:8000) in your browser.

---

## 🏗️ Key Implementation Highlights

**MVT Architecture**
Django's Model-View-Template pattern cleanly separates data logic (models), business logic (views), and presentation (templates) — making the codebase maintainable and structured.

**Django ORM**
All database operations use Django's ORM rather than raw SQL — ensuring type-safe queries, easy migrations, and clean model relationships between Users and Posts.

**Class-Based Views**
Used Django's built-in CBVs (CreateView, UpdateView, DeleteView, DetailView) for rapid, consistent CRUD implementation with built-in permission handling.

**Authentication & Authorisation**
Django's built-in auth system handles login, logout, registration, and session management. Custom mixins restrict post editing and deletion to the post's author only.

---

## 🌐 Other Projects

| Project | Tech | Live |
|---|---|---|
| [ShopNow E-Commerce](https://github.com/VamshivamcV/full-stack-Ecommerce) | React, Node.js, TypeScript, MongoDB | [Live ↗](https://vamshidev-ecommerce.vercel.app) |
| [E-Commerce Client](https://github.com/VamshivamcV/eCommerce_Client) | React 19, TypeScript, Redux Toolkit | [Live ↗](https://vamshidev-ecommerce.vercel.app) |
| [E-Commerce Server](https://github.com/VamshivamcV/eCommerce_Server) | Node.js, Express, TypeScript, MongoDB | [Live ↗](https://ecommerce-server-oh2g.onrender.com) |

---

## 📬 Connect with Me

- 💼 [LinkedIn](https://www.linkedin.com/in/vamshivuppunutula/)
- 🌐 [Portfolio](https://vamshidev.vercel.app/)
- 💻 [GitHub](https://github.com/VamshivamcV)
- 📧 vamshidev254@gmail.com

---

*Built by Vamshi Vuppunutula — Full Stack Developer*
