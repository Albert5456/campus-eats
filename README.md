# Campus Eats - VVU Cafeteria Food Pre-ordering App

Campus Eats is a production-grade Flutter application designed for students and administrators at Valley View University (VVU). It streamlines the food ordering process, reducing wait times and ensuring stock availability through real-time synchronization.

## 🚀 Features

### Core Functionality
- **Authentication**: Secure email/password login with Firebase Auth.
- **Role-Based Access**: Specialized interfaces for **Students** (ordering) and **Cafeteria Admins** (management).
- **Real-Time Menu**: Dynamic list of meals with price (GHS), stock tracking, and categories (Breakfast, Lunch, Snacks, etc.).
- **Offline-First Cart**: Powered by **Hive**, the shopping cart persists across app restarts and allows browsing without a connection.
- **Atomic Transactions**: Orders are placed using Firestore Transactions to ensure stock is checked and decremented correctly before any order is finalized.
- **Order History**: Track the live status of your food (Pending -> Preparing -> Ready -> Completed).

### Advanced Features (Implemented)
- **Stock Alerts**: Admin dashboard automatically highlights items with stock below 5 for proactive restocking.
- **Search & Filter**: Seamlessly search for meals and filter by categories to find exactly what you're craving.
- **Biometric Login**: Secure and fast login using Fingerprint/Face ID (stored locally via Secure Storage).
- **Optimistic UI Updates**: Admin and Student interactions feel instant, even with background cloud sync.

## 📊 Firestore Data Model

```text
/users (Collection)
  |-- {uid} (Document)
  |     |-- name: "John Doe"
  |     |-- email: "john@example.com"
  |     |-- isAdmin: Boolean
  |     |-- ordersCount: Integer
  |     |-- /orders (Sub-collection)
  |           |-- {orderId} (Order Copy for history)
  |
/menu (Collection)
  |-- {itemId} (Document)
  |     |-- name: "Jollof Rice"
  |     |-- price: 25.0
  |     |-- description: "Ghanaian Jollof..."
  |     |-- imageUrl: "{storage_url}"
  |     |-- stock: 20
  |     |-- category: "Lunch"
  |     |-- averageRating: 4.5
  |     |-- ratingCount: 12
  |
/orders (Collection)
  |-- {orderId} (Document)
  |     |-- userId: "{uid}"
  |     |-- userName: "John Doe"
  |     |-- items: List<CartItem>
  |     |-- totalPrice: 25.0
  |     |-- status: "pending" | "preparing" | "ready" | "completed"
  |     |-- timestamp: ServerTimestamp
  |     |-- rating: Double?
  |     |-- comment: String?
```

## 🔐 Security Rules
Strict RLS (Row Level Security) is implemented in `firestore.rules`:
- **Students**: Read-only access to `menu`, full access to their own `orders` in their sub-collection.
- **Admins**: Write access to `menu`, read access to all `orders` in the main collection to track cafeteria workload.

## 🛠 Tech Stack
- **Framework**: Flutter
- **Database/Cloud**: Firebase (Auth, Firestore, Storage)
- **Local Persistence**: Hive (Offline Cart)
- **State Management**: Provider (MVVM Architecture)
- **Security**: fingerprint/biometrics (local_auth + secure_storage)

## 🏗 Architecture
The project follows the **MVVM (Model-View-ViewModel)** architecture:
- `models/`: Plain data objects with fromMap/toMap converters.
- `services/`: Low-level database and logic management (Firebase, Hive, Biometrics).
- `viewmodels/`: Business logic and state management using ChangeNotifiers.
- `screens/`: Highly interactive UI components reacting to State changes.

## 🐛 Known Limitations
- Image uploading requires a stable connection to Firebase Storage.
- Real-time notifications (FCM) are planned but currently simulated via live Firestore stream listeners.
