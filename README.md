# UCAB 🚖

UCAB is a full-stack cab booking application built with the MERN stack.  
It includes user authentication, ride booking, fare estimation, and cab type selection with a modern React frontend and Express/MongoDB backend.

---

## Features

- User Registration & Login (JWT Authentication)
- Cab Type Selection
- Ride Fare Estimation
- Ride Booking API
- Protected Routes
- MongoDB Database Integration
- Responsive React Frontend
- REST API Backend

---

## Tech Stack

### Frontend
- React
- Vite
- React Router DOM
- Leaflet & React-Leaflet
- Lucide React

### Backend
- Node.js
- Express.js
- MongoDB & Mongoose
- JWT Authentication
- bcryptjs
- dotenv

---

## Project Structure

```bash
UCAB-main/
│
├── client/                 # React frontend
│   ├── src/
│   ├── public/
│   └── package.json
│
├── server/                 # Express backend
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   ├── config/
│   └── server.js
│
├── package.json
└── README.md
```

---

## Installation

### 1. Clone the Repository

```bash
git clone github.com/DivyanshiVerma312/UCAB
cd UCAB-main
```

---

### 2. Install Dependencies

Install dependencies for root, frontend, and backend:

```bash
npm run install:all
```

Or manually:

```bash
npm install
cd server && npm install
cd ../client && npm install
```

---

## Environment Variables

Create a `.env` file inside the `server/` directory.

Example:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
CLIENT_URL=http://localhost:5173
```

---

## Running the Project

### Start Frontend + Backend Together

```bash
npm run dev
```

### Run Backend Only

```bash
npm run server
```

### Run Frontend Only

```bash
npm run client
```

---

## API Endpoints

### Authentication

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Login user |

### Rides

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/rides` | Get user rides |
| POST | `/api/rides/book` | Book a ride |

### Cabs

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/cabs/types` | Get available cab types |
| POST | `/api/cabs/fare` | Calculate fare |

---

## Available Cab Types

- Economy
- Comfort
- Premium
- XL

---

## Security Notes

- Keep your `.env` file private.
- Never commit API keys or secrets to GitHub.
- Ensure `JWT_SECRET` is strong in production.

---

## Scripts

### Root

```bash
npm run dev
npm run server
npm run client
npm run install:all
```

### Frontend

```bash
npm run dev
npm run build
npm run preview
```

### Backend

```bash
npm run start
npm run dev
```

---

## Future Improvements

- Real-time driver tracking
- Payment gateway integration
- Google Maps integration
- Ride history dashboard
- Driver module
- Admin dashboard

---

## License

This project is for educational and learning purposes.

---

