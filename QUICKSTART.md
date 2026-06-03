# 🚀 Quick Start Guide - CS Collection

## Get Started in 3 Steps

### 1️⃣ Install Dependencies
```bash
npm install
```

### 2️⃣ Run Development Server
```bash
npm run dev
```

### 3️⃣ Open in Browser
Visit `http://localhost:5173` (or the URL shown in terminal)

---

## 🎯 What to Try First

### As a Customer (User)

1. **Browse Products**
   - Go to home page
   - Search or filter products by category
   - Click on any product to view details

2. **Create an Account**
   - Click "Register" in navbar
   - Fill in your details
   - Or use "User Demo" button for quick access

3. **Shop**
   - Add products to cart
   - Save favorites to wishlist
   - Go to cart and proceed to checkout

4. **Complete Purchase**
   - Enter shipping address
   - System calculates delivery fee based on pincode
   - Choose payment method (UPI or PayPal)
   - Place order and view confirmation

5. **Track Orders**
   - Click "Orders" in navbar
   - View all your orders with status
   - See detailed order information

### As an Admin

1. **Login as Admin**
   - Email: `admin@cscollection.com`
   - Password: `admin123`
   - Or click "Admin Demo" button

2. **View Dashboard**
   - See total users, products, orders, revenue
   - Monitor order status overview
   - Quick access to all admin functions

3. **Manage Products**
   - Add new products with images
   - Edit existing products
   - Update stock levels
   - Delete products

4. **Manage Orders**
   - View all customer orders
   - Update order status:
     - Pending → Shipped → Delivered
   - View detailed order information

5. **View Users**
   - See all registered users
   - Monitor user activity

---

## 💡 Key Features to Test

### ✅ Shopping Cart
- Add items from product page or card
- Adjust quantities
- Remove items
- See real-time total calculation

### ❤️ Wishlist
- Save products for later
- Move wishlist items to cart
- Remove from wishlist

### 🛒 Checkout Process
- **Step 1**: Enter shipping details
- **Step 2**: Pincode-based delivery fee:
  - 400001-400100 → ₹20 (0-20 km)
  - 400101-410000 → ₹50 (70-200 km)
  - Others → ₹70 (200+ km)
- **Step 3**: Choose payment method
- **Step 4**: Place order

### 📱 Payment Methods
- **UPI**: Shows QR code, simulates verification
- **PayPal**: Simulates PayPal payment flow

### 📊 Admin Features
- Real-time statistics
- Product CRUD operations
- Order status management
- User management

---

## 🎨 UI/UX Features

- **Smooth Animations**: Powered by Framer Motion
- **Toast Notifications**: Success/error messages
- **Loading States**: Spinners during operations
- **Responsive Design**: Works on all devices
- **Hover Effects**: Interactive elements
- **Gradient Themes**: Modern pink-purple scheme

---

## 📝 Sample Test Scenarios

### Scenario 1: Complete Purchase Flow
1. Register as new user
2. Browse products
3. Add 3 items to cart
4. Save 2 items to wishlist
5. Checkout with pincode 400050
6. Pay with UPI
7. View order in history

### Scenario 2: Admin Product Management
1. Login as admin
2. Go to Products
3. Add new product:
   - Name: "Crystal Vase"
   - Price: 1599
   - Category: Gift Items
   - Stock: 20
4. Edit a product's stock
5. View product in user view

### Scenario 3: Order Management
1. Login as admin
2. Go to Orders
3. View order details
4. Update status from Pending → Shipped
5. Logout and login as user
6. Check updated status in order history

---

## 🔍 Explore the Code

### Key Files to Check Out

- `src/context/AuthContext.tsx` - Authentication logic
- `src/context/CartContext.tsx` - Shopping cart management
- `src/pages/Checkout.tsx` - Checkout process
- `src/pages/AdminDashboard.tsx` - Admin interface
- `src/services/storage.ts` - Data persistence
- `src/utils/helpers.ts` - Utility functions

---

## 🎓 Learning Points

This project demonstrates:

1. **React Best Practices**
   - Context API for state management
   - Custom hooks
   - Component composition
   - Protected routes

2. **TypeScript**
   - Type safety
   - Interface definitions
   - Type inference

3. **Tailwind CSS**
   - Utility-first approach
   - Responsive design
   - Custom gradients

4. **E-Commerce Features**
   - Shopping cart logic
   - Order management
   - User authentication
   - Payment simulation

---

## 🐛 Troubleshooting

### Issue: Build fails
```bash
# Clear node_modules and reinstall
rm -rf node_modules package-lock.json
npm install
```

### Issue: Port already in use
```bash
# Kill process on port 5173
# Linux/Mac:
lsof -ti:5173 | xargs kill -9

# Windows:
netstat -ano | findstr :5173
taskkill /PID <PID> /F
```

### Issue: LocalStorage data corrupt
- Open browser DevTools
- Go to Application → Local Storage
- Clear all CS Collection data
- Refresh page

---

## 📚 Next Steps

1. **Customize Products**
   - Add your own products via admin panel
   - Update images, prices, descriptions

2. **Modify Design**
   - Change color scheme in Tailwind classes
   - Update gradients
   - Modify layouts

3. **Extend Features**
   - Add product reviews
   - Implement search filters
   - Create discount system

4. **Deploy**
   - Build: `npm run build`
   - Deploy `dist` folder to any static host
   - Recommended: Vercel, Netlify, GitHub Pages

---

## 🎉 Have Fun!

This is a fully functional e-commerce platform. Explore, experiment, and enjoy!

**Questions?** Check the main README.md for detailed documentation.
