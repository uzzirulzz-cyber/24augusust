# Digital Marketplace

A modern, full-featured digital marketplace built with Node.js, Express, and MongoDB. Features a storefront for buyers, an admin panel, and a seller dashboard.

## Features

### Storefront (Buyer)
- Browse and search digital products
- Filter by category
- View product details and reviews
- Shopping cart functionality
- Checkout and order management
- Order history and downloads
- User profile management

### Seller Dashboard
- Upload and manage products
- Track sales and revenue
- View orders
- Manage product listings
- Sales analytics

### Admin Panel
- User management (activate/deactivate)
- Product moderation (approve/reject)
- Order management
- Sales reports and analytics
- Revenue tracking

## Tech Stack

- **Backend:** Node.js + Express.js
- **Database:** MongoDB
- **Authentication:** Sessions + Cookies + bcryptjs
- **Template Engine:** EJS
- **Frontend:** HTML5 + CSS3 + Vanilla JavaScript
- **Security:** Password hashing, session management

## Prerequisites

- Node.js (v14 or higher)
- MongoDB (local or MongoDB Atlas)
- npm or yarn

## Installation & Setup

### 1. Clone or Create Project

```bash
cd marketplace-app
npm install
```

### 2. Configure Environment

Edit `.env` file with your MongoDB connection string:

```
MONGODB_URI=mongodb+srv://new:KgSqbhLKjBK3R8lN@cluster0.mfghk5u.mongodb.net/?appName=Cluster0
PORT=3000
SESSION_SECRET=your-secret-key-change-in-production
NODE_ENV=development
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Start the Server

**Development (with auto-reload):**
```bash
npm run dev
```

**Production:**
```bash
npm start
```

Server will run on `http://localhost:3000`

## Project Structure

```
marketplace-app/
├── models/              # MongoDB schemas
│   ├── User.js
│   ├── Product.js
│   └── Order.js
├── routes/              # Route handlers
│   ├── auth.js         # Authentication routes
│   ├── storefront.js   # Buyer routes
│   ├── seller.js       # Seller routes
│   └── admin.js        # Admin routes
├── middleware/          # Custom middleware
│   └── auth.js         # Authentication checks
├── public/             # Static files
│   ├── css/
│   │   └── style.css
│   └── js/
│       └── main.js
├── views/              # EJS templates
│   ├── index.ejs
│   ├── auth/           # Login, register, profile
│   ├── storefront/     # Buyer templates
│   ├── seller/         # Seller templates
│   ├── admin/          # Admin templates
│   ├── 404.ejs
│   └── error.ejs
├── server.js           # Main server file
├── package.json
├── .env               # Environment variables
└── .gitignore
```

## Usage

### For Buyers

1. **Register** as a buyer
2. **Browse Products** - Filter by category or search
3. **Add to Cart** - Click "Add to Cart" on product page
4. **Checkout** - Provide shipping info and payment details
5. **View Orders** - Track purchases in "My Purchases"

### For Sellers

1. **Register** as a seller
2. **Go to Seller Dashboard** - Accessible from navbar
3. **Upload Products** - Add new digital products
4. **Track Sales** - View orders and revenue
5. **Manage Listings** - Edit or delete products

### For Admins

1. **Admin login** (manually set role in MongoDB)
2. **Access Admin Panel** - `/admin` route
3. **Manage Users** - Activate/deactivate accounts
4. **Approve Products** - Review and approve seller products
5. **View Reports** - Sales analytics and revenue tracking

## Database Models

### User
```javascript
{
  name, email, password, role (buyer/seller/admin),
  avatar, bio, isActive, createdAt
}
```

### Product
```javascript
{
  title, description, price, category, seller (ref),
  image, downloads, rating, reviews [], isActive, createdAt
}
```

### Order
```javascript
{
  orderNumber, buyer (ref), items [], totalAmount,
  status, paymentStatus, shippingAddress, createdAt
}
```

## API Endpoints

### Authentication
- `GET/POST /auth/login` - User login
- `GET/POST /auth/register` - User registration
- `GET /auth/logout` - Logout
- `GET/POST /auth/profile` - User profile

### Storefront
- `GET /storefront/products` - Browse products
- `GET /storefront/product/:id` - Product details
- `POST /storefront/cart/add` - Add to cart
- `GET /storefront/cart` - View cart
- `POST /storefront/checkout` - Process order
- `GET /storefront/order/:id` - Order confirmation

### Seller
- `GET /seller/dashboard` - Seller dashboard
- `GET /seller/products` - My products
- `GET/POST /seller/product/new` - Add product
- `GET/POST /seller/product/:id/edit` - Edit product
- `POST /seller/product/:id/delete` - Delete product
- `GET /seller/sales` - Sales history

### Admin
- `GET /admin` - Admin dashboard
- `GET /admin/users` - Manage users
- `POST /admin/users/:id/deactivate` - Deactivate user
- `GET /admin/products` - Manage products
- `POST /admin/products/:id/approve` - Approve product
- `GET /admin/orders` - Manage orders
- `POST /admin/orders/:id/status` - Update order status
- `GET /admin/reports` - Sales reports

## Security Considerations

1. **Change SESSION_SECRET** in production
2. **Enable HTTPS** in production
3. **Use environment variables** for sensitive data
4. **Implement rate limiting** for API endpoints
5. **Validate all inputs** on both client and server
6. **Use CSRF protection** for forms
7. **Implement proper CORS** if needed
8. **Add payment gateway integration** (Stripe, PayPal)

## Deployment

### To Azure (Recommended)
```bash
# Install Azure CLI
az login
az webapp up --name your-app-name --resource-group your-resource-group
```

### To Heroku
```bash
heroku login
heroku create your-app-name
git push heroku main
```

### To DigitalOcean
```bash
# Use DigitalOcean App Platform
# Connect your GitHub repo and deploy
```

## Features to Add

- [ ] Payment gateway integration (Stripe/PayPal)
- [ ] Email notifications
- [ ] File upload for digital products
- [ ] Product reviews and ratings
- [ ] Wishlist functionality
- [ ] User messaging system
- [ ] API documentation (Swagger)
- [ ] Unit and integration tests
- [ ] Performance optimization (caching, CDN)
- [ ] Multi-language support
- [ ] Two-factor authentication

## Troubleshooting

**MongoDB connection error:**
- Verify connection string in `.env`
- Check MongoDB Atlas IP whitelist

**Session not persisting:**
- Ensure MongoDB session store is configured
- Check browser cookie settings

**Products not displaying:**
- Verify product `isActive` flag is true
- Check seller account status

## Contributing

Pull requests are welcome. For major changes, open an issue first to discuss proposed changes.

## License

MIT

## Support

For issues and questions, create an issue on the project repository.

## Author

Digital Marketplace Team

---

**Version:** 1.0.0  
**Last Updated:** 2024
# 24augusust
