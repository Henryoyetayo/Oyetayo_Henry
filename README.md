# Haek's Styles - Native & African Fashion Platform

A premium e-commerce platform for Native and African-inspired fashion, featuring a robust shopping cart, checkout system, and admin dashboard.

## 🚀 Getting Started
Make sure the device is connected to the INTERNET
### 1. Prerequisites
- **Node.js** (v14 or higher)
- **XAMPP** (or any MySQL server)
- **Web Browser** (Chrome, Firefox, Edge, etc.)

### 2. Database Setup
1. Start **Apache** and **MySQL** in your XAMPP Control Panel.
2. Go to [http://localhost/phpmyadmin](http://localhost/phpmyadmin).
3. Create a new database named `haeks_styles`.
4. The `backend/schema.sql` file will be auto-imported when the server starts.

### 3. Backend Setup
1. Open a terminal in the `backend` folder.
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the server:
   ```bash
   npm start
   ```
   The API and frontend will both be served at **`http://localhost:4000`**.

### 4. Access the Website
- **Store Frontend**: [http://localhost:4000](http://localhost:4000)
- **Admin Login**: [http://localhost:4000/admin-login.html](http://localhost:4000/admin-login.html)
- **Admin Dashboard**: [http://localhost:4000/admin.html](http://localhost:4000/admin.html) (requires login)

### 5. Admin Credentials
| Field    | Value                   |
|----------|-------------------------|
| Email    | `admin@haeksstyles.com` |
| Password | `admin123`              |

### 6. Seed Products (Optional)
To populate the store with sample products:
```bash
cd backend
node seed-products.js
```

## 🛠 Features
- **Product Gallery**: Browse the latest fashion with clear, non-cropped imagerynp.
- **Size Selection**: Choose from S, M, L, XL, XXL for every item.
- **Persistent Cart**: Items stay in your cart backed by the database.
- **Multi-step Checkout**: Billing → Shipping → Payment flow with order persistence.
- **User Profiles**: Manage addresses, view order history, and send messages.
- **Admin Dashboard**:
  - Manage Products (Add / Edit / Delete with image upload).
  - View and update Orders with detailed item summaries and sizes.
  - Track Deliveries and shipping addresses.
  - Customer management and analytics.
  - Message center with admin replies.
- **Custom UI**: Beautiful indigo/rose color palette with custom confirmation modals, lightbox, and slideshow.

## 📁 Project Structure
```
├── backend/
│   ├── server.js          # Express server entry point
│   ├── db.js              # MySQL database connection wrapper
│   ├── schema.sql         # Database table definitions
│   ├── seed-products.js   # Sample product seeder
│   ├── .env               # Environment variables (DB_HOST, DB_USER, etc.)
│   ├── routes/
│   │   ├── auth.js        # User registration & login
│   │   ├── products.js    # Product CRUD
│   │   ├── cart.js        # Shopping cart
│   │   ├── orders.js      # Order management
│   │   ├── admin.js       # Admin dashboard APIs
│   │   ├── addresses.js   # User addresses
│   │   └── messages.js    # Customer messages
│   └── uploads/           # Uploaded product images
├── frontend/
│   ├── index.html         # Homepage with slideshow
│   ├── products.html      # Product catalog
│   ├── cart.html          # Shopping cart
│   ├── checkout.html      # Multi-step checkout
│   ├── profile.html       # User profile & order history
│   ├── admin-login.html   # Admin login page
│   ├── admin.html         # Admin dashboard
│   ├── login.html         # User login
│   ├── signup.html        # User registration
│   ├── about.html         # About page
│   ├── contact.html       # Contact page
│   ├── services.html      # Services page
│   ├── styles.css         # Global stylesheet
│   ├── shared-components.js  # Shared header, footer, and utilities
│   └── images/            # Product and site assets
└── README.md
```

## ⚙️ Environment Variables
The backend reads from `backend/.env`:
```
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=
DB_NAME=haeks_styles
PORT=4000
```

## 📝 Troubleshooting
- **Port already in use?**: Run `netstat -ano | findstr :4000` to find the process, then `taskkill /PID <PID> /F` to stop it. Or change the `PORT` in `.env`.
- **Size showing N/A?**: The system defaults missing sizes to "M". Ensure you have run the latest server startup which auto-migrates the schema.
- **API Connection Error?**: Verify that your Node server is running on port 4000 and MySQL is active in XAMPP.
- **PowerShell script error?**: Run `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned` in PowerShell, then restart your terminal.

## 📄 License
© 2026 Haek's Styles. All rights reserved.
