# 🛒 E-Commerce App

Welcome to the E-Commerce App! This is a full-featured MERN stack application that lets users browse products, manage their cart, make payments, and allows admins to manage the store with a secure dashboard.

---

## ✨ Features

### For Users
- Register and log in securely (JWT authentication)
- Browse products by category, brand, or search
- Add products to cart and checkout
- Online payment integration
- View order history

### For Admins
- Secure admin dashboard
- Create, update, and delete products and categories
- Manage users and orders

---

## 🧱 Tech Stack

| Frontend      | Backend        | Database |
|---------------|---------------|----------|
| React         | Node.js       | MongoDB  |
| React Router  | Express.js    | Mongoose |
| Axios         | JWT Auth      |          |
| Tailwind/CSS  | Bcrypt, dotenv|          |

---

## ⚡ Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) (v16 or above recommended)
- [MongoDB](https://www.mongodb.com/) (local or Atlas)

### 1. Clone the Repository
```bash
git clone <your-repo-url>
cd e-com-app
```

### 2. Install Dependencies
#### Backend
```bash
npm install
```
#### Frontend
```bash
cd client
npm install
cd ..
```

### 3. Environment Variables
Create a `.env` file in the root directory with the following (example):
```
MONGO_URL=mongodb://localhost:27017/ecom-app
PORT=8080
DEV_MODE=development
JWT_SECRET=your_jwt_secret
BRAINTREE_MERCHANT_ID=your_braintree_merchant_id
BRAINTREE_PUBLIC_KEY=your_braintree_public_key
BRAINTREE_PRIVATE_KEY=your_braintree_private_key
```

> **Note:** You may need to set up similar environment variables for the frontend if required (see `/client`).

### 4. Running the App

#### Development (Hot Reload for Both Backend & Frontend)
```bash
npm run dev
```
- This will start both the backend (on port 8080) and frontend (on port 5173 by default) concurrently.

#### Production
- **Backend:**
  ```bash
  npm start
  ```
- **Frontend:**
  ```bash
  cd client
  npm run build
  npm run preview
  ```

### 5. Accessing the App
- Frontend: [http://localhost:5173](http://localhost:5173)
- Backend API: [http://localhost:8080/api/v1](http://localhost:8080/api/v1)

---

## 🛠️ Troubleshooting
- Make sure MongoDB is running and accessible.
- Check your `.env` variables for typos or missing values.
- If ports are in use, change them in `.env` or `package.json` scripts.
- For Windows users, use `set VAR=VALUE` to set environment variables in PowerShell.

---





