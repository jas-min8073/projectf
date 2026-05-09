# CraveBite – AI Powered Food Delivery Platform

## Quick Start

### Backend (Spring Boot)

```powershell
cd backend
./mvnw spring-boot:run
```

Backend runs on `http://localhost:8080`
Swagger UI: `http://localhost:8080/swagger-ui.html`

### Frontend (React + Vite)

```powershell
cd frontend
npm install
npm run dev
```

Frontend runs on `http://localhost:5173`

---

## Project Overview

CraveBite is a full-stack AI-powered food delivery platform featuring:

- **Modern React + Vite frontend** with Tailwind CSS and glassmorphism design
- **Spring Boot 3 backend** with JWT authentication and role-based access
- **MySQL database** for persistent data storage
- **AI chatbot support** for customer assistance
- **Complete order workflow** from browsing to tracking
- **Multiple user dashboards** for customers, restaurant owners, and admins
- **Wishlist, reviews, and payment** integration

---

## Frontend Features

✅ Responsive design with dark mode  
✅ Restaurant browsing with filters and search  
✅ Food menu with reviews and ratings  
✅ Add to cart and wishlist functionality  
✅ Complete checkout flow with payment  
✅ Order tracking page  
✅ Customer, owner, and admin dashboards  
✅ AI chatbot support  
✅ Notifications management  

### Frontend Tech Stack

- **React 18** with hooks
- **Vite** for fast development
- **Tailwind CSS** for styling
- **React Router DOM** for navigation
- **Axios** for API calls
- **react-hot-toast** for notifications

### Frontend Setup

```bash
npm install
npm run dev      # Development server
npm run build    # Production build
npm run preview  # Preview production build
```

---

## Backend Features

✅ Spring Security with JWT authentication  
✅ Password encryption with BCrypt  
✅ Role-based access control (ADMIN, RESTAURANT_OWNER, CUSTOMER)  
✅ Complete REST API for all entities  
✅ Global exception handling  
✅ Swagger/OpenAPI documentation  
✅ CORS configuration  
✅ MySQL with JPA/Hibernate  

### Backend API Endpoints

**Authentication**
- `POST /api/auth/register` — Register new user
- `POST /api/auth/login` — Login user

**Restaurants**
- `GET /api/restaurants/public` — Get all open restaurants
- `GET /api/restaurants/{id}` — Get restaurant details
- `POST /api/restaurants` — Create restaurant (OWNER/ADMIN)
- `PUT /api/restaurants/{id}/toggle` — Toggle restaurant status

**Menu Items**
- `GET /api/menu/public/restaurant/{restaurantId}` — Get menu for restaurant
- `POST /api/menu/restaurant/{restaurantId}` — Add menu item (OWNER/ADMIN)

**Cart**
- `GET /api/cart` — Get user's cart
- `POST /api/cart` — Add item to cart
- `DELETE /api/cart/{itemId}` — Remove item from cart

**Orders**
- `POST /api/orders` — Place order
- `GET /api/orders/{id}` — Get order status
- `PUT /api/orders/{id}/status` — Update order status (OWNER/ADMIN)

**Reviews**
- `POST /api/reviews` — Submit review
- `GET /api/reviews/restaurant/{restaurantId}` — Get restaurant reviews
- `GET /api/reviews/restaurant/{restaurantId}/rating` — Get average rating

**Wishlist**
- `GET /api/wishlist` — Get user's wishlist
- `POST /api/wishlist/{restaurantId}` — Add to wishlist
- `DELETE /api/wishlist/{restaurantId}` — Remove from wishlist

**Payments**
- `POST /api/payments` — Process payment
- `GET /api/payments/{id}` — Get payment status

**Categories**
- `GET /api/categories` — Get all categories
- `GET /api/categories/{id}/items` — Get items by category

**Notifications**
- `GET /api/notifications` — Get user notifications
- `PATCH /api/notifications/{id}` — Mark as read

**AI Chat**
- `POST /api/ai/chat` — Send chat message to AI

**Admin**
- `GET /api/admin/dashboard` — Admin dashboard stats
- `GET /api/admin/users` — All users
- `GET /api/admin/restaurants` — All restaurants

---

## Database Schema

### Core Tables

**users**
- id, name, email, password, phone, address, role, createdAt

**roles**
- id, name (ADMIN, RESTAURANT_OWNER, CUSTOMER, DELIVERY_PARTNER)

**restaurants**
- id, name, description, cuisine, rating, image, isOpen, userId, createdAt

**menu_items**
- id, name, description, price, category, image, restaurantId, createdAt

**categories**
- id, name, description

**carts**
- id, userId, total, itemCount

**cart_items**
- id, cartId, menuItemId, quantity, price

**orders**
- id, userId, restaurantId, status, totalAmount, deliveryAddress, createdAt

**order_items**
- id, orderId, menuItemId, quantity, price

**reviews**
- id, userId, restaurantId, rating, comment, createdAt

**payments**
- id, orderId, amount, paymentMethod, status, transactionId, createdAt

**wishlist**
- id, userId, restaurantId, createdAt

**notifications**
- id, userId, title, message, isRead, createdAt

---

## Configuration

### Backend Configuration

Update `backend/src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/food_delivery
spring.datasource.username=root
spring.datasource.password=your_password

app.jwt.secret=your-secret-key-min-32-chars
app.jwt.expiration-ms=86400000

spring.mail.host=smtp.gmail.com
spring.mail.username=your-email@gmail.com
spring.mail.password=your-app-password
```

### Frontend Configuration

Set API base URL in `frontend/src/services/api.js`:

```javascript
const API_BASE_URL = 'http://localhost:8080/api';
```

---

## Project Structure

```
projectf/
├── backend/
│   ├── src/main/java/com/fooddelivery/backend/
│   │   ├── config/         # Security & Swagger config
│   │   ├── controller/     # REST controllers
│   │   ├── dto/            # Data transfer objects
│   │   ├── exception/      # Exception handling
│   │   ├── model/          # JPA entities
│   │   ├── repository/     # Data access layer
│   │   ├── security/       # JWT & auth
│   │   ├── service/        # Business logic
│   │   └── util/           # Utility classes
│   └── pom.xml
│
├── frontend/
│   ├── src/
│   │   ├── components/     # Reusable React components
│   │   ├── context/        # Auth context
│   │   ├── pages/          # Page components
│   │   ├── services/       # API service modules
│   │   ├── App.jsx         # Main app router
│   │   └── main.jsx        # Entry point
│   ├── index.html
│   └── package.json
│
└── README.md
```

---

## Testing the API

### Using Swagger UI

Open `http://localhost:8080/swagger-ui.html` to test all endpoints with live documentation.

### Using cURL

```bash
# Register user
curl -X POST http://localhost:8080/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "email": "john@example.com",
    "password": "Pass123!"
  }'

# Login
curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john@example.com",
    "password": "Pass123!"
  }'

# Get restaurants
curl http://localhost:8080/api/restaurants/public
```

---

## Deployment

### Backend Deployment

```bash
cd backend
./mvnw clean package
java -jar target/backend-0.0.1-SNAPSHOT.jar
```

### Frontend Deployment

```bash
cd frontend
npm run build
# Deploy `dist` folder to a static host (Netlify, Vercel, etc.)
```

---

## Development Roadmap

- [ ] Payment gateway integration (Stripe, PayPal)
- [ ] Real-time notifications using WebSockets
- [ ] Delivery tracking with Google Maps
- [ ] Advanced AI recommendations
- [ ] Restaurant analytics dashboard
- [ ] Mobile app (React Native)
- [ ] Performance optimization
- [ ] Production deployment guide

---

## Support

For issues or questions, refer to the backend `HELP.md` file or check the Swagger documentation at `/swagger-ui.html`.
