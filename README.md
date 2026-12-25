# 🏨 Wanderlust – Hotel Listing Web Application

Wanderlust is a full-stack hotel and accommodation listing web application inspired by Airbnb. It allows users to explore destinations, create and manage property listings, upload images, write reviews, and view property locations on an interactive map.

The application is developed using Node.js, Express.js, MongoDB, EJS, and Bootstrap, following the MVC architecture.

---

## ✨ Features

- **Browse Listings** – Explore available hotel and accommodation listings.
- **Search Functionality** – Search listings by title, location, and country.
- **User Authentication** – Register, log in, and log out securely.
- **Create Listings** – Add new property listings with details and images.
- **Edit & Delete Listings** – Manage your own listings.
- **Image Uploads** – Upload and manage listing images using Cloudinary.
- **Reviews & Ratings** – Add reviews and ratings to listings.
- **Interactive Maps** – View listing locations using Mapbox.
- **Responsive UI** – User-friendly interface built with Bootstrap.
- **Server-side Validation** – Validate listing and review data using Joi.
- **Custom Error Handling** – Handle application errors using custom middleware.

---

## 🛠 Tech Stack

### Frontend

- HTML5
- CSS3
- JavaScript
- Bootstrap
- EJS

### Backend

- Node.js
- Express.js

### Database

- MongoDB
- Mongoose

### Authentication & Validation

- Passport.js
- Express Session
- Joi
- Connect-Mongo

### Cloud & Maps

- Cloudinary – Image storage
- Mapbox – Interactive maps

### Tools

- Git
- GitHub
- VS Code
- EJS-Mate
- Method Override

---

## 📂 Folder Structure

```text
Wanderlust/
│
├── controllers/
├── init/
├── models/
├── public/
│   ├── css/
│   └── js/
├── routes/
├── utils/
├── views/
│   ├── includes/
│   ├── layouts/
│   ├── listings/
│   └── users/
│
├── app.js
├── cloudConfig.js
├── package.json
├── package-lock.json
├── schema.js
├── .gitignore
└── README.md
```

---

## 🚀 Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/patilsuhani/Wandarlust.git
```

### 2. Navigate to the project directory

```bash
cd Wandarlust
```

### 3. Install dependencies

```bash
npm install
```

### 4. Configure environment variables

Create a `.env` file in the root directory and configure the required environment variables for:

- MongoDB Atlas connection
- Session secret
- Mapbox access token
- Cloudinary credentials

**Note:** Refer to `app.js` and `cloudConfig.js` for the exact environment variable names.

Never upload your `.env` file or expose secret credentials on GitHub.

### 5. Start the application

```bash
node app.js
```

Or, if Nodemon is installed:

```bash
nodemon app.js
```

### 6. Open the application

```text
http://localhost:8080/listings
```

---

## 📚 Concepts Implemented

- MVC Architecture
- RESTful Routing
- CRUD Operations
- Express Middleware
- User Authentication and Authorization
- Session Management
- MongoDB and Mongoose
- EJS Templating
- Joi Validation
- Custom Error Handling
- Image Upload and Cloud Storage
- Search and Filtering
- Geolocation and Interactive Maps

---

## 👩‍💻 Author

**Suhani Patil**

GitHub: [patilsuhani](https://github.com/patilsuhani)

Project Repository: [Wanderlust](https://github.com/patilsuhani/Wandarlust)
