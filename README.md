# CraveBite – AI Powered Food Delivery Platform

This repository contains the backend for `CraveBite`, a food delivery platform with AI support, role-based access, JWT authentication, and RESTful APIs.

## Project Structure

- `backend/` — Spring Boot 3 Maven backend service
  - `src/main/java/com/fooddelivery/backend/` — Java source code
    - `config/` — Security and application configuration
    - `controller/` — REST API controllers
    - `dto/` — Data transfer objects for API requests/responses
    - `exception/` — Global exception handling and custom exceptions
    - `model/` — JPA entities and domain models
    - `repository/` — Spring Data JPA repositories
    - `security/` — JWT authentication components
    - `service/` — Business layer services
    - `util/` — utility classes, OTP generation, and email helpers
  - `src/main/resources/application.properties` — database, JWT, mail, CORS and Swagger configuration
- `frontend/` — legacy static frontend assets currently present; recommended migration to React + Vite

## Backend Features

- Spring Boot 3.x
- MySQL database support
- Spring Security with JWT authentication
- Role-based access control: `ADMIN`, `RESTAURANT_OWNER`, `CUSTOMER`
- BCrypt password hashing
- Validation annotations and custom request validation
- Global exception handling and API response wrapper
- Swagger / OpenAPI documentation
- CORS configuration for frontend integration
- AI support endpoints and chatbot-style utilities
- Restaurant, menu, orders, cart, reviews, notification endpoints

## Existing Backend Endpoints

The backend already includes controllers for:
- `POST /api/auth/register`
- `POST /api/auth/login`
- `GET /api/restaurants/public/**`
- `GET /api/menu/public/restaurant/{restaurantId}`
- `GET /api/admin/**`
- `GET /api/reviews/**`
- `POST /api/restaurant/**` management routes
- `GET /api/notification/**`
- `POST /api/cart/**`, `POST /api/order/**`, and more

## MySQL Schema

The backend uses JPA entities for tables such as:
- `users`
- `roles`
- `restaurants`
- `menu_items`
- `orders`
- `order_items`
- `cart_items`
- `notifications`
- `reviews`
- `otp_verifications`

> Note: The current backend model files may already create additional tables such as `chatbot_message`, `delivery_partner`, and `payment` entities.

## Setup Instructions

### Backend

1. Install Java 17 and Maven.
2. Ensure MySQL is running and accessible.
3. Update `backend/src/main/resources/application.properties` with your MySQL credentials and mail settings.
4. Open a terminal in `backend/` and run:

```powershell
./mvnw spring-boot:run
```

5. Access Swagger UI at:

```text
http://localhost:8080/swagger-ui.html
```

### Frontend

The `frontend/` folder now contains a React + Vite application built with Tailwind CSS and a modern glassmorphism UI. It includes authentication flows, restaurant browsing, cart and checkout pages, order tracking, dashboards, and an AI chatbot interface.

## Frontend Setup

1. Open a terminal in `frontend/`.
2. Install dependencies:

```powershell
npm install
```

3. Start the local frontend server:

```powershell
npm run dev
```

4. Open the Vite app, usually at `http://localhost:5173`.

## Recommended Frontend Roadmap

1. Continue integrating the existing React app with backend APIs for reviews, wishlist, payments, categories, and notifications.
2. Expand the React pages with role-aware dashboards and protected routes based on JWT authentication.
3. Add full ShadCN UI components if desired for a production-ready polished interface.
4. Ensure the frontend calls the backend at `http://localhost:8080` for all API requests.

## Deployment

### Backend
- Build with `./mvnw clean package`
- Run packaged JAR with `java -jar target/backend-0.0.1-SNAPSHOT.jar`
- Configure production MySQL credentials and environment variables as needed.

### Frontend
- Build the React app with `npm run build`
- Serve using a static host or integrate with a reverse proxy.

## Notes

This repository already contains substantial backend implementation for the requested features. The primary remaining task is migrating the current `frontend/` static site to a React + Vite application with the requested UI and AI-enhanced user experience.
