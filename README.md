# TaskManager 🚀

A modern, full-stack collaborative task management application with **Notion-like workspace organization**. Built with Next.js, Express, MongoDB, and TypeScript.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Node](https://img.shields.io/badge/node-%3E%3D18.0.0-brightgreen.svg)
![TypeScript](https://img.shields.io/badge/typescript-5.0-blue.svg)

## ✨ Features

### 🏢 Organization & Workspace Management

- **Multi-workspace support** - Create and switch between organizations like Notion
- **Role-based access control** - Owner, Admin, and Member roles
- **Team collaboration** - Invite members and manage permissions
- **Data isolation** - Tasks are strictly scoped to each workspace

### ✅ Task Management

- Create, update, and delete tasks
- Priority levels (Low, Medium, High, Urgent)
- Importance matrix (Low, Medium, High, Critical)
- Real-time status tracking (To Do, In Progress, Review, Completed)
- Rich task details with activity logs
- Assign tasks to team members

### 🎨 Modern UI/UX

- Beautiful glassmorphism design
- Dark/Light theme support
- Responsive mobile-first layout
- Smooth animations with Framer Motion
- Real-time notifications

### 🔐 Authentication & Security

- JWT-based authentication
- Secure password hashing with bcrypt
- Email verification support
- Protected routes and middleware

## 🛠️ Tech Stack

### Frontend

- **Next.js 16** - React framework with App Router
- **TypeScript** - Type-safe development
- **TanStack Query** - Data fetching and caching
- **Tailwind CSS** - Utility-first styling
- **Shadcn UI** - Beautiful component library
- **Framer Motion** - Smooth animations
- **Sonner** - Toast notifications

### Backend

- **Node.js** - JavaScript runtime
- **Express** - Web framework
- **MongoDB** - NoSQL database
- **Mongoose** - ODM for MongoDB
- **JWT** - Authentication
- **Zod** - Schema validation
- **Socket.io** - Real-time features
- **Nodemailer** - Email functionality

## 🚀 Getting Started

### Prerequisites

- Node.js 18+
- MongoDB (local or Atlas)
- npm or yarn

### Installation

1. **Clone the repository**

```bash
git clone https://github.com/yourusername/TaskManager.git
cd TaskManager
```

2. **Install dependencies**

```bash
# Install backend dependencies
cd server
npm install

# Install frontend dependencies
cd ../client
npm install
```

3. **Environment Setup**

Create `.env` in the `server` directory:

```env
NODE_ENV=development
PORT=5000
MONGO_URI=mongodb://localhost:27017/taskmanager
JWT_SECRET=your_jwt_secret_key_here
JWT_EXPIRES_IN=7d
CLIENT_URL=http://localhost:3000

# Email Configuration (optional)
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your-email@gmail.com
EMAIL_PASS=your-app-password
```

Create `.env.local` in the `client` directory:

```env
NEXT_PUBLIC_API_URL=http://localhost:5000
```

4. **Run the application**

```bash
# Terminal 1 - Start backend
cd server
npm run dev

# Terminal 2 - Start frontend
cd client
npm run dev
```

5. **Access the application**

- Frontend: http://localhost:3000
- Backend API: http://localhost:5000

## 🐳 Docker Deployment

```bash
docker-compose up --build
```

This will start:

- MongoDB on port 27017
- Backend on port 5000
- Frontend on port 3000

## 📦 Project Structure

```
TaskManager/
├── client/                 # Next.js frontend
│   ├── app/               # App router pages
│   ├── components/        # React components
│   ├── context/           # React context providers
│   ├── hooks/             # Custom hooks
│   └── utils/             # Utility functions
├── server/                # Express backend
│   ├── src/
│   │   ├── controllers/   # Route controllers
│   │   ├── models/        # Mongoose models
│   │   ├── routes/        # API routes
│   │   ├── middlewares/   # Custom middleware
│   │   ├── repositories/  # Data access layer
│   │   └── validations/   # Zod schemas
│   └── uploads/           # User uploads
├── docker-compose.yml     # Docker configuration
└── render.yaml           # Render deployment config
```

## 🔑 API Endpoints

### Authentication

- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/me` - Get current user

### Organizations

- `GET /api/organizations/my` - Get user's organizations
- `POST /api/organizations` - Create organization
- `GET /api/organizations/:id` - Get organization details
- `POST /api/organizations/:id/members` - Add member

### Tasks

- `GET /api/tasks?orgId=:id` - Get tasks for organization
- `POST /api/tasks` - Create task
- `GET /api/tasks/:id` - Get task details
- `PATCH /api/tasks/:id` - Update task
- `DELETE /api/tasks/:id` - Delete task

### Users

- `GET /api/users/search?query=:q&orgId=:id` - Search users
- `PATCH /api/users/me` - Update profile
- `POST /api/users/avatar/upload` - Upload avatar

## 🌐 Deployment

### Render (Recommended)

1. Push your code to GitHub
2. Connect your repository to Render
3. Render will automatically detect the `render.yaml` configuration
4. Set up environment variables in the Render dashboard
5. Deploy!

### Environment Variables for Production

- `NODE_ENV=production`
- `MONGO_URI` - Your MongoDB connection string
- `JWT_SECRET` - Strong secret key
- `CLIENT_URL` - Your frontend URL
- Email configuration variables

## 🧪 Testing

```bash
# Backend tests
cd server
npm test

# Frontend tests
cd client
npm test
```

## 📝 License

This project is licensed under the MIT License.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📧 Contact

For questions or support, please open an issue on GitHub.

## 🙏 Acknowledgments

- [Next.js](https://nextjs.org/)
- [Shadcn UI](https://ui.shadcn.com/)
- [TanStack Query](https://tanstack.com/query)
- [Framer Motion](https://www.framer.com/motion/)

---

Built with ❤️ using modern web technologies
