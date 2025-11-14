# Full-Stack Role-Based Authentication Application

A complete full-stack web application with role-based authentication (User/Admin) built with Node.js, Express, MongoDB, Next.js, and TypeScript.

## Features

- ✅ Role-based signup/login (User or Admin)
- ✅ Secure password storage with bcrypt
- ✅ JWT-based authentication
- ✅ Protected routes
- ✅ Role-specific dashboard headers
- ✅ Modern UI with TailwindCSS
- ✅ Form validation with react-hook-form

## Tech Stack

### Backend
- Node.js with Express
- MongoDB with Mongoose
- JWT for authentication
- bcrypt for password hashing
- CORS enabled

### Frontend
- Next.js 16 with TypeScript
- TailwindCSS for styling
- react-hook-form for form handling
- Axios for API calls
- Context API for state management

## Project Structure

```
.
├── backend/
│   ├── src/
│   │   ├── middleware/
│   │   │   └── auth.js          # JWT authentication middleware
│   │   ├── models/
│   │   │   └── User.js          # User model with roles
│   │   ├── routes/
│   │   │   └── auth.js          # Authentication routes
│   │   ├── utils/
│   │   │   ├── connectDb.js     # MongoDB connection
│   │   │   └── generateToken.js # JWT token generation
│   │   └── server.js            # Express server setup
│   └── package.json
│
└── frontend/
    ├── app/
    │   ├── login/
    │   │   └── page.tsx         # Login page
    │   ├── signup/
    │   │   └── page.tsx         # Signup page with role selection
    │   ├── dashboard/
    │   │   └── page.tsx         # Protected dashboard
    │   ├── layout.tsx           # Root layout
    │   └── page.tsx             # Home page (redirects)
    ├── contexts/
    │   └── AuthContext.tsx      # Authentication context
    ├── components/
    │   └── Providers.tsx        # Client component providers
    ├── lib/
    │   └── api.ts              # API utility functions
    └── package.json
```

## Setup Instructions

### Prerequisites
- Node.js (v18 or higher)
- MongoDB (local or MongoDB Atlas)
- npm or yarn

### Backend Setup

1. Navigate to the backend directory:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file in the backend directory:
```bash
cp .env.example .env
```

4. Update the `.env` file with your MongoDB connection string and JWT secret:
```env
PORT=5000
MONGO_URI=mongodb://localhost:27017/auth-app
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
CLIENT_URL=http://localhost:3000
```

5. Start the backend server:
```bash
npm run dev
```

The backend will run on `http://localhost:5000`

### Frontend Setup

1. Navigate to the frontend directory:
```bash
cd frontend
```

2. Install dependencies (if not already installed):
```bash
npm install
```

3. Create a `.env.local` file in the frontend directory:
```bash
cp .env.example .env.local
```

4. Update `.env.local` with your backend API URL:
```env
NEXT_PUBLIC_API_URL=http://localhost:5000
```

5. Start the development server:
```bash
npm run dev
```

The frontend will run on `http://localhost:3000`

## API Endpoints

### POST `/auth/signup`
Create a new user account.

**Request Body:**
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123",
  "role": "user" // or "admin"
}
```

**Response:**
```json
{
  "user": {
    "id": "...",
    "name": "John Doe",
    "email": "john@example.com",
    "role": "user"
  },
  "token": "jwt-token-here"
}
```

### POST `/auth/login`
Login with email and password.

**Request Body:**
```json
{
  "email": "john@example.com",
  "password": "password123"
}
```

**Response:**
```json
{
  "user": {
    "id": "...",
    "name": "John Doe",
    "email": "john@example.com",
    "role": "user"
  },
  "token": "jwt-token-here"
}
```

### GET `/auth/me`
Get current user information (requires authentication).

**Headers:**
```
Authorization: Bearer <token>
```

**Response:**
```json
{
  "user": {
    "id": "...",
    "name": "John Doe",
    "email": "john@example.com",
    "role": "user"
  }
}
```

## Usage

1. **Sign Up**: Navigate to `/signup` and create an account. Select either "User" or "Admin" role.

2. **Login**: Navigate to `/login` and enter your credentials.

3. **Dashboard**: After successful login, you'll be redirected to `/dashboard` which shows:
   - Welcome message with your name and role
   - Profile information
   - Account status
   - Quick actions
   - Admin panel (if you're an admin)

4. **Logout**: Click the logout button in the dashboard header.

## Protected Routes

The dashboard route is protected and requires authentication. If you try to access it without being logged in, you'll be redirected to the login page.

## Security Features

- Passwords are hashed using bcrypt (10 salt rounds)
- JWT tokens expire after 7 days
- CORS is configured to allow requests from the frontend
- Authentication middleware validates tokens on protected routes
- Email addresses are stored in lowercase for consistency

## Development

### Backend
- Development mode with auto-reload: `npm run dev`
- Production mode: `npm start`

### Frontend
- Development mode: `npm run dev`
- Build for production: `npm run build`
- Start production server: `npm start`

## Notes

- Make sure MongoDB is running before starting the backend
- The JWT secret should be a strong, random string in production
- Update CORS settings if deploying to different domains
- The application uses localStorage to store JWT tokens

## License

ISC

