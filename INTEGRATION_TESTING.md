# CraveBite Integration Testing Guide

## Overview

This guide provides step-by-step instructions to test the complete frontend-backend integration of the CraveBite platform.

## Prerequisites

- Backend running: `./mvnw spring-boot:run` (port 8080)
- Frontend running: `npm run dev` (port 5173)
- MySQL running with database configured
- Postman or cURL for API testing (optional)

## Testing Checklist

## Phase 1: Backend Startup & Database

### ✅ Test 1.1: Backend Starts Successfully

```bash
cd backend
./mvnw spring-boot:run
```

**Expected**: Server starts on port 8080, shows "Started BackendApplication"

### ✅ Test 1.2: Database Connection

Navigate to `http://localhost:8080/swagger-ui.html`

**Expected**: Swagger UI loads, showing all API endpoints

### ✅ Test 1.3: API Health Check

```bash
curl http://localhost:8080/api/auth/validate
```

**Expected**: Returns 401 (unauthorized, no token) or 200 (if auto-login implemented)

---

## Phase 2: Authentication Flow

### ✅ Test 2.1: User Registration

**Via Frontend:**
1. Navigate to `http://localhost:5173`
2. Click "Sign Up"
3. Fill form: name, email, password (must contain numbers & symbols)
4. Submit form

**Via cURL:**
```bash
curl -X POST http://localhost:8080/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Test User",
    "email": "test@example.com",
    "password": "Test123!"
  }'
```

**Expected Response:**
```json
{
  "success": true,
  "message": "User registered successfully",
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "user": {
      "id": 1,
      "email": "test@example.com",
      "name": "Test User"
    }
  }
}
```

✅ **Verification:**
- Token stored in localStorage as `cravebite_token`
- User object stored in localStorage as `cravebite_user`
- Redirects to home page

### ✅ Test 2.2: User Login

**Via Frontend:**
1. Click "Sign In"
2. Enter email and password
3. Submit

**Via cURL:**
```bash
curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "Test123!"
  }'
```

**Expected:** Same response as registration with valid JWT token

### ✅ Test 2.3: Invalid Credentials

Try login with wrong password

**Expected:** 401 Unauthorized with message "Invalid email or password"

### ✅ Test 2.4: Token Persistence

1. Login successfully
2. Close browser tab
3. Open new tab to `http://localhost:5173`

**Expected:** User remains logged in (token from localStorage)

---

## Phase 3: Restaurant Browse & Search

### ✅ Test 3.1: Load Home Page

Navigate to `http://localhost:5173`

**Expected:**
- Hero section loads
- Restaurant grid displays (if backend has data)
- "Popular Restaurants" section
- "Trending Dishes" sidebar
- "AI Recommendations" sidebar

### ✅ Test 3.2: Get All Restaurants

**Via Frontend:**
1. Click "Browse Restaurants" or navigate to `/restaurants`

**Via cURL:**
```bash
curl http://localhost:8080/api/restaurants/public
```

**Expected:** Array of restaurant objects with id, name, description, rating, cuisine

### ✅ Test 3.3: Search Functionality

1. On RestaurantsPage, type in search box "Pizza"
2. Results filter in real-time

**Expected:** Only restaurants with "Pizza" in name/description show

### ✅ Test 3.4: Category Filter

1. Select "Pizza" from category dropdown
2. Results update

**Expected:** Restaurants matching category display

### ✅ Test 3.5: Restaurant Details

Click on any restaurant card

**Expected:**
- Navigates to `/restaurant/{id}`
- Shows restaurant name, description, rating
- Menu items grid displays

---

## Phase 4: Reviews & Ratings

### ✅ Test 4.1: View Reviews

On FoodDetailsPage for any restaurant

**Expected:**
- "Reviews & Ratings" section shows
- Average rating displays (e.g., "4.5 ⭐")
- List of reviews with user names, ratings, comments

### ✅ Test 4.2: Submit Review (Logged In)

1. Login (if not already)
2. Navigate to restaurant details
3. Scroll to "Leave a Review"
4. Select rating (1-5 stars)
5. Enter comment
6. Click "Submit Review"

**Expected:**
- Success toast: "Review submitted successfully"
- New review appears in list
- Average rating updates

### ✅ Test 4.3: Review Validation

Try submitting review without comment

**Expected:** Error message or form prevents submission

---

## Phase 5: Wishlist/Favorites

### ✅ Test 5.1: Add to Wishlist

On RestaurantsPage:
1. Login (if not already)
2. Click heart icon on any restaurant card
3. Heart fills (indicates favorited)

**Expected:**
- Heart icon turns orange/filled
- Toast success message
- Restaurant added to wishlist

### ✅ Test 5.2: Remove from Wishlist

Click filled heart icon again

**Expected:**
- Heart icon unfills
- Restaurant removed from favorites
- Toast confirmation

### ✅ Test 5.3: Wishlist Persistence

1. Add restaurants to wishlist
2. Refresh page
3. Navigate away and back

**Expected:** Favorites remain (loaded from backend)

### ✅ Test 5.4: Wishlist API

```bash
curl -X GET http://localhost:8080/api/wishlist \
  -H "Authorization: Bearer <token>"
```

**Expected:** Array of favorited restaurants

---

## Phase 6: Shopping Cart

### ✅ Test 6.1: Add Item to Cart

1. Navigate to restaurant menu
2. Click "Add to Cart" on any menu item

**Expected:**
- Item added (visual feedback)
- Toast: "Added to cart"
- Cart count increments in navbar

### ✅ Test 6.2: View Cart

Click cart icon in navbar or navigate to `/cart`

**Expected:**
- Cart items display with price
- Quantity controls
- Subtotal calculation
- Tax (5%) calculation
- Delivery fee included
- "Proceed to Checkout" button

### ✅ Test 6.3: Update Quantity

In CartPage:
1. Increase/decrease quantity of item
2. Total updates

**Expected:** Price recalculates correctly

### ✅ Test 6.4: Remove Item

Click delete button on cart item

**Expected:**
- Item removed
- Total recalculates
- Toast confirmation

### ✅ Test 6.5: Cart API

```bash
curl -X GET http://localhost:8080/api/cart \
  -H "Authorization: Bearer <token>"
```

**Expected:** Cart object with items array and total

---

## Phase 7: Checkout & Payment

### ✅ Test 7.1: Checkout Form

On CheckoutPage:
1. Enter delivery address
2. Enter phone number
3. All fields show

**Expected:** Form displays clearly with proper input types

### ✅ Test 7.2: Payment Form

1. Enter card number: "4532015112830366" (test card)
2. Enter expiry: "12/25"
3. Enter CVV: "123"

**Expected:** Form accepts input with proper formatting

### ✅ Test 7.3: Place Order

1. Complete all fields
2. Click "Place Order"

**Expected:**
- Order created successfully
- Redirect to `/tracking` page
- Order ID displayed
- Progress steps visible

### ✅ Test 7.4: Order API

```bash
curl -X POST http://localhost:8080/api/orders \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "restaurantId": 1,
    "totalAmount": 45.99,
    "deliveryAddress": "123 Main St",
    "phone": "555-1234"
  }'
```

**Expected:** Order object with id, status, timestamp

---

## Phase 8: Order Tracking

### ✅ Test 8.1: Track Order

Navigate to `/tracking` (after placing order)

**Expected:**
- Order ID displayed
- 4-step progress: Placed → Preparing → Dispatched → Delivered
- Current step highlighted
- ETA countdown
- Order details shown

### ✅ Test 8.2: Order Status API

```bash
curl -X GET http://localhost:8080/api/orders/{orderId} \
  -H "Authorization: Bearer <token>"
```

**Expected:** Order details with current status

---

## Phase 9: Notifications

### ✅ Test 9.1: View Notifications

Click bell icon in navbar or navigate to `/notifications`

**Expected:**
- Notification list displays
- Each notification shows: title, message, timestamp
- Unread notifications highlighted differently

### ✅ Test 9.2: Mark as Read

Click notification to mark as read

**Expected:**
- Visual change (highlight removed)
- Backend updated

### ✅ Test 9.3: Notifications API

```bash
curl -X GET http://localhost:8080/api/notifications \
  -H "Authorization: Bearer <token>"
```

**Expected:** Array of notification objects

---

## Phase 10: User Dashboards

### ✅ Test 10.1: Customer Dashboard

Navigate to `/dashboard/customer` (logged in as customer)

**Expected:**
- Recent orders displayed
- Favorite restaurants grid
- AI recommendations section
- Statistics (total orders, spent amount)

### ✅ Test 10.2: Restaurant Owner Dashboard

Login as restaurant owner, navigate to `/dashboard/owner`

**Expected:**
- Restaurant metrics
- Total revenue
- Pending orders
- Completed orders list

### ✅ Test 10.3: Admin Dashboard

Login as admin, navigate to `/dashboard/admin`

**Expected:**
- Platform statistics
- Total users count
- Total restaurants count
- Active orders count
- Pending actions list

---

## Phase 11: AI Chatbot

### ✅ Test 11.1: Chat Interface

Navigate to `/chat`

**Expected:**
- Chat window displays
- Message input box at bottom
- Message history visible

### ✅ Test 11.2: Send Message

1. Type message: "What vegetarian options do you have?"
2. Press Enter or click Send

**Expected:**
- Message appears in chat
- AI response appears (may be mocked)
- Loading indicator while processing

### ✅ Test 11.3: Chat API

```bash
curl -X POST http://localhost:8080/api/ai/chat \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "message": "Tell me about your restaurants",
    "userId": 1
  }'
```

**Expected:** AI response with answer/recommendations

---

## Phase 12: Error Handling

### ✅ Test 12.1: Invalid Route

Navigate to `http://localhost:5173/invalid-page`

**Expected:** 404 error page with "Page Not Found" message

### ✅ Test 12.2: Logout & Protected Route

1. Login
2. Click Logout
3. Try to navigate to `/checkout`

**Expected:** Redirects to `/auth` login page

### ✅ Test 12.3: Backend Error

Try API call with invalid data

```bash
curl -X POST http://localhost:8080/api/orders \
  -H "Content-Type: application/json" \
  -d '{"invalid": "data"}'
```

**Expected:** 400 Bad Request with error message

---

## Performance Checks

### ✅ Test P1: Page Load Time

Use browser DevTools (F12 → Network tab)
- HomePage: < 2 seconds
- RestaurantsPage: < 1.5 seconds
- FoodDetailsPage: < 2 seconds

### ✅ Test P2: Concurrent Requests

- Frontend loads multiple data in parallel
- Network tab shows requests completed, not sequenced

### ✅ Test P3: Memory Usage

Open DevTools → Memory tab
- No memory leaks after navigation
- Consistent baseline after GC

---

## Security Checks

### ✅ Test S1: Token Security

1. Check localStorage for JWT token
2. Verify token structure: `header.payload.signature`

```javascript
// In browser console
console.log(localStorage.getItem('cravebite_token'));
```

### ✅ Test S2: HTTPS in Production

(Production deployment check)
- All requests go over HTTPS
- Secure cookies set (if applicable)

### ✅ Test S3: Password Validation

- Frontend enforces: min 5 chars, numbers, symbols
- Backend rejects weak passwords

---

## Debugging Tips

### Check Frontend Console Errors

Press F12 → Console tab

**Common issues:**
- 401 errors: Token expired, clear localStorage and re-login
- CORS errors: Backend not configured for localhost:5173
- Network errors: Backend not running on 8080

### Check Backend Logs

Terminal running `./mvnw spring-boot:run`

**Common issues:**
- Connection refused: MySQL not running
- Syntax errors: Check controller annotations
- SQL errors: Check entity mappings

### Axios Interceptor Debug

Add logging in `src/services/api.js`:

```javascript
api.interceptors.request.use(config => {
  console.log('Request:', config.url, config.headers);
  return config;
});
```

### Database Inspection

```bash
mysql -u root -p food_delivery
SHOW TABLES;
SELECT * FROM users;
```

---

## Test Results Template

```
Test Date: _______________
Tester: ___________________

Frontend Build:    PASS / FAIL
Backend Build:     PASS / FAIL
Database:          PASS / FAIL

Phase 1 (Auth):    PASS / FAIL  (Issues: _______________)
Phase 2 (Browse):  PASS / FAIL  (Issues: _______________)
Phase 3 (Cart):    PASS / FAIL  (Issues: _______________)
Phase 4 (Order):   PASS / FAIL  (Issues: _______________)
Phase 5 (Track):   PASS / FAIL  (Issues: _______________)

Overall Status: PASS / FAIL / PARTIAL

Notes:
_______________________________________________________
```

---

## Next Steps After Testing

If all tests pass:
1. ✅ Deploy to staging environment
2. ✅ Conduct user acceptance testing (UAT)
3. ✅ Load testing with production data
4. ✅ Security audit
5. ✅ Deploy to production

If tests fail:
1. Document the failure
2. Check logs for errors
3. Fix issues in backend/frontend
4. Re-test the specific phase
5. Continue with remaining phases
