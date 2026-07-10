# Wanderlust
Wanderlust is a full-stack web application inspired by Airbnb, where users can explore travel destinations, create listings, write reviews, and manage their own properties.
This project is built using Node.js, Express.js, MongoDB, and EJS following the MVC architecture.
---

##  Live Demo
🔗 https://wanderlust-aw27.onrender.com
---

## Home Page
1)Login Page
2)Signup Page
3)Listing Details
4)Create Listing
---

## Features
- 🔐 User Authentication (Signup, Login, Logout)
- 🔑 Secure Password Hashing using Passport.js
- 🏠 Create New Listings
- ✏️ Edit Listings
- ❌ Delete Listings
- ⭐ Add Reviews & Ratings
- 🗑 Delete Reviews
- 👤 Authorization (Only Owner can Edit/Delete)
- 💬 Flash Messages
- 📱 Responsive UI using Bootstrap
- 🌐 MongoDB Atlas Database
- ☁️ Cloudinary Image Upload
- 🔒 Session Authentication

---

## Tech Stack
### Frontend
- HTML5
- CSS3
- Bootstrap 5
- JavaScript
- EJS

### Backend
- Node.js
- Express.js

### Database
- MongoDB Atlas
- Mongoose

### Authentication
- Passport.js
- Passport Local
- Passport Local Mongoose
- Express Session

### Image Storage
- Cloudinary
- Multer

## 📁 Project Structure

```text
Project1/
│── controllers/         # Business logic
│── init/                # Database initialization & seed data
│── models/              # Mongoose models
│── public/              # Static assets (CSS, JS, Images)
│── routes/              # Express routes
│── utils/               # Utility functions & custom error handling
│── views/               # EJS templates
│── .gitignore
│── app.js               # Main server file
│── cloudConfig.js       # Cloudinary configuration
│── middleware.js        # Authentication & validation middleware
│── schema.js            # Joi schemas for validation
│── package-lock.json
│── package.json         # Project dependencies
│── README.md
```




## What I Learned
- MVC Architecture
- RESTful Routing
- Authentication & Authorization
- MongoDB Relationships
- Session Management
- Image Upload using Cloudinary
- CRUD Operations
- Flash Messages
- Error Handling
- Deployment on Render

---
