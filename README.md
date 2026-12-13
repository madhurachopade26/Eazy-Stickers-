# Eazy Stickers – Full-Stack E-Commerce Web Application

## Project Overview
Eazy Stickers is a full-stack e-commerce web application developed using React.js and Spring Boot. It provides a platform for users to explore products and interact with the application through a responsive user interface.

## Technologies Used

**Frontend**
- React.js
- JavaScript
- Tailwind CSS
- Vite
- Axios

**Backend**
- Java
- Spring Boot
- Spring Data JPA
- Hibernate
- Spring Security
- REST APIs

**Database**
- MySQL

## Key Features
- Product listing and product details
- User registration and login
- JWT-based authentication
- Role-based authorization
- Shopping cart functionality
- User profile management
- Responsive user interface

## Project Structure

```text
Eazy-Stickers/
├── eazystore/       # Spring Boot backend
├── eazystore-ui/    # React frontend
└── README.md
```

## Application Architecture

The React frontend communicates with the Spring Boot backend through REST APIs using Axios. The backend handles business logic, authentication, and database operations using Spring Data JPA and MySQL.

## How to Run the Project

**Backend**
1. Open the `eazystore` folder in IntelliJ IDEA.
2. Configure your MySQL database settings in `application.properties`.
3. Run the Spring Boot application.

**Frontend**
1. Open the `eazystore-ui` folder in VS Code.
2. Install dependencies:

```bash
npm install
```

3. Configure the backend API URL using the frontend environment configuration.
4. Start the application:

```bash
npm run dev
```

## Future Enhancements
- Complete the checkout process.
- Add payment gateway integration.
- Improve product search and filtering.
