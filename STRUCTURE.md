# Full Stack Tutorial - Directory Structure

## Root Directory

```
FULL STACK TUTORIAL/
├── backend/                    # Node.js + Express Backend
│   ├── config/
│   │   └── database.js         # MongoDB connection configuration
│   ├── controllers/
│   │   └── memberController.js # Business logic for members API
│   ├── models/
│   │   └── Member.js           # Mongoose schema for members
│   ├── routes/
│   │   └── memberRoutes.js     # Express routes with Multer setup
│   ├── uploads/                # Profile images storage
│   ├── .env                    # Environment variables
│   ├── .gitignore             # Git ignore rules
│   ├── package.json           # Backend dependencies
│   ├── seed.js                # Initial data seeding script
│   ├── server.js              # Express server entry point
│   └── README.md              # Backend documentation
│
├── frontend/                   # React.js Frontend
│   ├── public/
│   │   └── index.html         # HTML template
│   ├── src/
│   │   ├── components/
│   │   │   ├── Header.js      # Navigation header
│   │   │   └── Footer.js      # Footer component
│   │   ├── pages/
│   │   │   ├── Home.js        # Home/landing page
│   │   │   ├── AddMember.js   # Add member form page
│   │   │   ├── ViewMembers.js # List all members page
│   │   │   └── MemberDetails.js # Single member details page
│   │   ├── services/
│   │   │   └── api.js         # Axios API configuration
│   │   ├── App.js             # Main app with routing
│   │   ├── index.js           # React entry point
│   │   └── index.css          # Global styles
│   ├── tailwind.config.js     # Tailwind CSS configuration
│   ├── postcss.config.js      # PostCSS configuration
│   ├── .gitignore            # Git ignore rules
│   ├── package.json          # Frontend dependencies
│   ├── README.md             # Frontend documentation
│   └── public/index.html     # HTML template
│
└── README.md                  # Main project documentation

```

## Running the Application

### Prerequisites
- Node.js & npm installed
- MongoDB running locally or MongoDB Atlas

### Step-by-Step

1. **Backend Setup**
   ```bash
   cd backend
   npm install
   npm run seed        # Optional: Seed initial data
   npm run dev        # Start backend on port 5000
   ```

2. **Frontend Setup** (in new terminal)
   ```bash
   cd frontend
   npm install
   npm start          # Start frontend on port 3000
   ```

3. **MongoDB**
   - Ensure `mongod` service is running
   - Connect with `mongodb://localhost:27017/team-members-db`

## Quick Commands

```bash
# Backend
cd backend && npm install
npm run dev              # Development server with nodemon
npm start               # Production server
npm run seed            # Seed initial data

# Frontend
cd frontend && npm install
npm start               # Development server
npm run build           # Production build
npm test               # Run tests
```

## API Endpoints

```
Base URL: http://localhost:5000/api

GET  /members          # Get all members
GET  /members/:id      # Get single member
POST /members          # Create member (with image)
PUT  /members/:id      # Update member
DELETE /members/:id    # Delete member
```

## File Sizes & Structure

### Total Files
- Backend: ~8 files
- Frontend: ~15 files
- Configuration: ~3 files

### Main Technologies
- **Frontend**: React, Tailwind CSS, Framer Motion
- **Backend**: Express, MongoDB, Multer
- **Both**: CORS, Axios, dotenv

## Important Notes

✅ Fully functional backend with MongoDB
✅ Beautiful responsive frontend
✅ Image upload with Multer
✅ Framer Motion animations
✅ Pre-seeded team members
✅ Error handling
✅ Professional UI design

Good luck with your project! 🚀
