# ADBL Couture — Full Stack (Backend + Admin Panel)

## Quick Start

```bash
# 1. Install dependencies
npm install

# 2. Setup environment
cp .env.example .env
# Edit .env — fill in your DB credentials and secrets

# 3. Create the database
createdb adbl_db

# 4. Run migrations (creates all tables)
npm run db:migrate

# 5. Seed sample data + admin account
npm run db:seed

# 6. Start the server
npm run dev
```

## Access

| URL | What it is |
|-----|------------|
| `http://localhost:5000/admin` | Admin panel (in your browser) |
| `http://localhost:5000/api`   | REST API for your frontend |
| `http://localhost:5000/health`| Health check |

## Admin Login (after seeding)
- **Email:** admin@adbl.couture  
- **Password:** Admin@1234  
> Change this immediately after first login via the DB.

## Admin Panel Features
- **Dashboard** — live stats across all sections
- **Collections** — create, edit, delete with image upload
- **Products** — full CRUD, filter by collection/category
- **Orders** — view all orders, update status
- **Messages** — view contact enquiries, mark read, delete

## API Endpoints

### Auth
```
POST /api/auth/register
POST /api/auth/login
POST /api/auth/refresh
POST /api/auth/logout
GET  /api/auth/me        (protected)
```

### Products
```
GET /api/products
GET /api/products/:slug
GET /api/products/collections
GET /api/products/collections/:slug
```

### Orders (protected)
```
POST /api/orders
GET  /api/orders
GET  /api/orders/:id
PUT  /api/orders/:id/status   (admin only)
```

### Contact
```
POST /api/contact
GET  /api/contact             (admin only)
PUT  /api/contact/:id/read    (admin only)
DELETE /api/contact/:id       (admin only)
```

## Deploying to Railway

1. Push this folder to GitHub
2. Go to railway.app → New Project → Deploy from GitHub
3. Add a PostgreSQL plugin
4. Copy the `DATABASE_URL` Railway gives you and set these env vars:
   ```
   DB_HOST, DB_PORT, DB_NAME, DB_USER, DB_PASSWORD
   SESSION_SECRET=<random 32 char string>
   JWT_SECRET=<random string>
   JWT_REFRESH_SECRET=<random string>
   NODE_ENV=production
   ```
5. After deploy, run migrations:
   ```bash
   railway run npm run db:migrate
   railway run npm run db:seed
   ```
6. Visit `https://your-app.up.railway.app/admin`

## Project Structure

```
adbl-full/
├── src/
│   ├── server.js                  ← Entry point
│   ├── config/
│   │   ├── db.js                  ← PostgreSQL pool
│   │   ├── migrate.js             ← Create tables
│   │   └── seed.js                ← Sample data
│   ├── controllers/
│   │   ├── adminController.js     ← Admin HTML pages
│   │   ├── authController.js      ← API auth
│   │   ├── productController.js   ← API products
│   │   ├── orderController.js     ← API orders
│   │   └── contactController.js   ← API contact
│   ├── routes/
│   │   ├── admin.js               ← Admin routes
│   │   └── api.js                 ← API routes
│   └── middleware/
│       ├── auth.js                ← JWT + session guards
│       ├── errorHandler.js        ← Global errors
│       └── upload.js              ← Multer images
├── uploads/                       ← Uploaded images
├── .env.example
└── package.json
```
