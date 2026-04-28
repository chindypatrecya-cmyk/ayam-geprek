# Ayam Geprek - Crispy Chicken Ordering System

A production-ready web application for managing drive-thru, online pickup, and delivery orders for a crispy chicken restaurant.

## Features

- **Drive-Thru Ordering**: Queue management with auto-generated queue numbers
- **Online Ordering**: Pickup and delivery options with address tracking
- **Real-Time Order Tracking**: Track order status from pending to completion
- **Cart & Checkout**: Dynamic cart management with price snapshots
- **Internal Balance System**: Top-up and balance-based payments
- **Cashier Dashboard**: Order management and menu administration
- **Statistics**: Daily, monthly, and yearly reporting

## Tech Stack

- **Backend**: Laravel 10+ (PHP 8.1+)
- **Database**: MySQL 8.0+
- **Frontend**: Blade Templates + Bootstrap 5
- **Authentication**: Laravel Auth with Role-Based Access Control
- **Async**: AJAX/Fetch API

## Installation

### Prerequisites
- PHP 8.1+
- Composer
- MySQL 8.0+
- Node.js 16+ (for frontend tools)

### Setup Steps

```bash
# Clone the repository
git clone https://github.com/chindypatrecya-cmyk/ayam-geprek.git
cd ayam-geprek

# Install dependencies
composer install
npm install

# Create environment file
cp .env.example .env

# Generate app key
php artisan key:generate

# Configure database in .env
# DB_DATABASE=ayam_geprek
# DB_USERNAME=root
# DB_PASSWORD=your_password

# Run migrations
php artisan migrate

# Seed sample data
php artisan db:seed

# Build assets
npm run build

# Start development server
php artisan serve
```

Access the application at `http://localhost:8000`

## User Roles

### Customer
- Register and login
- Browse menu items
- Add items to cart
- Checkout with multiple order types
- Make payments (cash or balance)
- Track real-time order status
- View order history and balance

### Cashier
- Login to dashboard
- CRUD menu items and categories
- View incoming orders
- Update order status
- Handle drive-thru and delivery orders
- View comprehensive statistics

## Project Structure

```
app/
├── Models/              # Eloquent models
├── Http/
│   ├── Controllers/     # Request handlers
│   ├── Middleware/      # Auth & role middleware
│   └── Requests/        # Form validation
├── Services/            # Business logic
├── Repositories/        # Data access layer
└── Events/              # Event classes

database/
├── migrations/          # Schema definitions
└── seeders/            # Sample data

resources/
├── views/              # Blade templates
├── css/                # Stylesheets
└── js/                 # Frontend scripts

routes/
├── web.php             # Web routes
└── api.php             # AJAX routes
```

## Database Schema

### Core Tables
- `users` - Customer and cashier accounts
- `categories` - Menu item categories
- `menus` - Menu item details
- `carts` & `cart_items` - Shopping cart
- `orders` & `order_items` - Order data
- `order_status_logs` - Order history tracking
- `deliveries` - Delivery information
- `drive_thru` - Drive-thru queue management
- `payments` - Payment records
- `balances` & `balance_transactions` - Internal balance system

## Key Features Implementation

### Cart System
- Persistent cart per user
- Price snapshot at checkout time
- Stock validation before order creation
- Automatic subtotal & tax calculation

### Payment Flow
- Transaction-safe balance deduction
- Balance transaction logging
- Payment status tracking
- Double-payment prevention

### Order Status Management
- Multi-step status workflow
- Complete status history logging
- Role-based status update permissions
- Real-time status notifications

### Drive-Thru Queue
- Daily incremental queue numbers
- Automatic queue generation
- No duplicate queue numbers per day
- Queue status tracking

## API Endpoints

### Customer Routes
```
POST   /api/auth/register
POST   /api/auth/login
GET    /api/menu
POST   /api/cart/add
DELETE /api/cart/item/{id}
PUT    /api/cart/item/{id}
POST   /api/checkout
GET    /api/orders
GET    /api/orders/{id}
GET    /api/balance
```

### Cashier Routes
```
GET    /api/dashboard
GET    /api/orders/pending
PUT    /api/orders/{id}/status
POST   /api/menu
PUT    /api/menu/{id}
DELETE /api/menu/{id}
GET    /api/statistics
```

## Security Considerations

- CSRF protection on all forms
- Password hashing with bcrypt
- SQL injection prevention via Eloquent ORM
- Role-based middleware for protected routes
- Database transactions for financial operations
- Rate limiting on sensitive endpoints

## Testing

```bash
# Run tests
php artisan test

# Run with coverage
php artisan test --coverage
```

## Deployment

See `DEPLOYMENT.md` for production deployment guidelines.

## Support & Documentation

For detailed implementation guides, see:
- `docs/DATABASE_DESIGN.md` - Database schema details
- `docs/API_REFERENCE.md` - API endpoint documentation
- `docs/BUSINESS_LOGIC.md` - Core business rules

## License

MIT License - see LICENSE file for details

## Author

Ayam Geprek Development Team

---

**Last Updated**: April 2025
