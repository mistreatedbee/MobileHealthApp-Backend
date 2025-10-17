# MobileHealthApp-Backend
The Backend of the App

# 🩺 Mobile Health Backend API

The **Mobile Health Backend** powers the [Mobile Health App](https://github.com/<your-username>/mobile-health).  
It provides a secure RESTful API for user authentication, role-based access, and healthcare management (patients, healthcare workers, and admins).

Built with **Node.js**, **Express.js**, and **MongoDB**, this backend ensures scalability, maintainability, and integration readiness for mobile and web applications.

---

## ⚙️ Key Features

- 🔐 **User Authentication & Authorization**
  - Register, Login, Forgot Password
  - JSON Web Token (JWT) Authentication
  - Role-based access: Patient, Worker, Admin

- 📅 **Appointment Management**
  - Create, cancel, and list appointments
  - Fetch provider availability
  - Track booking status (`booked`, `cancelled`, `completed`)

- 💊 **Prescriptions & Health Records**
  - Issue and fetch prescriptions
  - Link to patients and workers securely

- 🧠 **Smart Data Structure**
  - Scalable MongoDB schema
  - Lightweight and fast REST responses

- 🌍 **API-Ready for Mobile & Web**
  - Consumed by React Native (Expo) frontend
  - CORS enabled for cross-platform use

---

## 🧰 Tech Stack

| Layer | Technology |
|-------|-------------|
| Runtime | Node.js |
| Framework | Express.js |
| Database | MongoDB + Mongoose |
| Authentication | JWT + bcrypt |
| Environment | dotenv |
| Validation | express-validator |
| Logging | morgan |
| Deployment | Render / Railway / Vercel / Heroku (your choice) |

---


## 🚀 Getting Started

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/<mistreatedbee>/mobile-health-backend.git
cd mobile-health-backend
````

### 2️⃣ Install Dependencies

```bash
npm install
```

### 4️⃣ Start the Server

For development:

```bash
npm run dev
```

For production:

```bash
npm start
```

### 5️⃣ Test the API

Once running, visit:

* Local: `http://localhost:3000/api`
* Example: `http://localhost:3000/api/auth/login`

---

## 🔗 API Endpoints Overview

### 👤 Auth Routes

| Method | Endpoint                    | Description            |
| :----: | :-------------------------- | :--------------------- |
| `POST` | `/api/auth/signup`          | Register new user      |
| `POST` | `/api/auth/login`           | Login user             |
| `POST` | `/api/auth/forgot-password` | Request password reset |

### 🧍 Users

|  Method | Endpoint              | Description                   |
| :-----: | :-------------------- | :---------------------------- |
|  `GET`  | `/api/users`          | Get all users (Admin only)    |
| `PATCH` | `/api/users/:id/role` | Update user role (Admin only) |

### 📅 Appointments

|  Method | Endpoint                          | Description                 |
| :-----: | :-------------------------------- | :-------------------------- |
|  `GET`  | `/api/appointments/:userId/:role` | Fetch appointments for user |
|  `POST` | `/api/appointments`               | Create appointment          |
| `PATCH` | `/api/appointments/:id/cancel`    | Cancel appointment          |

### 💊 Prescriptions

| Method | Endpoint                           | Description            |
| :----: | :--------------------------------- | :--------------------- |
|  `GET` | `/api/prescriptions/:userId/:role` | Get prescriptions      |
| `POST` | `/api/prescriptions`               | Issue new prescription |

---

## 🧪 Testing

You can use **Postman** or **cURL** to test endpoints.

Example login request:

```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "patient@health.com", "password": "password"}'
```

---

## 📦 Deployment

You can deploy this backend easily using:

* [Render](https://render.com)
* [Railway](https://railway.app)
* [Vercel](https://vercel.com)
* [Heroku](https://heroku.com)

Make sure to:

1. Add your environment variables under “Settings → Environment”.
2. Set the **start command**:

   ```bash
   npm start
   ```

---

## 🛠 Development Scripts

| Script         | Description                         |
| -------------- | ----------------------------------- |
| `npm run dev`  | Run with Nodemon                    |
| `npm start`    | Run production server               |


---

## 👥 Contributors

| Name            | Role             | Contact                                         |
| --------------- | ---------------- | ----------------------------------------------- |
| [Ashley Mashigo]     | Lead Developer   | [ashleymash013@gmail.com]        |
| [MobilbeHealthApp] | Backend Engineer | [theteam@email.com] |

---

## 📜 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

### 💬 Quote

> *"Building smarter, more connected healthcare — one API at a time."*

