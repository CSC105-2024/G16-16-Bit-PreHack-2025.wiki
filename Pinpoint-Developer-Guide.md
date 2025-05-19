
# 📌 Pinpoint Developer Documentation

## 📚 Table of Contents
- [Overview](#overview)
- [Project Structure](#project-structure)
- [Backend Architecture](#backend-architecture)
- [Frontend Architecture](#frontend-architecture)
- [Authentication](#authentication)
- [Data Models](#data-models)
- [Key Features](#key-features)
- [Development Setup](#development-setup)
- [API Documentation](#api-documentation)
- [Common Development Tasks](#common-development-tasks)

---

## 🧭 Overview
**Pinpoint** is a travel experience sharing platform that allows users to create and share location-based posts about their travels. Users can view posts on a map, filter them by location, and interact through upvotes and downvotes.

The app follows a client-server architecture:
- **Backend**: Node.js API built with [Hono.js](https://hono.dev/) & Prisma ORM
- **Frontend**: React app with context-based state management & React Router

---

## 🗂️ Project Structure

```

G16-16-Bit-PreHack-2025/
├── backend/             # Server-side code
│   ├── controllers/     # Request handlers
│   ├── middleware/      # Auth and other middleware
│   ├── models/          # Data access layer
│   ├── prisma/          # Database schema and migrations
│   ├── routes/          # API route definitions
│   ├── src/             # Core server implementation
│   └── util/            # Utility functions
│
└── frontend/            # Client-side code
├── public/          # Static assets
└── src/
├── components/  # React components
│   ├── auth/    # Authentication components
│   ├── layout/  # Layout components
│   └── posts/   # Post components
├── contexts/    # React contexts for state
└── pages/       # Page components

````

---

## ⚙️ Backend Architecture

The backend uses **Hono.js** for routing and middleware, **Prisma** for DB access, and **JWT** for auth.

### Key Components:
- **Routes**: `index.ts` maps endpoints to controllers
- **Controllers**: Handle logic & data flow
- **Models**: Prisma-powered data layer
- **Middleware**: JWT verification etc.
- **Utils**: Token handling, helpers

### Database:
- MySQL with schema defined in `schema.prisma`

---

## 🧩 Frontend Architecture

Frontend is built in **React**, using context-based state and **React Router**.

### Key Contexts:
- `AuthContext.jsx`: Manages login state
- `PostContext.jsx`: CRUD ops for posts

### Page Examples:
- `HomePage`: List of posts
- `PostDetailPage`: Detailed view
- `CreatePostPage`, `EditPostPage`
- `ProfilePage`
- `LoginPage`, `RegisterPage`

### Reusable Components:
- `PostCard`: One post preview
- `PostList`: Grid of posts
- `PostForm`: Create/edit form
- `MapView`: Google Maps display

### Routing:
Done in `App.jsx` w/ `ProtectedRoute` guarding private pages

---

## 🔐 Authentication

### Backend Flow:
1. User registers/logs in (`/auth/register` or `/auth/login`)
2. JWT token created & returned
3. Middleware verifies token on protected routes

### Frontend Flow:
- `AuthContext` holds auth state, login/register methods
- `localStorage` stores JWT token
- `ProtectedRoute` blocks unauth pages

---

## 🧱 Data Models

### Prisma DB Models

#### `User`
```ts
model User {
  id        Int      @id @default(autoincrement())
  username  String   @unique
  email     String   @unique
  password  String
  avatarUrl String?
  createdAt DateTime @default(now())
}
````

### Future Models

* `Post`: Travel experiences
* `Vote`: Upvotes & downvotes

### Frontend Post Format

```ts
{
  id: string,
  title: string,
  description: string,
  imageUrl: string,
  location: {
    lat: number,
    lng: number,
    address: string,
    city: string,
    country: string
  },
  author: {
    id: string,
    username: string,
    email: string,
    avatar: string,
    createdAt: string
  },
  upvotes: number,
  downvotes: number,
  createdAt: string,
  updatedAt: string
}
```

---

## 🚀 Key Features

### 1. Post Management

Handled by `PostContext`

* **Create**: `createPost()`
* **Read**: `fetchPosts()`, `fetchPostById()`
* **Update**: `updatePost()`
* **Delete**: `deletePost()`

### 2. Map Integration

* `MapView` renders maps via Google Maps API
* Posts linked to geolocation

### 3. Search & Filtering

* Search by title, desc, location
* Filter by country or city

---

## 🛠️ Development Setup

### ✅ Prerequisites

* Node.js (LTS)
* MySQL
* Google Maps API key

### 🐳 Backend Setup

```bash
cd backend
npm install
```

Create `.env`:

```env
DATABASE_URL = "mysql://user0:PASSWORD@cshackathon.sit.kmutt.ac.th:3306/group0_prehack"
SHADOW_DATABASE_URL = "mysql://user0:PASSWORD@cshackathon.sit.kmutt.ac.th:3306/group0_prehack_shadow"
JWT_SECRET="123456"
JWT_EXPIRES_IN="7d"
PORT=3000
```

Then:

```bash
npx prisma migrate dev
npm run dev
```

### 🌐 Frontend Setup

```bash
cd frontend
npm install
```

Create `.env`:

```env
VITE_GOOGLE_MAP_API="your-google-maps-api-key"
```

Run dev server:

```bash
npm run dev
```

---

## 📡 API Documentation

### 🔑 Auth Endpoints

#### `POST /auth/register`

* Registers a user
* **Body**: `{ username, email, password }`
* **Response**: `{ success, message, user, token }`

#### `POST /auth/login`

* Logs in user
* **Body**: `{ email, password }`
* **Response**: `{ success, message, user, token }`

#### `POST /auth/logout`

* Logs out user
* **Response**: `{ success, message }`

---

### 🔐 Protected Endpoints

> Requires JWT in cookie or `Authorization` header

#### `GET /api/users/me`

* Returns current user profile
* **Response**: `{ success, user }`

#### `GET /api/me`

* Auth check
* **Response**: `{ success, message }`

---

## 🧑‍💻 Common Development Tasks

### ➕ Add API Endpoint

* Create handler in `controllers/`
* Register in `routes/index.ts`

```ts
// Public
api.post('/endpoint', Controller.handler);

// Protected
protectedRoutes.get('/endpoint', Controller.handler);
```

### ➕ Add DB Model

1. Add to `schema.prisma`
2. Run:

```bash
npx prisma migrate dev --name add_model_name
```

3. Create model file in `/models`

### ➕ Add New Page

1. Create component in `/pages`
2. Add to `App.jsx`

```tsx
<Route path="/your-path" element={<YourPage />} />

// Protected:
<Route path="/your-path" element={
  <ProtectedRoute>
    <YourPage />
  </ProtectedRoute>
} />
```

### 🔐 Use Auth in Component

```tsx
import { useAuth } from '../contexts/AuthContext'

const Component = () => {
  const { isAuthenticated, user } = useAuth()

  // use isAuthenticated to show/hide features
}
```


