# AI Smart Food Delivery System — Setup Guide

## ✅ Project Overview
- **Frontend**: HTML/CSS/JavaScript (in `/frontend`)
- **Backend**: Spring Boot 3.2.5 + Spring Security + JWT (in `/backend`)
- **Database**: MySQL 8.x
- **Password configured**: `Jassamin` (MySQL) and `Jassamin@1` (app user default)

---

## 🗄️ Step 1 — MySQL Database Setup

### Install MySQL (if not installed)
```
Windows: Download from https://dev.mysql.com/downloads/mysql/
Ubuntu:  sudo apt install mysql-server
Mac:     brew install mysql
```

### Create Database & Tables
Open MySQL Workbench or MySQL CLI and run:
```sql
-- Run the complete schema file:
source /path/to/projectf/backend/src/main/resources/schema.sql
```
Or paste the contents of `schema.sql` directly.

---

## ⚙️ Step 2 — Configure application.properties

File location: `backend/src/main/resources/application.properties`

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/food_delivery?...
spring.datasource.username=root
spring.datasource.password=Jassamin      ← Your MySQL password
```

If your MySQL password is different, update the `password` line.

---

## ☕ Step 3 — Run Spring Boot Backend

### Prerequisites
- Java 17+ installed (`java -version`)
- Maven installed (`mvn -version`) OR use the included `mvnw`

### Start the Backend
```bash
cd projectf/backend
mvn spring-boot:run
```
OR on Windows:
```
mvnw.cmd spring-boot:run
```

Backend starts at: **http://localhost:8080**

Swagger UI: **http://localhost:8080/swagger-ui.html**

---

## 🌐 Step 4 — Run Frontend

Open `frontend/index.html` in any browser, OR use Live Server in VS Code.

Recommended: Install VS Code extension "Live Server" → right-click `index.html` → Open with Live Server

---

## 🔐 Step 5 — Test Login Credentials

| Role              | Email                      | Password      |
|-------------------|----------------------------|---------------|
| Admin             | admin@fooddelivery.com     | Jassamin@1    |
| Customer          | ravi@gmail.com             | Jassamin@1    |
| Restaurant Owner  | spicehub@restaurant.com    | Jassamin@1    |
| Delivery Partner  | ajay@delivery.com          | Jassamin@1    |

---

## 📋 API Endpoints Summary

### Authentication
| Method | URL                  | Description       |
|--------|----------------------|-------------------|
| POST   | /api/auth/register   | Register new user |
| POST   | /api/auth/login      | Login and get JWT |

### Restaurants (Public)
| Method | URL                         | Description          |
|--------|-----------------------------|----------------------|
| GET    | /api/restaurants/public     | List open restaurants|
| GET    | /api/restaurants/public/{id}| Get restaurant by ID |

### Menu (Public)
| Method | URL                                        | Description          |
|--------|--------------------------------------------|----------------------|
| GET    | /api/menu/public/restaurant/{restaurantId} | Get restaurant menu  |
| POST   | /api/menu/restaurant/{restaurantId}        | Add menu item (Auth) |
| PUT    | /api/menu/{itemId}                         | Update item (Auth)   |
| DELETE | /api/menu/{itemId}                         | Delete item (Auth)   |

### Cart (Requires JWT)
| Method | URL             | Description     |
|--------|-----------------|-----------------|
| GET    | /api/cart       | Get my cart     |
| POST   | /api/cart/add   | Add to cart     |
| DELETE | /api/cart/{id}  | Remove item     |
| DELETE | /api/cart/clear | Clear cart      |

### Orders (Requires JWT)
| Method | URL                          | Description          |
|--------|------------------------------|----------------------|
| POST   | /api/orders                  | Place order          |
| GET    | /api/orders/my               | My order history     |
| PUT    | /api/orders/{id}/status      | Update order status  |

### Reviews (Requires JWT)
| Method | URL                                    | Description        |
|--------|----------------------------------------|--------------------|
| POST   | /api/reviews                           | Add review         |
| GET    | /api/reviews/restaurant/{id}           | Restaurant reviews |
| GET    | /api/reviews/restaurant/{id}/rating    | Average rating     |

### AI Features (Requires JWT)
| Method | URL                    | Description                      |
|--------|------------------------|----------------------------------|
| POST   | /api/ai/chat           | Chatbot (en, kn, hi)             |
| GET    | /api/ai/recommend      | AI food recommendations          |
| GET    | /api/ai/smart-search   | NLP search e.g. ?q=spicy+chicken+under+200 |
| GET    | /api/ai/delivery-time  | Estimated delivery time          |

### Admin (Requires ADMIN JWT)
| Method | URL                  | Description        |
|--------|----------------------|--------------------|
| GET    | /api/admin/dashboard | Dashboard stats    |
| GET    | /api/admin/users     | All users          |
| DELETE | /api/admin/users/{id}| Delete user        |
| GET    | /api/admin/orders    | All orders         |
| GET    | /api/admin/restaurants| All restaurants   |

### Notifications (Requires JWT)
| Method | URL                              | Description        |
|--------|----------------------------------|--------------------|
| GET    | /api/notifications               | My notifications   |
| GET    | /api/notifications/unread-count  | Unread count       |
| PUT    | /api/notifications/{id}/read     | Mark as read       |

---

## 🧪 Postman Testing

1. Open Postman
2. Create new request: POST `http://localhost:8080/api/auth/login`
3. Body (JSON):
   ```json
   {
     "email": "admin@fooddelivery.com",
     "password": "Jassamin@1"
   }
   ```
4. Copy the `accessToken` from the response
5. For protected endpoints → Headers → `Authorization: Bearer <your_token>`

---

## 📁 Folder Structure

```
projectf/
├── frontend/
│   ├── index.html         ← Home page
│   ├── signin.html        ← Login page
│   ├── signup.html        ← Register page
│   ├── menu.html          ← Restaurant menu
│   ├── cart.html          ← Shopping cart
│   ├── orders.html        ← Order history
│   ├── restaurants.html   ← Browse restaurants
│   ├── app.js             ← Main JS
│   ├── menu.js
│   ├── cart.js
│   ├── orders.js
│   ├── styles.css         ← Global styles
│   └── images/            ← Food images
│
└── backend/
    ├── pom.xml            ← Maven dependencies (FIXED)
    └── src/main/
        ├── java/com/fooddelivery/backend/
        │   ├── BackendApplication.java
        │   ├── config/
        │   │   ├── SecurityConfig.java    ← JWT + CORS + RBAC
        │   │   └── SwaggerConfig.java     ← API docs
        │   ├── controller/
        │   │   ├── AuthController.java
        │   │   ├── OrderController.java
        │   │   ├── RestaurantController.java
        │   │   ├── MenuController.java
        │   │   ├── CartController.java
        │   │   ├── ReviewController.java
        │   │   ├── AiController.java
        │   │   ├── AdminController.java
        │   │   └── NotificationController.java
        │   ├── dto/
        │   │   ├── RegisterRequest.java
        │   │   ├── LoginRequest.java
        │   │   ├── AuthResponse.java
        │   │   ├── OrderRequest.java
        │   │   ├── ReviewRequest.java
        │   │   ├── ChatRequest.java
        │   │   └── ApiResponse.java
        │   ├── exception/
        │   │   ├── GlobalExceptionHandler.java
        │   │   ├── ResourceNotFoundException.java
        │   │   ├── BadRequestException.java
        │   │   └── UnauthorizedException.java
        │   ├── model/
        │   │   ├── User.java
        │   │   ├── Role.java (enum)
        │   │   ├── Restaurant.java
        │   │   ├── MenuItem.java
        │   │   ├── Order.java
        │   │   ├── OrderItem.java
        │   │   ├── OrderStatus.java (enum)
        │   │   ├── CartItem.java
        │   │   ├── Review.java
        │   │   ├── DeliveryPartner.java
        │   │   ├── DeliveryPartnerStatus.java (enum)
        │   │   ├── Notification.java
        │   │   ├── ChatbotMessage.java
        │   │   └── OtpVerification.java
        │   ├── repository/ (13 repositories)
        │   ├── security/
        │   │   ├── JwtAuthFilter.java
        │   │   ├── CustomUserDetails.java
        │   │   └── CustomUserDetailsService.java
        │   ├── service/
        │   │   ├── AuthService.java
        │   │   ├── OrderService.java
        │   │   ├── ReviewService.java
        │   │   └── AiService.java
        │   └── util/
        │       ├── JwtUtil.java
        │       └── OtpUtil.java
        └── resources/
            ├── application.properties  ← Password: Jassamin
            └── schema.sql              ← Complete DB schema + sample data
```

---

## ⚠️ Troubleshooting

| Problem | Solution |
|---------|----------|
| `Access denied for user 'root'@'localhost'` | Wrong MySQL password in `application.properties` |
| `Port 8080 already in use` | Change `server.port=8081` in `application.properties` |
| `No qualifying bean of type AuthenticationManager` | Ensure `SecurityConfig.java` is present |
| CORS error from frontend | Frontend origin is allowed — check `app.cors.allowed-origins` |
| JWT token invalid | Token may have expired (24h) — login again |

