# 🍕 Pizza Point — Online Food Ordering System

![React](https://img.shields.io/badge/React-Frontend-61DAFB?logo=react)
![Node.js](https://img.shields.io/badge/Node.js-Backend-339933?logo=nodedotjs)
![Express.js](https://img.shields.io/badge/Express.js-API-000000?logo=express)
![MongoDB](https://img.shields.io/badge/MongoDB-Database-47A248?logo=mongodb)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-Styling-06B6D4?logo=tailwindcss)
![Status](https://img.shields.io/badge/Status-In_Development-orange)

## 📌 Project Overview

Pizza Point is a full-stack MERN-based online food ordering and restaurant management system designed to simplify the food ordering experience for customers and restaurant owners.

The platform allows customers to browse food items, customize pizzas, explore special deals, manage their shopping cart, and place orders without creating an account.

It also includes a dedicated admin dashboard designed to help restaurant owners receive customer orders, manage products, update prices, monitor sales, and control restaurant operations through a centralized interface.

## 🎯 Project Objectives

- Provide a simple and convenient online food ordering experience.
- Reduce manual restaurant order management.
- Allow customers to customize food items.
- Provide centralized product and menu management.
- Enable automatic customer order receiving.
- Maintain accurate order pricing and records.
- Provide a responsive and user-friendly interface.

## 🚀 Key Features

### Customer Website

- Modern and responsive home page
- Dynamic food menu
- Food category filtering
- Product search and sorting
- Pizza size selection
- Crust customization
- Extra toppings and add-ons
- Dynamic price calculation
- Special deals and combo meals
- Shopping cart management
- Persistent cart using LocalStorage
- Guest checkout without registration
- Home delivery and takeaway options
- Cash on Delivery
- Order confirmation with unique order ID

### Admin Dashboard

- Secure administrator authentication
- Dashboard overview and statistics
- Automatic new order receiving
- Order acceptance and rejection
- Order status management
- Product management
- Category management
- Special deals management
- Product pricing and availability control
- Sales and reports
- Printable order receipts
- Restaurant settings
- Admin profile management

### Backend and Database

- RESTful API architecture
- MongoDB database integration
- Mongoose database models
- Server-side price calculation
- Request validation
- JWT-based authentication
- Password hashing
- Protected admin endpoints
- Duplicate order prevention
- Centralized error handling

## 🛠️ Technologies Used

| Category | Technologies |
|---|---|
| Frontend | React.js, Vite |
| Styling | Tailwind CSS |
| Icons | Lucide React |
| Routing | React Router |
| State Management | React Context API |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| ODM | Mongoose |
| Authentication | JWT, bcryptjs |
| API Architecture | REST API |
| Development Tools | VS Code, Git, GitHub |

## 🏗️ System Architecture

Customer Website (React.js)
↓
REST API Communication
↓
Backend Server (Node.js + Express.js)
↓
MongoDB Database
↑
Protected Admin APIs
↑
Restaurant Admin Dashboard

## 📦 Main Modules

| Module | Description |
|---|---|
| Food Menu | Browse, search, and filter food items |
| Product Customization | Select pizza sizes, crusts, and toppings |
| Shopping Cart | Manage selected products and quantities |
| Checkout | Submit customer and delivery information |
| Order Management | Process and manage customer orders |
| Product Management | Create and update restaurant products |
| Category Management | Manage food categories |
| Deals Management | Manage special offers and combo meals |
| Reports & Analytics | Monitor restaurant sales and orders |
| Shop Settings | Manage delivery charges and restaurant information |

## 📂 Project Structure

```text
pizza-shop/
├── public/
│   └── images/
├── src/
│   ├── admin/
│   ├── assets/
│   ├── components/
│   ├── context/
│   ├── hooks/
│   ├── layouts/
│   ├── pages/
│   ├── services/
│   ├── utils/
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
├── backend/
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── middleware/
│   │   ├── services/
│   │   ├── validators/
│   │   └── utils/
│   ├── tests/
│   ├── .env.example
│   └── package.json
├── .gitignore
├── package.json
├── vite.config.js
└── README.md
```

## ⚙️ Installation and Setup

### Prerequisites

Make sure the following software is installed:

- Node.js
- npm
- MongoDB Community Server
- Git
- Visual Studio Code (optional)

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/pizza-point-mern.git
cd pizza-point-mern
```

### 2. Install Frontend Dependencies

```bash
npm install
```

### 3. Install Backend Dependencies

```bash
cd backend
npm install
```

### 4. Configure Backend Environment Variables

Create a `.env` file inside the backend directory using the provided `.env.example` configuration.

Example configuration:

```env
PORT=5000
NODE_ENV=development
MONGODB_URI=mongodb://127.0.0.1:27017/pizza_point
JWT_SECRET=your_secure_random_secret
JWT_EXPIRES_IN=8h
CLIENT_URL=http://localhost:5173
```

Never commit actual environment variables or secrets to GitHub.

### 5. Configure Frontend Environment Variables

Create a `.env` file in the frontend root directory.

```env
VITE_API_BASE_URL=http://localhost:5000/api/v1
```

### 6. Database Initialization

Ensure the MongoDB server is running.

Use the existing backend database seed script to initialize products, categories, deals, and shop settings.

Run `npm run` inside the backend directory to view the available initialization scripts.

### 7. Start the Backend Server

Open the first terminal:

```bash
cd backend
npm run dev
```

Backend URL:

http://localhost:5000

### 8. Start the Frontend Server

Open a separate terminal in the project root:

```bash
npm run dev
```

Frontend URL:

http://localhost:5173

## 🔐 Admin Panel

Access the restaurant admin panel at:

http://localhost:5173/admin/login

Create the administrator account using the backend admin initialization script and securely configure the administrator email and password.

Admin registration is not publicly available.

Never publish administrator passwords in the repository.

## 🔗 Application Routes

| Page | Route |
|---|---|
| Home | / |
| Food Menu | /menu |
| Special Deals | /deals |
| Contact | /contact |
| Shopping Cart | /cart |
| Checkout | /checkout |
| Order Confirmation | /order-confirmation |
| Admin Login | /admin/login |
| Admin Dashboard | /admin/dashboard |
| Live Orders | /admin/live-orders |
| Product Management | /admin/products |
| Order Management | /admin/orders |
| Categories | /admin/categories |
| Reports | /admin/reports |
| Shop Settings | /admin/settings |

## 🔄 Order Workflow

1. Customer explores the food menu.
2. Customer selects and customizes food items.
3. Selected products are added to the shopping cart.
4. Customer enters checkout information.
5. Backend validates the order and calculates prices.
6. Order is stored in MongoDB.
7. Administrator receives the new order.
8. Administrator confirms the order.
9. Restaurant prepares the food.
10. Order is delivered or collected by the customer.

## 🗄️ Database Collections

- Admins
- Categories
- Products
- Deals
- Orders
- ShopSettings

## 🛡️ Security Features

- Secure password hashing
- JWT-based authentication
- Protected administrator routes
- Server-side request validation
- Backend price verification
- Environment variable protection
- API rate limiting
- Restricted CORS configuration
- Duplicate order prevention
- Secure customer data handling

## 📸 Project Screenshots

Screenshots will be added for the following interfaces:

- Customer Home Page
- Food Menu
- Product Customization
- Shopping Cart
- Checkout Page
- Order Confirmation
- Admin Login
- Admin Dashboard
- Live Order Management
- Product Management

## 📊 Development Roadmap

- [x] Phase 01 — Project Setup and Website Layout
- [x] Phase 02 — Premium Home Page
- [x] Phase 03 — Food Menu and Product Customization
- [x] Phase 04 — Shopping Cart Management
- [x] Phase 05 — Checkout and Order Placement
- [x] Phase 06 — Backend and Database Integration
- [x] Phase 07 — Shop Admin Dashboard
- [ ] Phase 08 — Final Testing and Deployment

Development is ongoing. Administrator authentication and final end-to-end functionality require verification before production deployment.

## 🔮 Future Enhancements

- Online payment integration
- JazzCash and Easypaisa integration
- WhatsApp order notifications
- Customer order tracking
- Email and SMS notifications
- Advanced restaurant analytics
- Mobile application
- Cloud deployment

## 👨‍💻 Developer

**Qaswar Abbas**

BS Computer Science Student

Full-Stack Web Development Enthusiast

Passionate about developing modern, scalable, responsive, and user-friendly web applications using the MERN stack.

## 🌟 Project Vision

To simplify online food ordering and restaurant management through a modern, reliable, and user-friendly digital platform.

---

Developed by Qaswar Abbas.
