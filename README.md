# Ipswich Retail - Full Stack E-commerce Application

A modern, production-ready e-commerce application built with React, Django, and Docker.

## 🏗️ Architecture

- **Frontend**: React 18 + TypeScript + Vite + Tailwind CSS + shadcn/ui
- **Backend**: Django 4.2 + Django REST Framework + PostgreSQL
- **Containerization**: Docker + Docker Compose
- **Cache**: Redis
- **Task Queue**: Celery

## 🚀 Quick Start

### Prerequisites
- Docker and Docker Compose
- Git

### 1. Clone and Setup
```bash
git clone <repository-url>
cd Shop
```

### 2. Start the Application
```bash
docker-compose up --build
```

This will start:
- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:8000
- **Admin Panel**: http://localhost:8000/admin
- **Database**: PostgreSQL on port 5432
- **Redis**: Redis on port 6379

### 3. Load Sample Data
```bash
docker-compose exec backend python manage.py load_sample_data
```

### 4. Access the Application
- **Store Frontend**: http://localhost:3000
- **Admin Panel**: http://localhost:8000/admin
  - Username: `admin`
  - Password: `admin123`

## 📁 Project Structure

```
Shop/
├── frontend/                 # React frontend
│   ├── src/
│   │   ├── components/      # Reusable UI components
│   │   ├── pages/          # Route components
│   │   ├── store/          # Zustand state management
│   │   ├── lib/            # Utilities and API client
│   │   └── types/          # TypeScript definitions
│   ├── Dockerfile
│   └── package.json
├── backend/                 # Django backend
│   ├── apps/
│   │   ├── core/           # Core functionality
│   │   ├── products/       # Product management
│   │   ├── orders/         # Order processing
│   │   └── customers/      # Customer management
│   ├── ipswich_retail/     # Django project settings
│   ├── Dockerfile
│   └── requirements.txt
└── docker-compose.yml      # Full stack orchestration
```

## 🛒 Features

### Frontend Features
- **Modern UI**: Professional design with dark/light mode
- **Product Catalog**: Advanced filtering, search, and pagination
- **Shopping Cart**: Persistent cart with localStorage
- **Checkout Process**: Complete form validation
- **Admin Panel**: Full CRUD operations for products, orders, customers
- **Responsive Design**: Mobile-first approach
- **Accessibility**: WCAG 2.1 AA compliant

### Backend Features
- **RESTful API**: Django REST Framework
- **Admin Interface**: Django admin with custom configurations
- **Database Models**: Products, Orders, Customers, Categories
- **Authentication**: Session and token-based auth
- **File Uploads**: Image handling for products
- **Caching**: Redis integration
- **Background Tasks**: Celery for async processing

## 🔧 Development

### Frontend Development
```bash
cd frontend
npm install
npm run dev
```

### Backend Development
```bash
cd backend
pip install -r requirements.txt
python manage.py runserver
```

### Database Migrations
```bash
docker-compose exec backend python manage.py makemigrations
docker-compose exec backend python manage.py migrate
```

### Create Superuser
```bash
docker-compose exec backend python manage.py createsuperuser
```

## 📊 API Endpoints

### Products
- `GET /api/products/` - List products with filtering
- `GET /api/products/{slug}/` - Product details
- `POST /api/products/` - Create product (admin)
- `PUT /api/products/{slug}/` - Update product (admin)

### Orders
- `GET /api/orders/` - List orders (admin)
- `POST /api/orders/` - Create order
- `GET /api/orders/{order_number}/` - Order details
- `GET /api/orders/dashboard/stats/` - Dashboard statistics

### Categories
- `GET /api/categories/` - List categories
- `POST /api/categories/` - Create category (admin)

### Customers
- `GET /api/customers/` - List customers (admin)
- `GET /api/customers/{email}/` - Customer details (admin)

## 🐳 Docker Services

- **frontend**: React development server
- **backend**: Django application
- **db**: PostgreSQL database
- **redis**: Redis cache and message broker
- **celery**: Background task worker
- **celery-beat**: Task scheduler

## 🔐 Environment Variables

Copy `backend/env.example` to `backend/.env` and configure:

```env
SECRET_KEY=your-secret-key
DEBUG=True
DB_HOST=db
DB_NAME=ipswich_retail
DB_USER=postgres
DB_PASSWORD=postgres
```

## 🚀 Production Deployment

1. Set `DEBUG=False` in environment variables
2. Configure proper `SECRET_KEY`
3. Set up proper database credentials
4. Configure static file serving
5. Set up SSL certificates
6. Configure email settings

## 📝 License

This project is licensed under the MIT License.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 🆘 Support

For support and questions:
- Check the documentation
- Review the code comments
- Create an issue on GitHub
