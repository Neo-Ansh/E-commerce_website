<h1 align="center">E-Commerce Store 🛒</h1>

![Demo App](/frontend/public/screenshot-for-readme.png)

👉 [Video Tutorial on YouTube](https://youtu.be/sX57TLIPNx8)

---

## ✅ About This Project

A full-stack **MERN (MongoDB, Express, React, Node.js)** e-commerce store with advanced features:
  
- 🚀 Project Setup
- 🗄️ MongoDB & Redis Integration
- 💳 Stripe Payment Integration
- 🔐 Robust Authentication System (JWT Access/Refresh Tokens)
- 📝 User Signup & Login
- 🛒 Product & Category Management
- 📦 Shopping Cart Functionality
- 💰 Checkout with Stripe
- 🏷️ Coupon Code System
- 👑 Admin Dashboard with Sales Analytics
- 🎨 Tailwind CSS Design
- 🔒 Data Protection & Security Best Practices
- 🚀 Caching with Redis for Performance
- ⌛ And much more...

---

## ⚡ Setup Environment Variables

Create a `.env` file in the `backend/` folder with the following:

```env
PORT=5000
MONGO_URI=your_mongo_uri
UPSTASH_REDIS_URL=your_redis_url
ACCESS_TOKEN_SECRET=your_access_token_secret
REFRESH_TOKEN_SECRET=your_refresh_token_secret
CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
STRIPE_SECRET_KEY=your_stripe_secret_key
CLIENT_URL=http://localhost:5173
NODE_ENV=development
