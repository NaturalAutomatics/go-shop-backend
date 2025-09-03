# Vue Shop Backend - Go API

A RESTful API backend for the Vue Shop e-commerce application built with Go and Gin framework.

## Features

- **RESTful API**: Complete CRUD operations for products, orders, and users
- **PostgreSQL Database**: Production-ready database with migrations
- **Authentication**: JWT-based authentication system
- **Admin Panel**: Database management and statistics
- **CORS Support**: Cross-origin resource sharing enabled
- **Metrics**: Prometheus metrics endpoint
- **Health Check**: Application health monitoring

## Environment Variables

```bash
DATABASE_URL=postgresql://user:password@host:port/database?sslmode=require
PORT=8080
GIN_MODE=release
```

## API Endpoints

### Products
- `GET /api/products` - Get all products
- `GET /api/products/:id` - Get product by ID
- `GET /api/products/categories` - Get product categories

### Authentication
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - User logout
- `GET /api/auth/me` - Get current user

### Orders
- `POST /api/orders` - Create new order
- `GET /api/orders` - Get all orders
- `GET /api/orders/:orderNumber` - Get order by number

### Admin
- `POST /api/admin/products` - Create product
- `PUT /api/admin/products/:id` - Update product
- `DELETE /api/admin/products/:id` - Delete product
- `GET /api/admin/stats` - Get database statistics

## Deployment

### Docker
```bash
docker build -t vue-shop-backend .
docker run -p 8080:8080 -e DATABASE_URL="your-db-url" vue-shop-backend
```

### Cloud Platforms
- **Railway**: Connect GitHub repo, set environment variables
- **Render**: Connect GitHub repo, set build command `go build -o main .`
- **Fly.io**: Use `flyctl launch` with Dockerfile
- **Leapcell**: Connect GitHub repo, configure environment

## Local Development

```bash
go mod tidy
go run .
```

## Database Schema

The application automatically creates and migrates the following tables:
- `users` - User accounts with authentication
- `products` - Product catalog
- `orders` - Customer orders
- `order_items` - Order line items

## CORS Configuration

CORS is configured to allow requests from:
- `http://localhost:3000`
- `http://localhost:3001` 
- `http://localhost:3002`
- All origins in production (configurable)

## Health Check

Access `/health` endpoint to verify application status.

## Metrics

Prometheus metrics available at `/metrics` endpoint.