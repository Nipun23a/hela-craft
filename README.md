# Hela Craft

A Flutter-based e-commerce marketplace for small and medium enterprises (SMEs) to sell handcrafted products. Hela Craft connects artisans with buyers, providing dedicated dashboards for both sellers and buyers.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Data Models](#data-models)
- [Services](#services)
- [Screens](#screens)
- [Firebase Setup](#firebase-setup)

---

## Overview

Hela Craft is a cross-platform mobile and web application built with Flutter that serves as a marketplace for handcrafted goods. The platform supports two user roles:

- **Sellers** — artisans who list, manage, and track sales of their handcrafted products
- **Buyers** — customers who browse, cart, and purchase products

---

## Features

### Buyer Features
- Browse and search the product catalog
- View product details with images and descriptions
- Add items to cart and manage cart contents
- Checkout with delivery address and phone number entry
- Automatic free delivery on orders over 100 units
- View full order history with status tracking

### Seller Features
- Add, edit, and delete product listings with image uploads
- Set product prices, stock levels, and categories
- Activate or deactivate product listings
- View a business analytics dashboard:
  - Total revenue, order count, customer count, product count
  - Monthly sales trend chart
  - Category distribution chart
  - Best-selling products
  - Low-stock alerts
- Track and update incoming order statuses

### Shared Features
- Email/password authentication with role-based routing
- User profile management (name, email, password)
- Persistent local session storage
- Real-time data updates via Firestore streams

---

## Tech Stack

| Category | Technology |
|---|---|
| Language | Dart (SDK ^3.7.0) |
| Framework | Flutter |
| Authentication | Firebase Auth ^4.4.0 |
| Database | Cloud Firestore ^4.17.5 |
| File Storage | Firebase Storage ^11.7.7 |
| State Management | Provider ^6.0.5 |
| Charts | FL Chart ^0.71.0 |
| Fonts | Google Fonts ^6.2.1 |
| Local Storage | Shared Preferences ^2.5.3 |
| Image Handling | Image Picker ^1.1.2 |
| Utilities | UUID ^4.5.1, Intl ^0.20.2, HTTP ^1.3.0 |

---

## Architecture

The project follows a layered architecture with clear separation of concerns:

```
UI (screens/) → Services (services/) → Firebase (Firestore / Auth / Storage)
                     ↓
               Models (models/)
```

- **Models** — Plain Dart classes representing domain entities
- **Services** — Business logic and all Firebase interactions
- **Screens** — Flutter UI components consuming services via Provider

---

## Prerequisites

- Flutter SDK 3.7.0 or higher
- Dart SDK ^3.7.0
- A Firebase project with Android and iOS apps configured
- Android Studio / Xcode (for mobile builds) or a compatible browser (for web)

---

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/Nipun23a/hela-craft.git
cd hela-craft
```

### 2. Install Dependencies

```bash
flutter pub get
```

### 3. Configure Firebase

1. Create a Firebase project at [console.firebase.google.com](https://console.firebase.google.com)
2. Enable **Authentication** (Email/Password), **Cloud Firestore**, and **Firebase Storage**
3. Download and place the configuration files:
   - `google-services.json` → `android/app/`
   - `GoogleService-Info.plist` → `ios/Runner/`
4. Update `lib/firebase_options.dart` with your project credentials (or use the FlutterFire CLI: `flutterfire configure`)

### 4. Run the App

```bash
# Run on connected device or emulator
flutter run

# Run on web
flutter run -d chrome

# Build APK
flutter build apk
```

---

## Project Structure

```
hela-craft/
├── lib/
│   ├── main.dart                    # App entry point, routing
│   ├── firebase_options.dart        # Firebase multi-platform config
│   ├── models/
│   │   ├── user_model.dart
│   │   ├── product_model.dart
│   │   ├── cart_model.dart
│   │   └── order_model.dart
│   ├── services/
│   │   ├── auth_service.dart
│   │   ├── product_service.dart
│   │   ├── cart_service.dart
│   │   ├── order_service.dart
│   │   ├── dashboard_service.dart
│   │   ├── storage_service.dart
│   │   └── firestore_service.dart
│   ├── screens/
│   │   ├── getstart.dart            # Splash / landing screen
│   │   ├── login_screen.dart
│   │   ├── signup_screen.dart
│   │   ├── profile_screen.dart
│   │   ├── setting_screen.dart
│   │   ├── product_screen.dart
│   │   ├── add_product_screen.dart
│   │   ├── edit_product_screen.dart
│   │   ├── product_details_screen.dart
│   │   ├── order_screen.dart
│   │   ├── analytical_screen.dart
│   │   ├── seller_home_screen.dart
│   │   ├── seller_order_scree.dart
│   │   └── buyer/
│   │       ├── buyer_home_screen.dart
│   │       ├── buyer_product_screen.dart
│   │       ├── buyer_product_detail.dart
│   │       ├── buyer_cart_screen.dart
│   │       ├── buyer_checkout_screen.dart
│   │       ├── buyer_history_screen.dart
│   │       └── buyer_profile_screen.dart
│   └── widgest/
│       ├── product_card.dart
│       └── custom_button.dart
├── assets/
│   ├── icon/
│   │   └── app_icon.png
│   └── images/                      # Product and UI images
├── android/                         # Android platform files
├── ios/                             # iOS platform files
├── web/                             # Web platform files
├── linux/                           # Linux platform files
├── macos/                           # macOS platform files
├── windows/                         # Windows platform files
├── pubspec.yaml
└── analysis_options.yaml
```

---

## Data Models

### UserModel
| Field | Type | Description |
|---|---|---|
| `uid` | String | Unique user identifier |
| `email` | String | User email address |
| `name` | String | Full name |
| `role` | String | `"buyer"` or `"seller"` |

### ProductModel
| Field | Type | Description |
|---|---|---|
| `id` | String | Product ID |
| `name` | String | Product name |
| `description` | String | Product description |
| `price` | double | Price |
| `stock` | int | Available quantity |
| `category` | String | Product category |
| `status` | ProductStatus | `Active`, `Draft`, or `OutOfStock` |
| `rating` | double | Average rating |
| `imageUrl` | String | Firebase Storage URL |
| `sellerId` | String | Owning seller's UID |

### CartModel
| Field | Type | Description |
|---|---|---|
| `buyerId` | String | Owning buyer's UID |
| `productIds` | List\<String\> | Product IDs in cart |

### OrderModel
| Field | Type | Description |
|---|---|---|
| `id` | String | Order ID |
| `buyerId` | String | Placing buyer's UID |
| `productIds` | List\<String\> | Ordered product IDs |
| `totalPrice` | double | Total order amount |
| `status` | String | `processing`, `shipped`, `completed`, or `cancelled` |
| `orderAddress` | String | Delivery address |
| `orderPhone` | String | Contact phone number |
| `orderDate` | Timestamp | Order creation time |

---

## Services

### AuthService
Manages authentication and user profiles.
- `signUp()` — Register a new buyer or seller
- `loginAndGetRole()` — Authenticate and return user role
- `logout()` — Sign out and clear local storage
- `updateProfile()` — Update name and email
- `updatePassword()` — Change password with reauthentication
- `getLocalUser()` — Retrieve cached session data
- `getUserById()` / `getUsersByIds()` — Fetch user records from Firestore

### ProductService
Handles the product catalog.
- `addProduct()` — Create a new product listing
- `getProducts()` — Fetch all active products
- `getProductById()` — Fetch a single product
- `getProductsBySeller()` — Fetch a seller's products
- `updateProduct()` — Modify product details
- `deleteProduct()` — Remove a product
- `activateProduct()` / `deactivateProduct()` — Toggle listing status
- `getProductsStream()` — Real-time product stream
- `getNewlyAddedProducts()` — Fetch recently listed products
- `getRandomFeaturedProducts()` — Fetch featured products
- `getProductsByIds()` — Batch product lookup

### CartService
Manages the shopping cart.
- `hasActiveCart()` — Check whether the buyer has an active cart
- `addItemToCart()` — Add a product (prevents duplicates)
- `removeProductFromCart()` — Remove a single item
- `removeCart()` — Clear the entire cart
- `getCartByBuyerId()` — Fetch or create a buyer's cart

### OrderService
Handles order placement and management.
- `createOrder()` — Place a new order
- `getOrdersByBuyerId()` — Fetch buyer's order history
- `getOrdersBySellerId()` — Fetch seller's received orders
- `updateOrderStatus()` — Update order status (deducts stock on shipment)
- `getAllOrders()` — Fetch all orders (admin use)

### DashboardService
Provides seller analytics.
- `getDashboardData()` — Key metrics (revenue, orders, customers, products)
- `getRecentOrders()` — Latest orders for a seller
- `getLowStockItems()` — Products below stock threshold
- `getMonthlyOrdersData()` — Chart data for the current month
- `getOrdersForMonth()` — Historical monthly analytics
- `getBestSellingProducts()` — Top-performing products

### StorageService
Manages cloud file storage.
- `uploadImage()` — Upload product images to Firebase Storage

---

## Screens

### Authentication
| Screen | Route | Description |
|---|---|---|
| GetStartedPage | `/` | Animated splash and landing screen |
| LoginScreen | `/login` | Email/password login |
| SignUpScreen | `/signup` | Registration with role selection |

### Buyer
| Screen | Route | Description |
|---|---|---|
| BuyerHomeScreen | `/buyerHome` | Featured and popular products |
| BuyerProductScreen | `/products` | Full product catalog |
| BuyerProductDetail | `/productDetails` | Product details (dynamic route) |
| BuyerCartScreen | `/cart` | Shopping cart |
| BuyerCheckoutScreen | `/checkout` | Order placement with delivery info |
| BuyerHistoryScreen | `/history` | Past orders |
| BuyerProfileScreen | `/profile` | Buyer profile management |

### Seller
| Screen | Route | Description |
|---|---|---|
| SellerHomeScreen | `/sellerHome` | Dashboard with key metrics |
| ProductScreen | `/sellerProducts` | Product listing management |
| AddProductScreen | `/addProduct` | Create a new product |
| EditProductScreen | `/editProduct` | Edit an existing product |
| OrderScreen | `/orders` | Incoming order management |
| AnalyticsScreen | `/analytics` | Sales charts and trends |
| ProfileScreen | `/profile` | Seller profile management |

---

## Firebase Setup

The app requires the following Firebase services:

| Service | Purpose |
|---|---|
| Firebase Auth | Email/password user authentication |
| Cloud Firestore | Product catalog, orders, cart, and user data |
| Firebase Storage | Product image uploads |

### Firestore Collections
- `users` — User profiles keyed by UID
- `products` — Product listings
- `carts` — Buyer carts keyed by buyer UID
- `orders` — Order records

### Security Rules
Configure Firestore and Storage security rules to restrict read/write access based on authenticated user roles before deploying to production.
