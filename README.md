# FoodieExpress

A complete, beginner-friendly food delivery application for Java full-stack project work.

## Technology

- React 18, React Router, Axios, Vite
- Java 17, Spring Boot 3, Spring Web, Spring Data JPA
- Spring Security, BCrypt, JWT
- MySQL 8
- Maven and npm

## Project structure

```text
FoodieExpress/
├── frontend/                 React customer, admin and delivery UI
├── backend/                  Spring Boot REST API and JPA entities
├── database/                 MySQL schema and realistic demo data
└── README.md
```

## 1. Install software

Install and verify:

- JDK 17: `java -version`
- Maven 3.9+: `mvn -version`
- Node.js 20+ and npm: `node -v`, `npm -v`
- MySQL Server 8 and MySQL Workbench
- Visual Studio Code

Recommended VS Code extensions: Extension Pack for Java, Spring Boot Extension Pack, ESLint.

## 2. Create the MySQL database

Open MySQL Workbench and run:

```sql
SOURCE database/foodieexpress_schema.sql;
```

Run the script by its absolute path if `SOURCE` cannot find it. The script creates the database, all required tables, foreign keys, and demo restaurants/menu items.

The JPA entities use these tables: `users`, `restaurants`, `food_items`, `categories`, `cart`, `cart_items`, `orders`, `order_items`, `payments`, and `delivery_partners`.

## 3. Configure the backend

Default configuration is in `backend/src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/foodieexpress?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC
spring.datasource.username=root
spring.datasource.password=
```

Set the environment variables when MySQL uses a password:

```powershell
$env:DB_USERNAME="root"
$env:DB_PASSWORD="your_mysql_password"
$env:JWT_SECRET="replace-with-a-long-random-secret-key"
$env:FRONTEND_ORIGIN="http://localhost:5173"
```

A reference file is available at `backend/.env.example`.

## 4. Run the backend

```powershell
cd FoodieExpress/backend
mvn spring-boot:run
```

The API runs at `http://localhost:8080`. Startup automatically adds demo staff accounts and can seed sample catalog data through JPA.

Demo accounts:

- Administrator: `admin@foodieexpress.local` / `DemoAdmin123!`
- Delivery partner: `driver@foodieexpress.local` / `DemoDriver123!`

## 5. Run the frontend

Open a second terminal:

```powershell
cd FoodieExpress/frontend
npm install
npm run dev
```

Open `http://localhost:5173`.

Optional frontend API configuration:

```text
VITE_API_URL=http://localhost:8080/api
```

Create `frontend/.env` with that value only if a different API URL is required.

## 6. Test in the browser

1. Register a customer or sign in.
2. Browse restaurants, add one restaurant's food to the bag, adjust quantities, and remove items.
3. Enter a delivery address and place a COD or simulated online-payment order.
4. Open **My orders** to view status and cancel an order while allowed.
5. Sign in as the demo admin and manage restaurants, food items, users, and orders.
6. Sign in as the demo delivery partner, accept a confirmed order, and mark it delivered.

Online payment is only simulated; no real card or payment gateway is connected.

## 7. Test with Postman

Base URL: `http://localhost:8080/api`

- `POST /auth/register`: create a customer
- `POST /auth/login`: return a JWT
- `GET /restaurants`: browse restaurants
- `GET /restaurants/{id}/foods`: browse a menu
- `GET /cart`: view the logged-in user's cart (Bearer token required)
- `POST /orders`: place an order (Bearer token required)
- `GET /orders`: view customer order history (Bearer token required)
- `PATCH /orders/{id}/cancel`: cancel an eligible order (Bearer token required)
- `GET /admin/summary`: admin dashboard totals (ADMIN token required)
- `GET /delivery/orders/open`: available deliveries (DELIVERY_PARTNER token required)

Example registration body:

```json
{
  "name": "Test Customer",
  "email": "customer@example.com",
  "password": "Customer123!"
}
```

After login, in Postman select **Authorization → Bearer Token** and paste the returned `token`.

## 8. Verification commands

```powershell
cd FoodieExpress/frontend
npm run build

cd ../backend
mvn test
```

## Delivery and payment rules

- Delivery is ₹ or `$3.50` equivalent below a subtotal of 30.
- Delivery is free at 30 or above.
- A cart cannot combine items from different restaurants.
- Valid order statuses are `ORDER_PLACED`, `CONFIRMED`, `PREPARING`, `OUT_FOR_DELIVERY`, `DELIVERED`, and `CANCELLED`.
- Customers may cancel only `ORDER_PLACED` or `CONFIRMED` orders.
- Passwords are BCrypt-encoded; JWT authentication is role-protected.

## Security before deployment

Replace the demo JWT secret and demo staff passwords, restrict CORS, use secret/environment management, enable HTTPS, and connect a real payment gateway only when required.
