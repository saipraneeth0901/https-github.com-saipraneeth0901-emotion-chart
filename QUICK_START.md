# Smart Feedback Analysis System
## Quick Start Checklist

Use this checklist to set up and run the application in under 10 minutes!

---

## ☑️ Pre-Installation Checklist

- [ ] Node.js (v16+) installed - Check: `node --version`
- [ ] npm installed - Check: `npm --version`
- [ ] MySQL (v8.0+) installed - Check: `mysql --version`
- [ ] MySQL server running
- [ ] Git installed (optional)

---

## ☑️ Installation Steps

### Step 1: Project Setup
- [ ] Navigate to project directory
- [ ] Run `npm install` in root folder
- [ ] Run `cd server && npm install` for backend
- [ ] Return to root: `cd ..`

### Step 2: Database Setup
- [ ] MySQL server is running
- [ ] Create database: `CREATE DATABASE smart_feedback_db;`
- [ ] Run schema: `mysql -u root -p smart_feedback_db < server/database/schema.sql`
- [ ] Verify tables: `SHOW TABLES;` (should show `users` and `feedback`)

### Step 3: Backend Configuration
- [ ] Navigate to `server/` folder
- [ ] Copy `.env.example` to `.env`
- [ ] Edit `.env` file:
  - [ ] Set `DB_PASSWORD` to your MySQL root password
  - [ ] Verify `DB_HOST=localhost`
  - [ ] Verify `DB_USER=root`
  - [ ] Verify `DB_NAME=smart_feedback_db`
  - [ ] Keep `PORT=5000`
  - [ ] Change `JWT_SECRET` to a random string

### Step 4: Frontend Configuration
- [ ] Root `.env` file exists
- [ ] Contains: `VITE_API_URL=http://localhost:5000/api`

---

## ☑️ Running the Application

### Terminal 1: Backend Server
- [ ] Open terminal in project root
- [ ] Run `cd server`
- [ ] Run `npm run dev` (development) or `npm start` (production)
- [ ] Wait for message: "✅ Server running on port 5000"
- [ ] Keep this terminal open

### Terminal 2: Frontend Server
- [ ] Open NEW terminal in project root
- [ ] Run `npm run dev`
- [ ] Wait for message: "Local: http://localhost:5173/"
- [ ] Keep this terminal open

---

## ☑️ Verification Tests

### Test 1: Application Access
- [ ] Open browser
- [ ] Navigate to `http://localhost:5173`
- [ ] Landing page loads successfully

### Test 2: Backend Health Check
- [ ] Open new browser tab
- [ ] Navigate to `http://localhost:5000/api/health`
- [ ] Should see JSON: `{"status":"OK",...}`

### Test 3: Admin Login
- [ ] Click "Login" button
- [ ] Enter email: `admin@demo.com`
- [ ] Enter password: `admin123`
- [ ] Click "Login"
- [ ] Should redirect to home with admin navigation

### Test 4: Guest Feedback Submission
- [ ] Click "Submit Feedback" (or logout first)
- [ ] Fill form with any name, email, and message
- [ ] Click "Submit Feedback"
- [ ] Should see success toast notification

### Test 5: Admin Dashboard
- [ ] Login as admin (if not already)
- [ ] Click "Admin Dashboard"
- [ ] Should see:
  - [ ] Feedback statistics cards
  - [ ] Pie chart
  - [ ] Bar chart
  - [ ] List of submitted feedback

---

## ☑️ Common Issues & Solutions

### Issue: "Cannot connect to database"
- [ ] MySQL server is running
- [ ] Database `smart_feedback_db` exists
- [ ] Credentials in `server/.env` are correct
- [ ] Run: `mysql -u root -p` to test connection

### Issue: "Port 5000 already in use"
- [ ] Check if another app uses port 5000
- [ ] Kill the process or change PORT in `server/.env`
- [ ] Restart backend server

### Issue: "CORS error"
- [ ] Verify `FRONTEND_URL=http://localhost:5173` in `server/.env`
- [ ] Restart backend server
- [ ] Clear browser cache

### Issue: "Module not found"
- [ ] Delete `node_modules` folders
- [ ] Run `npm install` again in both root and server folders

---

## ☑️ Feature Testing

### User Registration
- [ ] Click "Register"
- [ ] Fill name, email, password
- [ ] Submit form
- [ ] Auto-login successful

### My Feedback Page
- [ ] Login as registered user
- [ ] Submit a feedback
- [ ] Click "My Feedback"
- [ ] See your submitted feedback

### Sentiment Analysis
- [ ] Submit positive feedback: "Excellent service!"
  - [ ] Should show 😊 Positive
- [ ] Submit negative feedback: "Terrible experience"
  - [ ] Should show 😞 Negative
- [ ] Submit neutral feedback: "It works fine"
  - [ ] Should show 😐 Neutral

### Charts & Visualization
- [ ] Login as admin
- [ ] Go to Admin Dashboard
- [ ] Pie chart displays correctly
- [ ] Bar chart displays correctly
- [ ] Statistics show correct counts

---

## ☑️ API Testing (Optional)

### Using Postman or Browser

#### Test Health Endpoint
```
GET http://localhost:5000/api/health
Expected: 200 OK with JSON response
```

#### Test Summary Endpoint
```
GET http://localhost:5000/api/summary
Expected: Sentiment statistics
```

#### Test Feedback Submission
```
POST http://localhost:5000/api/feedback
Content-Type: application/json

{
  "name": "Test User",
  "email": "test@example.com",
  "message": "Great service!"
}

Expected: 201 Created with feedback object
```

---

## ☑️ Documentation Review

- [ ] Read `README.md` for project overview
- [ ] Review `docs/ARCHITECTURE.md` for system design
- [ ] Check `docs/SETUP_GUIDE.md` for detailed setup
- [ ] Review `docs/TEST_CASES.md` for testing
- [ ] See `docs/WIREFRAMES.md` for UI designs

---

## ☑️ Production Readiness (Optional)

If deploying to production:
- [ ] Build frontend: `npm run build`
- [ ] Update `.env` files with production URLs
- [ ] Change `JWT_SECRET` to secure random value
- [ ] Set `NODE_ENV=production`
- [ ] Use HTTPS in production
- [ ] Secure MySQL with strong password
- [ ] Enable database backups

---

## ✅ Success Criteria

Your installation is successful if:
- ✅ Both frontend and backend servers are running
- ✅ You can access http://localhost:5173
- ✅ You can login as admin
- ✅ You can submit feedback
- ✅ You can view admin dashboard with charts
- ✅ No errors in browser console
- ✅ No errors in backend terminal

---

## 🎉 Congratulations!

If all checkboxes are checked, your Smart Feedback Analysis System is ready to use!

### Next Steps:
1. Explore all features
2. Submit different types of feedback
3. Test on mobile devices
4. Review the documentation
5. Consider customizations

### Need Help?
- Check `docs/SETUP_GUIDE.md` for detailed troubleshooting
- Review error messages in browser console (F12)
- Check backend terminal for server errors
- Ensure all prerequisites are met

---

**Quick Command Reference:**

```bash
# Start backend
cd server && npm run dev

# Start frontend (new terminal)
npm run dev

# Check MySQL
mysql -u root -p

# View logs
# Check terminal outputs for both servers
```

---

**Default Credentials:**
- Admin Email: `admin@demo.com`
- Admin Password: `admin123`

**URLs:**
- Frontend: http://localhost:5173
- Backend API: http://localhost:5000
- API Health: http://localhost:5000/api/health

---

*Happy Testing! 🚀*
