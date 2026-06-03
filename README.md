# 🎁 CS Collection - E-Commerce Website

A full-featured, production-ready e-commerce web application for selling gift items and ladies accessories. Built with React, TypeScript, Tailwind CSS, and modern web technologies.

## ✨ Features

### 👤 User Features
- **Authentication System**
  - User registration and login
  - JWT-based session management
  - Role-based access control (User/Admin)
  
- **Shopping Experience**
  - Browse products with category filters
  - Search functionality
  - Product details page
  - Add to cart with quantity control
  - Wishlist management
  - Move items from wishlist to cart

- **Checkout & Orders**
  - Complete checkout flow with shipping address
  - Distance-based delivery fee calculation (Minimum ₹35):
    - 0-20 km: ₹35
    - 20-200 km: ₹60
    - 200+ km: ₹90
  - Multiple payment options (PayPal & UPI)
  - Order history with detailed tracking
  - Email notifications (simulated)

### 👑 Admin Features
- **Dashboard**
  - Total users, products, orders, and revenue statistics
  - Order status overview
  - Quick action shortcuts

- **Product Management**
  - Add new products
  - Edit existing products
  - Delete products
  - Stock management
  - Product categorization

- **Order Management**
  - View all orders
  - Update order status (Pending → Shipped → Delivered)
  - Detailed order information
  - Customer details

- **User Management**
  - View all registered users
  - User information dashboard

## 🚀 Tech Stack

- **Frontend**: React 18 + TypeScript
- **Styling**: Tailwind CSS
- **Animations**: Framer Motion
- **Routing**: React Router v6
- **Icons**: Lucide React
- **Build Tool**: Vite
- **State Management**: React Context API
- **Storage**: localStorage (simulates backend)

## 🎨 Design Features

- Meesho-style modern UI
- Smooth animations and transitions
- Responsive design (mobile, tablet, desktop)
- Gradient backgrounds and cards
- Hover effects and micro-interactions
- Toast notifications
- Loading spinners
- Modal dialogs

## 📦 Installation & Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd cs-collection
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Run development server**
   ```bash
   npm run dev
   ```

4. **Build for production**
   ```bash
   npm run build
   ```

## 🔑 Demo Credentials

### Admin Account
- **Email**: admin@cscollection.com
- **Password**: admin123

### User Account (Create New)
- Register a new user account through the registration page
- Or use the "User Demo" button on the login page

## 📱 Pages & Routes

### Public Routes
- `/` - Home page with product listing
- `/login` - User login
- `/register` - User registration
- `/product/:id` - Product details

### Protected User Routes
- `/cart` - Shopping cart
- `/wishlist` - Saved products
- `/checkout` - Checkout process
- `/orders` - Order history

### Protected Admin Routes
- `/admin` - Admin dashboard
- `/admin/products` - Product management
- `/admin/orders` - Order management
- `/admin/users` - User management

## 🎯 Key Functionalities

### 1. Authentication Flow
- Register new users with validation
- Login with email and password
- JWT token simulation
- Persistent sessions using localStorage
- Protected routes based on user role

### 2. Shopping Flow
```
Browse Products → Add to Cart/Wishlist → Checkout → 
Enter Shipping Details → Calculate Delivery → Choose Payment → 
Place Order → Order Confirmation → View Order History
```

### 3. Admin Flow
```
Login as Admin → View Dashboard → Manage Products/Orders/Users → 
Update Order Status → Monitor Business Metrics
```

### 4. Payment Integration
- **UPI**: Simulated QR code scanner
- **PayPal**: Simulated PayPal button
- Both methods trigger order placement

### 5. Delivery Fee Calculation
The system automatically calculates delivery fees based on the pincode:
- Extracts pincode from shipping address
- Simulates distance calculation
- Applies appropriate delivery charges
- Displays total including delivery

## 🗂️ Project Structure

```
src/
├── components/          # Reusable components
│   ├── Navbar.tsx
│   ├── Footer.tsx
│   ├── ProductCard.tsx
│   ├── ProtectedRoute.tsx
│   ├── LoadingSpinner.tsx
│   └── Toast.tsx
├── pages/              # Page components
│   ├── Home.tsx
│   ├── Login.tsx
│   ├── Register.tsx
│   ├── ProductDetails.tsx
│   ├── Cart.tsx
│   ├── Wishlist.tsx
│   ├── Checkout.tsx
│   ├── OrderHistory.tsx
│   ├── AdminDashboard.tsx
│   ├── AdminProducts.tsx
│   ├── AdminOrders.tsx
│   └── AdminUsers.tsx
├── context/            # React Context providers
│   ├── AuthContext.tsx
│   ├── CartContext.tsx
│   ├── WishlistContext.tsx
│   └── ProductContext.tsx
├── services/           # Service layer
│   └── storage.ts
├── utils/             # Utility functions
│   ├── helpers.ts
│   └── cn.ts
├── types/             # TypeScript types
│   └── index.ts
└── App.tsx            # Main app component
```

## 🎨 UI Components

### Product Card
- Product image with hover effects
- Add to cart/wishlist buttons
- Stock indicator
- Price display
- Category badge

### Toast Notifications
- Success messages (green)
- Error messages (red)
- Info messages (blue)
- Auto-dismiss with animation

### Loading States
- Spinner for async operations
- Skeleton screens (optional)
- Disabled states during loading

## 💾 Data Storage

The application uses localStorage to simulate a backend database:

- **Users**: Stored with hashed passwords (simulated)
- **Products**: Pre-populated with 12+ sample products
- **Orders**: Created during checkout
- **Cart**: Persisted across sessions
- **Wishlist**: Persisted across sessions

## 🔒 Security Features

- Password validation (minimum 6 characters)
- Email validation
- Protected routes with authentication checks
- Role-based access control
- XSS protection (React's built-in escaping)

## 🌟 Best Practices

- Clean, modular code structure
- TypeScript for type safety
- Reusable components
- Context API for state management
- Responsive design
- Error handling
- Loading states
- User feedback (toasts)
- Accessibility considerations

## 📈 Future Enhancements

- [ ] AI-based product recommendations
- [ ] Coupon and discount system
- [ ] Product reviews and ratings
- [ ] Advanced search and filters
- [ ] Real backend integration
- [ ] Email service integration
- [ ] Payment gateway integration
- [ ] Mobile app version
- [ ] Multi-language support
- [ ] Dark mode

## 🤝 Contributing

This is a demonstration project. Feel free to fork and modify for your needs.

## 📄 License

MIT License - feel free to use this project for learning or commercial purposes.

## 📞 Support

For any questions or issues, please check the code comments or reach out to the development team.

---

**Built with ❤️ using React, TypeScript, and Tailwind CSS**
