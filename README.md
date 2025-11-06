# 🏆 AchieveHub - Student Achievement Portal

A comprehensive MERN stack application for tracking, verifying, and showcasing student achievements. Built for colleges and institutions to maintain centralized records of student accomplishments for NAAC/AICTE audits and placement drives.

## ✨ Features

### Student Module
- ✅ Submit achievements with detailed information (title, date, level, category, description)
- 📄 Upload supporting documents/certificates
- 📊 View personal achievement timeline and statistics
- 🔍 Track approval status (pending, approved, rejected)
- 🎯 Filter achievements by status

### Faculty/Admin Module
- ✅ Verify and approve/reject student achievements
- 📈 Generate department-wise and category-wise analytics
- 📊 View comprehensive achievement statistics
- 📥 Export verified achievements as CSV for institutional use
- 🔍 Filter and search achievements with multiple criteria
- 👥 View all users (Admin only)

### Analytics & Reports
- 📊 Real-time charts and visualizations using Recharts
- 📈 Category-wise achievement distribution
- 🏢 Department-wise performance metrics
- 🌍 Level-wise achievement breakdown (College, State, National, International)
- 📋 Export functionality for verified reports

## 🛠️ Tech Stack

- **Frontend**: React.js, Vite, React Router, Recharts
- **Backend**: Node.js, Express.js
- **Database**: MongoDB with Mongoose
- **File Upload**: Firebase Storage (with local fallback)
- **Authentication**: JWT (JSON Web Tokens)
- **Styling**: Modern CSS with responsive design

## 📋 Prerequisites

- Node.js (v14 or higher)
- MongoDB (local or MongoDB Atlas)
- npm or yarn
- Firebase account (optional, for cloud file storage)

## 🚀 Installation & Setup

### 1. Clone the Repository

```bash
git clone <repository-url>
cd AchieveHub
```

### 2. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file in the `backend` directory:

```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/achievehub
JWT_SECRET=your-super-secret-jwt-key
FIREBASE_STORAGE_BUCKET=your-project-id.appspot.com
```

Start the backend server:

```bash
npm run dev
# or
npm start
```

The backend will run on `http://localhost:5000`

### 3. Frontend Setup

```bash
cd frontend
npm install
```

Update the API base URL in `frontend/src/api/api.js` if needed:

```javascript
baseURL: "http://localhost:5000/api"
```

Start the frontend development server:

```bash
npm run dev
```

The frontend will run on `http://localhost:5173` (Vite default)

## 🔧 Configuration

### MongoDB Setup

**Option 1: Local MongoDB**
- Install MongoDB locally
- Update `MONGODB_URI` in `.env`:
  ```
  MONGODB_URI=mongodb://localhost:27017/achievehub
  ```

**Option 2: MongoDB Atlas**
- Create a free cluster at [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
- Get connection string and update `.env`:
  ```
  MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/achievehub
  ```

### Firebase Setup (Optional)

For cloud file storage:

1. Create a Firebase project at [Firebase Console](https://console.firebase.google.com)
2. Enable Storage
3. Create a service account:
   - Go to Project Settings > Service Accounts
   - Generate new private key
   - Copy the JSON content
4. Add to `.env`:
   ```
   FIREBASE_SERVICE_ACCOUNT_KEY='{"type":"service_account",...}'
   FIREBASE_STORAGE_BUCKET=your-project-id.appspot.com
   ```

**Note**: If Firebase is not configured, the system will use local file storage as fallback.

## 📱 Usage

### Student Registration & Login

1. Navigate to `/register`
2. Fill in details:
   - Name, Email, Password
   - Role: Student
   - Student ID, Year, Department (optional)
3. Login at `/login`

### Submitting Achievements

1. Login as a student
2. Go to "Submit Achievement"
3. Fill in:
   - Title, Category, Level, Description, Date
   - Upload certificate/proof (optional)
4. Submit - achievement will be pending verification

### Faculty/Admin Verification

1. Register/Login as Faculty or Admin
2. Go to "Verify" page
3. Review pending achievements
4. Approve or Reject with optional remarks

### Viewing Analytics

- **Students**: Personal dashboard with status and category charts
- **Admin/Faculty**: Comprehensive analytics with department, category, and level breakdowns

### Exporting Reports

1. Login as Admin/Faculty
2. Go to "All Achievements"
3. Apply filters if needed
4. Click "Export CSV" button

## 🗂️ Project Structure

```
AchieveHub/
├── backend/
│   ├── config/
│   │   └── firebase.js          # Firebase configuration
│   ├── middleware/
│   │   └── auth.js               # JWT authentication middleware
│   ├── models/
│   │   ├── User.js               # User model
│   │   └── Achievement.js         # Achievement model
│   ├── routes/
│   │   ├── auth.js               # Authentication routes
│   │   ├── achievements.js       # Achievement CRUD routes
│   │   └── admin.js              # Admin/Faculty routes
│   ├── uploads/                  # Local file storage (if not using Firebase)
│   ├── server.js                 # Express server
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── api/
│   │   │   └── api.js            # Axios configuration
│   │   ├── components/
│   │   │   ├── Navbar.jsx
│   │   │   ├── AchievementCard.jsx
│   │   │   └── FileUploader.jsx
│   │   ├── context/
│   │   │   └── AuthContext.jsx  # Authentication context
│   │   ├── pages/
│   │   │   ├── Home.jsx
│   │   │   ├── Login.jsx
│   │   │   ├── Register.jsx
│   │   │   ├── Dashboard.jsx
│   │   │   ├── SubmitAchievement.jsx
│   │   │   ├── MyAchievements.jsx
│   │   │   ├── AdminDashboard.jsx
│   │   │   ├── VerifyAchievements.jsx
│   │   │   └── AllAchievements.jsx
│   │   ├── charts/
│   │   │   └── AchievementCharts.jsx
│   │   ├── App.jsx
│   │   └── main.jsx
│   └── package.json
│
└── README.md
```

## 🔐 User Roles

- **Student**: Can submit achievements and view their own
- **Faculty**: Can verify achievements and view analytics
- **Admin**: Full access including user management

## 📊 API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/me` - Get current user

### Achievements
- `POST /api/achievements` - Submit achievement (Student)
- `GET /api/achievements/mine` - Get user's achievements
- `GET /api/achievements/:id` - Get single achievement
- `PUT /api/achievements/:id` - Update achievement
- `DELETE /api/achievements/:id` - Delete achievement

### Admin
- `GET /api/admin/pending` - Get pending achievements
- `PUT /api/admin/verify/:id` - Verify achievement
- `GET /api/admin/all` - Get all achievements (with filters)
- `GET /api/admin/analytics/overview` - Overall statistics
- `GET /api/admin/analytics/category` - Category-wise stats
- `GET /api/admin/analytics/department` - Department-wise stats
- `GET /api/admin/analytics/level` - Level-wise stats
- `GET /api/admin/export` - Export CSV
- `GET /api/admin/users` - Get all users (Admin only)

## 🎨 Features in Detail

### Achievement Categories
- Academic
- Sports
- Technical
- Cultural
- Research
- Other

### Achievement Levels
- College
- State
- National
- International

### Status Types
- **Pending**: Awaiting verification
- **Approved**: Verified by faculty/admin
- **Rejected**: Declined by faculty/admin

## 🚀 Deployment

### Backend Deployment (Heroku/Railway/Render)

1. Set environment variables in your hosting platform
2. Deploy the backend
3. Update frontend API base URL

### Frontend Deployment (Vercel/Netlify)

1. Build the frontend:
   ```bash
   cd frontend
   npm run build
   ```
2. Deploy the `dist` folder
3. Update API base URL to production backend URL

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📝 License

This project is open source and available under the MIT License.

## 💡 Future Enhancements

- [ ] Email notifications for status updates
- [ ] Public showcase page for top achievements
- [ ] Advanced search and filtering
- [ ] Achievement badges and certificates generation
- [ ] Integration with college ERP systems
- [ ] Mobile app version
- [ ] Multi-language support

## 📞 Support

For issues and questions, please open an issue on the repository.

---

**Built with ❤️ for academic excellence and student recognition**

