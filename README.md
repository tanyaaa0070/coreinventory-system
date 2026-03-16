# Inventory Operations Engine (CoreInventory System)

A comprehensive inventory management system built with **Node.js** and **Express.js**, featuring real-time operations tracking, user authentication, and multi-warehouse support.

---

## 📋 Overview

The **CoreInventory System** is an integrated inventory management platform designed to handle multiple warehouse operations including:
- Product receipts and deliveries
- Inventory adjustments and transfers
- Real-time dashboard analytics
- User authentication and authorization
- Historical audit trails

---

## 🏗️ Project Structure

```
.
├── db/                          # Database layer
│   ├── connection.js           # Database connection configuration
│   ├── init.js                 # Database initialization & seeding
│   ├── memoryStore.js          # In-memory data store for development
│   └── schema.sql              # Database schema and tables
│
├── middleware/                  # Express middleware
│   ├── auth.js                 # JWT authentication & token generation
│   └── errorHandler.js         # Global error handling middleware
│
├── routes/                       # API endpoints
│   ├── operations.js           # Inventory operations endpoints
│   ├── dashboard.js            # Dashboard & analytics endpoints
│   ├── data.js                 # Data retrieval endpoints
│   ├── authMemory.js           # Authentication routes (in-memory)
│   └── memory.js               # In-memory database routes
│
├── operations/                   # Business logic for operations
│   ├── adjustments.js          # Handle inventory adjustments
│   ├── deliveries.js           # Manage product deliveries
│   ├── receipts.js             # Process product receipts
│   └── transfers.js            # Handle inter-warehouse transfers
│
├── services/                     # Business logic & utilities
│   ├── dashboard.js            # Dashboard calculations & analytics
│   └── ledger.js               # Ledger management & reconciliation
│
├── utils/                        # Utility functions
│   ├── validators.js           # Input validation functions
│   └── errors.js               # Custom error classes
│
├── public/                       # Frontend files (SPA)
│   ├── index.html              # Main dashboard page
│   ├── login.html              # Login page
│   ├── products.html           # Products management page
│   ├── receipts.html           # Receipts page
│   ├── deliveries.html         # Deliveries page
│   ├── adjustments.html        # Adjustments page
│   ├── transfers.html          # Transfers page
│   ├── history.html            # Transaction history page
│   ├── settings.html           # Settings page
│   ├── css/
│   │   ├── style.css           # Main stylesheet
│   │   └── auth.css            # Authentication styles
│   └── js/
│       ├── app.js              # Main frontend application
│       └── auth.js             # Frontend authentication
│
├── tests/                        # Test suite
│   ├── adjustments.test.js     # Adjustments business logic tests
│   ├── deliveries.test.js      # Deliveries business logic tests
│   ├── receipts.test.js        # Receipts business logic tests
│   ├── transfers.test.js       # Transfers business logic tests
│   ├── dashboard.test.js       # Dashboard analytics tests
│   └── validators.test.js      # Validation functions tests
│
├── server.js                     # Express server entry point
├── package.json                  # Project dependencies
├── .env.example                  # Environment variables template
├── .gitignore                    # Git ignore rules
└── README.md                     # This file
```

---

## 🚀 Features

### Core Operations
- **Product Receipts** - Track incoming inventory with automatic balance updates
- **Deliveries** - Manage outgoing stock and customer shipments
- **Adjustments** - Handle inventory corrections and discrepancies
- **Transfers** - Move inventory between warehouses
- **Historical Ledger** - Complete transaction audit trail

### Dashboard & Analytics
- Real-time inventory levels by location
- Transaction history with filters
- Movement trends and analytics
- Stock alerts and notifications

### Security
- JWT-based authentication
- Password encryption and validation
- Role-based access control (RBAC)
- Audit logging of all operations

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|-----------|
| **Runtime** | Node.js |
| **Framework** | Express.js 4.x |
| **Database** | PostgreSQL (with in-memory fallback) |
| **Authentication** | JWT (jsonwebtoken) |
| **Testing** | Jest |
| **Database Driver** | pg (node-postgres) |
| **Development** | Nodemon (auto-reload) |
| **Environment** | dotenv |

---

## 📦 Dependencies

### Production
- **express** (^4.21.0) - Web framework
- **pg** (^8.13.0) - PostgreSQL client
- **jsonwebtoken** (^9.0.2) - JWT authentication
- **dotenv** (^16.4.5) - Environment variables
- **uuid** (^10.0.0) - Unique ID generation

### Development
- **jest** (^29.7.0) - Testing framework
- **nodemon** (^3.1.4) - Development auto-reload

---

## 🔧 Installation & Setup

### Prerequisites
- **Node.js** 14+ and **npm**
- **PostgreSQL** 12+ (or use in-memory store for development)

### Step 1: Clone & Install
```bash
git clone https://github.com/tanyaaa0070/coreinventory-system.git
cd coreinventory-system
npm install
```

### Step 2: Configure Environment
```bash
cp .env.example .env
```

Edit `.env` with your configuration:
```env
# Database Configuration
DB_HOST=localhost
DB_PORT=5432
DB_NAME=inventory_db
DB_USER=postgres
DB_PASSWORD=your_password_here

# Server Configuration
PORT=3000

# JWT Secret (for authentication)
JWT_SECRET=your_jwt_secret_here
```

### Step 3: Initialize Database
```bash
npm run db:init
```

This will:
- Create database tables from `schema.sql`
- Seed initial data (warehouses, users, products)
- Set up authentication tokens

### Step 4: Start Development Server
```bash
npm run dev
```

Server runs at: `http://localhost:3000`

---

## 📝 Available Scripts

| Command | Description |
|---------|-------------|
| `npm start` | Start production server |
| `npm run dev` | Start development server with auto-reload |
| `npm test` | Run test suite with Jest |
| `npm run db:init` | Initialize and seed the database |

---

## 🧪 Testing

Run the complete test suite:
```bash
npm test
```

Test coverage includes:
- Inventory operations (receipts, deliveries, adjustments, transfers)
- Dashboard analytics calculations
- Input validation functions
- Error handling

---

## 🔌 API Endpoints

### Authentication
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - User logout

### Dashboard
- `GET /api/dashboard` - Dashboard overview (inventory levels, statistics)
- `GET /api/dashboard/trends` - Movement trends

### Operations
- `POST /api/operations/receipts` - Record a receipt
- `POST /api/operations/deliveries` - Record a delivery
- `POST /api/operations/adjustments` - Record an adjustment
- `POST /api/operations/transfers` - Record a transfer

### Data
- `GET /api/data/products` - List all products
- `GET /api/data/warehouses` - List all warehouses
- `GET /api/data/history` - Transaction history
- `GET /api/data/ledger` - Ledger entries

---

## 🔐 Authentication

The system uses JWT (JSON Web Tokens) for secure authentication:

1. User logs in with credentials
2. Server returns JWT token
3. Client includes token in `Authorization: Bearer <token>` header
4. Server verifies token for protected routes

Token generation and validation handled in `middleware/auth.js`

---

## 📊 Database Schema

Key tables (see `db/schema.sql`):
- **users** - User accounts with roles
- **warehouses** - Warehouse locations
- **products** - Product catalog with SKUs
- **inventory** - Current stock levels by warehouse
- **transactions** - Complete transaction history (receipts, deliveries, etc.)
- **ledger** - Accounting ledger entries

---

## 🗂️ Frontend Features

The `public/` folder contains a single-page application (SPA) with:

| Page | Purpose |
|------|---------|
| **index.html** | Main dashboard with KPIs |
| **login.html** | User authentication |
| **products.html** | Product master data management |
| **receipts.html** | Record incoming inventory |
| **deliveries.html** | Record outgoing inventory |
| **adjustments.html** | Handle inventory corrections |
| **transfers.html** | Move inventory between locations |
| **history.html** | View transaction audit trail |
| **settings.html** | System configuration |

---

## 🚨 Error Handling

Custom error classes in `utils/errors.js`:
- `ValidationError` - Input validation failures
- `AuthenticationError` - Auth/login failures
- `AuthorizationError` - Permission denied
- `NotFoundError` - Resource not found
- `OperationError` - Business logic failures

Errors are caught by `middleware/errorHandler.js` and returned as JSON responses.

---

## 📖 Usage Examples

### Create a Receipt
```bash
curl -X POST http://localhost:3000/api/operations/receipts \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "warehouse_id": 1,
    "product_id": 101,
    "quantity": 50,
    "notes": "Supplier delivery"
  }'
```

### Get Dashboard
```bash
curl http://localhost:3000/api/dashboard \
  -H "Authorization: Bearer <token>"
```

---

## 🔄 Development Workflow

1. **Create a feature branch** from `main`
2. **Make changes** and test locally (`npm test`)
3. **Commit changes** with descriptive messages
4. **Push to GitHub** and create a Pull Request
5. **Review and merge** into main branch
6. **Deploy** to production

---

## 📋 Environmental Variables

See `.env.example` for complete list:

```env
# Database
DB_HOST          # PostgreSQL host
DB_PORT          # PostgreSQL port
DB_NAME          # Database name
DB_USER          # Database user
DB_PASSWORD      # Database password

# Server
PORT             # Server port (default: 3000)
NODE_ENV         # Environment (development/production/test)

# Security
JWT_SECRET       # Secret key for JWT signing
```

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📄 License

This project is part of the IMS (Inventory Management System) initiative.

---

## 👥 Team

**Inventory Operations Engine** (Person 3's Component)
- Handles all inventory operations and transactions
- Integrates with Person 1's database and Person 2's authentication
- Provides APIs for Person 4's frontend interface

---

## 📞 Support

For issues, bugs, or questions:
1. Check existing issues on GitHub
2. Create a new issue with detailed description
3. Include error messages and steps to reproduce

---

## 🔄 Version History

- **v1.0.0** - Initial release
  - Core operations (receipts, deliveries, adjustments, transfers)
  - Dashboard with analytics
  - JWT authentication
  - Complete test coverage
  - PostgreSQL & in-memory store support

---

**Last Updated:** March 17, 2026

Built with ❤️ using Node.js & Express
