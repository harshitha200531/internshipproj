# FoodieExpress

FoodieExpress is a beginner-friendly food delivery project with a React/Vite frontend, Spring Boot REST API, Spring Data MongoDB, JWT authentication, and MongoDB persistence. Online payment is simulated for demonstration only; no real payment gateway is connected.

## Project layout

- `frontend/` React, React Router, Axios, responsive customer and staff screens
- `backend/` Spring Boot 3 REST API, MongoDB documents, validation, BCrypt, JWT, role checks
- `backend/.env.example` MongoDB URI and JWT environment variable reference
- `database/foodieexpress_schema.sql` legacy MySQL schema; not used by the backend

## Requirements

- Java JDK 25
- Apache Maven 3.9+
- Node.js 20+ and npm
- MongoDB Community Server 7+ (or a MongoDB Atlas cluster)
- Visual Studio Code (Extension Pack for Java is recommended; not required by the app)
- Postman for optional API testing

## 1. Configure MongoDB

Start the MongoDB service. The backend connects to `mongodb://localhost:27017/foodieexpress` by default and creates the database and collections when it first writes data. The backend seeds the sample catalog and demo staff accounts on startup.

For MongoDB Atlas or a secured local instance, set `MONGODB_URI` to your connection string before starting the API. Never commit database credentials or a production JWT secret.

PowerShell example:

```powershell
$env:MONGODB_URI = "mongodb+srv://<user>:<password>@<cluster>/foodieexpress"
$env:JWT_SECRET = "replace-with-a-random-secret-at-least-32-characters"
```

The connection variable is listed in `backend/.env.example` and `backend/src/main/resources/application.properties`.

## 2. Run the Spring Boot API

Open a terminal at the `FoodieExpress` directory:

```powershell
cd backend
mvn spring-boot:run
```

The API listens at `http://localhost:8080`. On first startup it creates demo admin and delivery-partner accounts and seeds sample menu data if the MongoDB collections are empty.

Demo-only staff accounts:

- Admin: `admin@foodieexpress.local` / `DemoAdmin123!`
- Delivery partner: `driver@foodieexpress.local` / `DemoDriver123!`

Change these credentials and the JWT signing key before any non-demo deployment. Customer accounts are created through the registration page.

## 3. Run the React app

Open a second terminal at the project directory:

```powershell
cd frontend
npm install
npm run dev
```

Open the Vite URL printed in the terminal (normally `http://localhost:5173`). The frontend calls `http://localhost:8080/api` by default. To use a different API origin, create `frontend/.env` with `VITE_API_URL=http://localhost:8080/api` and restart Vite.

## 4. Try the application

1. Register a customer, then browse restaurants and add menu items to the bag.
2. Sign in, enter a delivery address, select cash on delivery or the simulated online option, and place an order.
3. Use **My orders** to view status and cancel an order while it is still placed or confirmed.
4. Sign in with the demo admin account and open **Admin** to manage restaurants, menu items, users, and order status.
5. Change an order to `CONFIRMED`, then sign in as the demo delivery partner. Accept it in **Deliveries** and mark it delivered.

Delivery is `$3.50` below a `$30.00` subtotal and free above that threshold. Prices and totals are recalculated by the API when orders are placed. A customer cart can contain one restaurant per order.

## 5. Test the API with Postman

Base URL: `http://localhost:8080/api`

1. `POST /auth/register` with JSON `{"name":"Test Customer","email":"customer@example.com","password":"Customer123!"}`.
2. `POST /auth/login` with JSON `{"email":"customer@example.com","password":"Customer123!"}`. Copy the returned `token`.
3. Set Postman Authorization to **Bearer Token** for protected customer requests.
4. `GET /restaurants`, then `GET /restaurants/1/foods` to browse the seeded catalog.
5. `POST /orders` with JSON `{"address":"18 Main Street, Springfield","paymentMethod":"CASH_ON_DELIVERY","items":[{"foodItemId":1,"quantity":1}]}`.
6. `GET /orders` and `GET /payments/order/1` to view your orders and payment status.
7. For admin endpoints, sign in as the demo admin and use its returned token. For delivery endpoints, use the delivery-partner token.

Protected API groups include `/cart`, `/orders`, `/payments`, `/users`; `/admin` requires `ADMIN`, and `/delivery` requires `DELIVERY_PARTNER`. Public catalog routes include `/restaurants`, `/foods/search`, and `/categories`.

## Data and security notes

- Passwords use BCrypt. JWTs are stateless and role-protected.
- Self-registration always creates `CUSTOMER`; users cannot select an elevated role while registering.
- Online payment sets a demonstration status only. It does not charge a card or contact a payment provider.
- MongoDB unique indexes protect account emails, categories, carts, and delivery-partner records. Use a production-grade secret/configuration strategy before deployment.
- The frontend includes local sample visuals so browsing renders before the API is available. Cart, checkout, authentication, and staff operations use the REST API.

## Build checks

```powershell
# frontend
cd frontend
npm run build

# backend (from backend/)
mvn test
```

VS Code can open the `FoodieExpress` folder directly. Keep the frontend and backend terminals running separately during development.
