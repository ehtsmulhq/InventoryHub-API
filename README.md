# InventoryHub API

Pure REST API for inventory management and orders with JWT authentication and role-based access control. Built with Node.js, Express, and MongoDB.

## Stack

- Node.js, Express.js (v5)
- MongoDB + Mongoose
- JWT for auth, bcrypt for hashing
- Role-based access (user/admin)
- dotenv for config

## Setup

1. `npm install`
2. Copy `.env` and set `MONGO_URI`, `JWT_SECRET`, `PORT`
3. `npm start` (or `npm run dev` for development)

## API Endpoints

### Auth

| Method | Endpoint         | Description                                    |
| ------ | ---------------- | ---------------------------------------------- |
| POST   | `/auth/register` | Create user `{ name, email, password, role? }` |
| POST   | `/auth/login`    | Login, returns `{ token, user }`               |

### Products (Protected)

| Method | Endpoint        | Access | Description                                               |
| ------ | --------------- | ------ | --------------------------------------------------------- |
| GET    | `/products`     | User   | List products (filters: `category`, `q`, `page`, `limit`) |
| POST   | `/products`     | Admin  | Create product `{ name, sku, price, stock, category? }`   |
| PATCH  | `/products/:id` | Admin  | Update product                                            |
| DELETE | `/products/:id` | Admin  | Delete product                                            |

### Orders (Protected)

| Method | Endpoint      | Description                                             |
| ------ | ------------- | ------------------------------------------------------- |
| GET    | `/orders`     | List user's orders (filters: `status`, `page`, `limit`) |
| POST   | `/orders`     | Create order `{ items: [{ product, quantity }] }`       |
| GET    | `/orders/:id` | Get single order                                        |

## Data Models

**User**

```json
{
  "name": "string",
  "email": "string (unique)",
  "passwordHash": "string",
  "role": "user | admin"
}
```

**Product**

```json
{
  "name": "string",
  "sku": "string (unique)",
  "price": "number",
  "stock": "number",
  "category": "string"
}
```

**Order**

```json
{
  "user": "ObjectId (User)",
  "items": [{ "product": "ObjectId", "quantity": "number", "price": "number" }],
  "total": "number",
  "status": "pending | paid | cancelled"
}
```

## Example Usage

```bash
# Register admin
curl -X POST http://localhost:5000/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Admin","email":"admin@example.com","password":"secret123","role":"admin"}'

# Login
curl -X POST http://localhost:5000/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@example.com","password":"secret123"}'

# Create product (admin)
curl -X POST http://localhost:5000/products \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -d '{"name":"Widget","sku":"WGT-001","price":29.99,"stock":100,"category":"electronics"}'

# List products
curl http://localhost:5000/products \
  -H "Authorization: Bearer YOUR_TOKEN"

# Create order
curl -X POST http://localhost:5000/orders \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -d '{"items":[{"product":"PRODUCT_ID","quantity":2}]}'

# List orders
curl http://localhost:5000/orders \
  -H "Authorization: Bearer YOUR_TOKEN"
```

## Features

- **Role-based access**: Admin-only product management
- **Stock validation**: Orders fail if insufficient stock
- **Automatic stock deduction**: Stock decremented on order creation
- **Price locking**: Order items store price at time of purchase
- **Pagination**: All list endpoints support `page` and `limit`
