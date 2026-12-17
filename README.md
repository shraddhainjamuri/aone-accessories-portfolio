
# AOne Accessories — Full-Stack E-Commerce Platform

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Backend-339933?logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-5-000000?logo=express)
![MongoDB](https://img.shields.io/badge/MongoDB-Database-47A248?logo=mongodb&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?logo=tailwindcss&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)

## Project Overview

AOne Accessories is a full-stack e-commerce platform designed for a bike accessories business. The application combines a customer-facing storefront with backend APIs and an administrative dashboard for managing business operations.

The project follows a modular architecture with separate frontend and backend applications.

## Live Website

[Visit AOne Accessories](https://aoneaccessories.in/)


## Website Screenshots

### Homepage

![Homepage](./homepage%281%29.png)

![Homepage - Additional View](./homepage%282%29.png)

### Product Categories

![Product Categories](./categories.png)

### Shop and Product Listing

![Shop Page](./shop.png)


## Key Features

### Customer Module

- Product browsing and category-based navigation
- Individual product detail pages
- Shopping cart and checkout
- User registration and login
- Forgot password and password reset
- Order confirmation and order tracking

### Administration Module

- Dedicated admin dashboard
- Product and category management modules
- Order management module
- Customer enquiry management module
- Application settings management

### Backend Modules and Integrations

- REST API architecture using Express.js
- MongoDB data models using Mongoose
- JWT and bcrypt-based authentication libraries
- Google authentication library
- Razorpay payment integration library
- Cloudinary media storage library
- Multer file upload handling
- Nodemailer email services

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React, JavaScript, Vite |
| Styling | Tailwind CSS, Framer Motion |
| Navigation | React Router |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JWT, bcryptjs, Google Auth Library |
| Payments | Razorpay |
| Cloud Storage | Cloudinary |
| File Uploads | Multer |
| Email | Nodemailer |
| API Communication | Axios |
| Version Control | Git, GitHub |

## System Architecture

```mermaid
graph TD
    A[Customer / Admin] --> B[React Frontend]
    B --> C[Express REST APIs]
    C --> D[Controllers]
    D --> E[Mongoose Models]
    E --> F[(MongoDB)]
    D --> G[External Service Integrations]
    G --> H[Razorpay]
    G --> I[Cloudinary]
    G --> J[Nodemailer]
```

## Project Structure

```text
website/
├── bike-accessories-store/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── context/
│   │   ├── pages/
│   │   ├── utils/
│   │   └── App.jsx
│   ├── package.json
│   └── vite.config.js
│
└── server/
    ├── config/
    ├── controllers/
    ├── middleware/
    ├── models/
    ├── routes/
    ├── utils/
    ├── index.js
    └── package.json
```

## Database Models

- User
- Product
- Category
- Order
- Enquiry
- Settings

## Development Experience

This project provided practical exposure to:

- Full-stack web application development
- Frontend and backend integration
- REST API architecture
- Database modelling
- E-commerce application workflows
- Authentication and third-party service integrations
- Application deployment and maintenance

## Repository Information

This repository serves as a public technical showcase of the AOne Accessories project.

The original production repository remains private to protect business information, sensitive configurations and production credentials.

## Author

**Shraddha Injamuri**

B.Tech Artificial Intelligence Student

[GitHub Profile](https://github.com/shraddhainjamuri)
