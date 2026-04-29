# Student Team Members Management Application

A full-stack web application for managing student team members with profile pictures, roles, and contact information. Built with React, Node.js, Express, MongoDB, and Tailwind CSS.

## 🎯 Project Overview

This application allows you to:
- ✅ Add new team members with profile images
- ✅ View all team members in a responsive grid
- ✅ View detailed information about each member
- ✅ Delete team members
- ✅ Modern, animated UI with Framer Motion
- ✅ Professional design with Tailwind CSS

## 📋 Features

### Home Page
- professional landing page with team introduction
- Welcome message and navigation buttons
- Smooth animations and hover effects
- Feature showcase section
- Call-to-action for getting started

### Add Member
- Form with validation for all fields
- Profile image upload functionality
- Real-time image preview
- Form data sent via Axios POST request
- Images stored in `uploads/` folder
- Member data stored in MongoDB

### View Members
- Responsive card grid layout
- Display name, role, and profile image
- "View Details" button for each member
- Loading and error states
- Empty state when no members exist

### Member Details
- Full member information display
- Profile image with fallback avatar
- Email and phone contact links
- Additional details about member
- Delete member functionality
- Creation timestamp

## 🛠️ Tech Stack

### Frontend
- React.js 18.2.0
- React Router DOM 6.10.0
- Axios 1.3.0
- Tailwind CSS 3.2.7
- Framer Motion 10.16.0
- React Icons 4.8.0

### Backend
- Node.js
- Express.js 4.18.2
- MongoDB
- Mongoose 7.0.0
- Multer 1.4.5 (for file uploads)
- CORS 2.8.5
- dotenv 16.0.3
- Nodemon 2.0.20 (dev)

## 📁 Project Structure

```
FULL STACK TUTORIAL/
├── backend/
│   ├── config/
│   │   └── database.js (MongoDB connection)
│   ├── controllers/
│   │   └── memberController.js (Business logic)
│   ├── models/
│   │   └── Member.js (Mongoose schema)
│   ├── routes/
│   │   └── memberRoutes.js (API routes)
│   ├── uploads/ (Profile images storage)
│   ├── .env (Environment variables)
│   ├── .gitignore
│   ├── package.json
│   ├── seed.js (Initial data seeding)
│   └── server.js (Express server entry point)
│
├── frontend/
│   ├── public/
│   │   └── index.html
│   ├── src/
│   │   ├── components/
│   │   │   ├── Header.js (Navigation bar)
│   │   │   └── Footer.js (Footer)
│   │   ├── pages/
│   │   │   ├── Home.js (Landing page)
│   │   │   ├── AddMember.js (Add form)
│   │   │   ├── ViewMembers.js (Members list)
│   │   │   └── MemberDetails.js (Member details)
│   │   ├── services/
│   │   │   └── api.js (Axios API calls)
│   │   ├── App.js (Main app component with routing)
│   │   ├── index.js (React entry point)
│   │   ├── index.css (Global styles)
│   ├── tailwind.config.js (Tailwind configuration)
│   ├── postcss.config.js (PostCSS configuration)
│   ├── .gitignore
│   ├── package.json
│   └── .env (Frontend environment)
│
└── README.md (This file)
```

## 🚀 Installation & Setup

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or MongoDB Atlas)
- npm or yarn

### Backend Setup

1. **Navigate to backend directory:**
   ```bash
   cd backend
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Create .env file:** (Already provided)
   ```
   MONGODB_URI=mongodb://localhost:27017/team-members-db
   PORT=5000
   NODE_ENV=development
   ```

4. **Connect MongoDB:**
   - **Local MongoDB:** Make sure MongoDB service is running
   - **MongoDB Atlas:** Update MONGODB_URI with your connection string

5. **Seed initial data (optional):**
   ```bash
   npm run seed
   ```
   This adds Shri Vighnesh and Sharvesh to the database.

6. **Start the server:**
   ```bash
   npm run dev
   ```
   Server runs on http://localhost:5000

### Frontend Setup

1. **Navigate to frontend directory:**
   ```bash
   cd frontend
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Verify API URL in src/services/api.js:**
   ```javascript
   const API_BASE_URL = 'http://localhost:5000/api';
   ```

4. **Start the development server:**
   ```bash
   npm start
   ```
   Frontend runs on http://localhost:3000

## 📊 API Endpoints

### Members API

```
GET /api/members
- Fetch all members
- Response: {success: true, data: [...]}

GET /api/members/:id
- Fetch single member by ID
- Response: {success: true, data: {member}}

POST /api/members
- Create new member
- Body: FormData with fullName, role, email, contactNumber, profileImage, additionalDetails
- Response: {success: true, data: {member}}

PUT /api/members/:id
- Update member details
- Body: FormData with updated fields
- Response: {success: true, data: {member}}

DELETE /api/members/:id
- Delete member
- Response: {success: true, data: {member}}

GET /api/health
- Health check endpoint
```

## 📸 Image Upload

### Features
- Maximum file size: 5MB
- Supported formats: JPEG, JPG, PNG, GIF
- Images stored in: `backend/uploads/`
- Served via: `http://localhost:5000/uploads/`
- Filename format: `[timestamp]-[random].ext`

### Process
1. User selects image in form
2. Preview shown before submission
3. Sent as FormData with POST request
4. Server validates and stores image
5. Filename stored in MongoDB
6. Retrieved and displayed on frontend

## 🎨 Styling & Animations

### Tailwind CSS
- Responsive grid layouts
- Gradient backgrounds
- Shadow effects
- Hover transitions
- Custom utilities (line-clamp-2)

### Framer Motion
- Page transitions (fade in/slide up)
- Component animations (stagger)
- Hover effects (scale, shadow)
- Tap animations (button feedback)
- Scroll-triggered animations

## 🔐 Pre-seeded Team Members

The database includes two initial members:

1. **Shri Vighnesh**
   - Role: Frontend Developer
   - Email: vighnesh@example.com
   - Contact: +91 98765 43210
   - Skills: React, UI/UX, Modern CSS

2. **Sharvesh**
   - Role: Backend Developer
   - Email: sharvesh@example.com
   - Contact: +91 98765 43211
   - Skills: Node.js, MongoDB, API Development

## 💾 Database Schema

### Member Model
```javascript
{
  fullName: String (required),
  role: String (required),
  email: String (required, unique),
  contactNumber: String (required),
  additionalDetails: String,
  profileImage: String (filename),
  createdAt: Date,
  updatedAt: Date
}
```

## 🚨 Error Handling

### Frontend
- Network error messages
- Form validation errors
- Empty state messages
- Loading states
- API error responses

### Backend
- Input validation
- MongoDB error handling
- File upload errors
- Duplicate email prevention
- 404 error handling
- Global error middleware

## 📝 Running the Application

### Terminal 1: Backend Server
```bash
cd backend
npm install
npm run dev
# Server running on http://localhost:5000
```

### Terminal 2: Frontend Server
```bash
cd frontend
npm install
npm start
# Frontend running on http://localhost:3000
```

### Terminal 3: MongoDB
```bash
# If using local MongoDB, ensure mongod service is running
mongod
```

## 🧪 Testing the Application

1. Open http://localhost:3000 in browser
2. Click "Add Member" to create a new team member
3. Fill form with details and upload image
4. Click "View Members" to see all members
5. Click "View Details" on any card to see full details
6. Use delete button on details page to remove member

## 📝 Notes

- Backend runs on port 5000
- Frontend runs on port 3000
- MongoDB connection string uses localhost:27017 by default
- Create a MongoDB database named `team-members-db`
- All API responses follow standard JSON structure
- CORS is enabled for frontend-backend communication

## 🎓 Learning Outcomes

This project demonstrates:
- ✅ React Router for navigation
- ✅ RESTful API design
- ✅ MongoDB schema design
- ✅ File uploads with Multer
- ✅ Form handling and validation
- ✅ Async/await operations
- ✅ Error handling
- ✅ Modern UI/UX design
- ✅ Responsive design
- ✅ Animation libraries

## 📄 License

This project is open source and available for educational purposes.

## 👥 Support

For issues or questions:
1. Check the code comments
2. Review API responses
3. Check browser console for errors
4. Check server logs for backend errors
5. Ensure MongoDB is running
6. Verify environment variables

---

**Happy Coding! Build amazing projects! 🚀**
