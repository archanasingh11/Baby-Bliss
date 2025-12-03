# BabyBliss - E-commerce Progressive Web App (PWA)

## Project Overview

BabyBliss is a modern, full-stack Progressive Web Application (PWA) for a baby products e-commerce store. It features:

- **Backend**: Node.js with Express and MongoDB, providing REST APIs for products, cart management, and push notifications.
- **Frontend**: React SPA with React Router, Axios, and Workbox-powered service worker for offline capability and push notifications.
- **Push Notifications**: Web Push API integration with VAPID keys enabling demo notifications.
- **PWA Features**: Installable app, caching strategies, offline usage.
- **Dockerized**: Backend, frontend, and MongoDB services orchestrated with Docker Compose for easy deployment.

---

## Features

- Product listing with images, descriptions, pricing, and stock info.
- Detailed product pages with add-to-cart functionality.
- User cart management with quantity update and item removal.
- Push notification subscription management and demo notification sending.
- Responsive UI supporting desktop and mobile devices.
- Offline support and caching for fast repeat visits.
- Environment variable configuration for secure and flexible deployment.

---

## Prerequisites

- **Docker** (v20+) & **Docker Compose** (v1.29+) installed on your machine
- Alternatively, **Node.js** (v16+) and **npm** installed for manual setup
- MongoDB instance (local or remote) if not using Docker Compose

---

## Installation & Setup

### Using Docker Compose (Recommended)

1. Clone the repository:

       git clone https://github.com/yourusername/babybliss.git
       cd babybliss

2. Generate VAPID keys for push notifications (if you don't have any):

       npx web-push generate-vapid-keys

3. Update `docker-compose.yml`:

   - Replace `VAPID_PUBLIC_KEY` and `VAPID_PRIVATE_KEY` values under the `backend` service.
   - Ensure `CLIENT_ORIGIN` matches the frontend URL (default http://localhost:3000).
   - Ensure `REACT_APP_API_URL` under `frontend` service points to backend URL (http://localhost:5000).

4. Start all services:

       docker-compose up --build

5. The backend API will be available at `http://localhost:5000`.
6. The frontend app will be available at `http://localhost:3000`.

---

### Manual Setup

#### Backend

1. Navigate to backend directory:

       cd backend

2. Copy `.env.example` to `.env` and fill in your environment variables:

       cp .env.example .env

3. Install dependencies:

       npm install

4. Start the backend server:

       npm run dev

   Backend API will run on `http://localhost:5000`.

#### Frontend

1. Navigate to frontend directory:

       cd frontend

2. Copy `.env.example` to `.env` and update `REACT_APP_API_URL` to backend URL, e.g.:

       REACT_APP_API_URL=http://localhost:5000

3. Install dependencies:

       npm install

4. Start development server:

       npm start

   Frontend app will run on `http://localhost:3000`.

---

## Environment Variables

### Backend (.env)

- `MONGODB_URI`: MongoDB connection string
- `PORT`: Backend server port (default 5000)
- `VAPID_PUBLIC_KEY`: Public VAPID key for push notifications
- `VAPID_PRIVATE_KEY`: Private VAPID key for push notifications
- `CLIENT_ORIGIN`: Frontend origin URL for CORS (e.g. http://localhost:3000)

### Frontend (.env)

- `REACT_APP_API_URL`: Base URL of backend API (e.g. http://localhost:5000)
- `REACT_APP_VAPID_PUBLIC_KEY` (optional): Public VAPID key, for NotificationDemo component

---

## Running the Application

- Access the frontend at `http://localhost:3000`
- Browse products, view details, add to cart, and manage cart items
- Subscribe to push notifications and receive demo notifications
- Use the app offline after initial load thanks to caching and service worker

---

## API Endpoints Summary

### Products

- `GET /api/products` - List all products
- `GET /api/products/:id` - Get product by ID
- `POST /api/products` - Create product
- `PUT /api/products/:id` - Update product
- `DELETE /api/products/:id` - Delete product

### Cart

- `GET /api/cart/:userId` - Get user's cart
- `POST /api/cart/:userId` - Add or update product quantity in cart
- `DELETE /api/cart/:userId/:productId` - Remove product from cart

### Notifications

- `POST /api/notifications/subscribe` - Store push subscription
- `POST /api/notifications/sendDemo` - Send demo push notification

---

## Troubleshooting

- **MongoDB connection issues**: Ensure MongoDB is running and `MONGODB_URI` is correctly set.
- **Push notification errors**: Verify VAPID keys are valid and frontend VAPID key matches backend.
- **CORS errors**: Ensure `CLIENT_ORIGIN` matches frontend URL.
- **Docker build errors**: Ensure Docker and Docker Compose versions are compatible.
- **Frontend fails to load API data**: Check `REACT_APP_API_URL` is correct and backend is running.

---

## Project Structure Explanation

- `backend/`: Express backend API with MongoDB models and routes.
- `frontend/`: React frontend with PWA features and UI components.
- `docker-compose.yml`: Orchestrates backend, frontend, and MongoDB containers.
- `.env.example`: Sample environment variables for both backend and frontend.
- `README.md`: Project overview and setup instructions.

---

## License

MIT License

---

For any questions or contributions, please open an issue or pull request on the GitHub repository.

Happy shopping with BabyBliss!
