# 🛒 E-Commerce Web Application

A full-stack e-commerce web application with a **React** storefront and a **Django REST Framework** backend, secured with **JWT authentication**.

![React](https://img.shields.io/badge/React_19-20232A?style=flat&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat&logo=django&logoColor=white)
![DRF](https://img.shields.io/badge/Django_REST-A30000?style=flat&logo=django&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat&logo=jsonwebtokens&logoColor=white)

## ✨ Features

- 🛍️ Product listing and product details pages, organised by category
- 🛒 Cart: add, remove and update item quantities
- 💳 Checkout and order creation
- 🔐 User signup and login with JWT access and refresh tokens
- 🚧 Protected checkout route using a `PrivateRouter` component
- 🌐 Global cart state with React Context API
- 📱 Responsive UI built with Tailwind CSS

## 🧱 Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 19, Vite, React Router, Tailwind CSS, Context API |
| Backend | Python, Django, Django REST Framework, SimpleJWT, django-cors-headers |
| Database | PostgreSQL |

## 📁 Project Structure

```
e-commerce/
├── backend/
│   ├── backend/        # Django settings & root URLs
│   ├── store/          # models, serializers, views, urls
│   └── manage.py
└── frontend/
    └── src/
        ├── components/ # Navbar, ProductCard, PrivateRouter
        ├── context/    # CartContext
        ├── pages/      # ProductList, ProductDetails, Cart, Checkout, Login, Signup
        └── utils/      # auth helpers
```

## 🗄️ Data Models

`Category` · `Product` · `UserProfile` · `Cart` · `Order` · `OrderItem`

## 🔌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/register/` | Register a new user |
| POST | `/token/` | Get JWT access & refresh tokens |
| POST | `/token/refresh/` | Refresh access token |
| GET | `/products/` | List products |
| GET | `/products/<id>/` | Product details |
| GET | `/categories/` | List categories |
| GET | `/cart/` | View cart |
| POST | `/cart/add/` | Add item to cart |
| POST | `/cart/remove/` | Remove item from cart |
| POST | `/cart/update/` | Update item quantity |
| POST | `/orders/create/` | Create an order |

## ⚙️ Getting Started

### Backend
```bash
cd backend
python -m venv venv
venv\Scripts\activate          # Windows  (source venv/bin/activate on macOS/Linux)
pip install django djangorestframework djangorestframework-simplejwt django-cors-headers psycopg2-binary pillow python-dotenv
python manage.py migrate
python manage.py runserver
```

### Frontend
```bash
cd frontend
npm install
npm run dev
```

## 👤 Author

**Mavilla Nithin Kumar** — [Portfolio](https://nithin0566.github.io/nithinmavilla/) · [LinkedIn](https://linkedin.com/in/mavillanithin) · [GitHub](https://github.com/Nithin0566)
