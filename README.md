# Smart Feedback Analysis System

> A full-stack web application for collecting, analyzing, and visualizing customer feedback using automated sentiment analysis.

[![MIT License](https://img.shields.io/badge/License-MIT-green.svg)](https://choosealicense.com/licenses/mit/)
[![Node.js](https://img.shields.io/badge/Node.js-16+-brightgreen.svg)](https://nodejs.org/)
[![React](https://img.shields.io/badge/React-18.3-blue.svg)](https://reactjs.org/)
[![MySQL](https://img.shields.io/badge/MySQL-8.0-orange.svg)](https://www.mysql.com/)

## 📋 Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Architecture](#architecture)
- [Quick Start](#quick-start)
- [Documentation](#documentation)
- [Screenshots](#screenshots)
- [API Endpoints](#api-endpoints)
- [Testing](#testing)
- [Contributing](#contributing)
- [License](#license)

---

## 🎯 Overview

The **Smart Feedback Analysis System** is a modern, full-stack web application designed to revolutionize how organizations collect and analyze customer feedback. It leverages natural language processing (NLP) for automatic sentiment analysis, providing real-time insights through interactive dashboards and visualizations.

### Key Highlights
- 🤖 **Automated Sentiment Analysis** - Analyzes feedback in real-time using NLP
- 📊 **Interactive Dashboards** - Visualize sentiment trends with charts
- 🔐 **Secure Authentication** - JWT-based user authentication
- 👤 **Role-Based Access** - Admin, User, and Guest roles
- 📱 **Responsive Design** - Works seamlessly on all devices
- 🌐 **RESTful API** - Clean, well-documented API endpoints

---

## ✨ Features

### For All Users
- ✅ Submit feedback anonymously (no login required)
- ✅ Real-time sentiment analysis (Positive/Neutral/Negative)
- ✅ Clean, intuitive user interface
- ✅ Mobile-responsive design

### For Registered Users
- ✅ User account creation and authentication
- ✅ View personal feedback history
- ✅ Track sentiment of own submissions
- ✅ Secure profile management

### For Administrators
- ✅ View all feedback submissions
- ✅ Interactive sentiment analytics dashboard
- ✅ Pie and bar chart visualizations
- ✅ Feedback management (view/delete)
- ✅ Real-time statistics

---

## 🛠️ Technology Stack

### Frontend
- **React 18.3** - Modern UI library
- **TypeScript** - Type-safe JavaScript
- **Vite** - Lightning-fast build tool
- **Tailwind CSS** - Utility-first CSS framework
- **shadcn-ui** - Beautiful, accessible components
- **Recharts** - Data visualization library
- **React Router** - Client-side routing
- **React Hook Form + Zod** - Form handling and validation

### Backend
- **Node.js** - JavaScript runtime
- **Express.js** - Web application framework
- **MySQL** - Relational database
- **JWT** - Secure authentication
- **bcryptjs** - Password hashing
- **Sentiment** - NLP-based sentiment analysis
- **CORS** - Cross-origin resource sharing

### Development Tools
- **Git** - Version control
- **Postman** - API testing
- **MySQL Workbench** - Database management
- **VS Code** - Code editor

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     CLIENT LAYER                            │
│               React Frontend (Vite)                         │
│           http://localhost:5173                             │
└─────────────────────────────────────────────────────────────┘
                            ↕ HTTP/REST API
┌─────────────────────────────────────────────────────────────┐
│                     SERVER LAYER                            │
│            Node.js + Express Backend                        │
│           http://localhost:5000                             │
└─────────────────────────────────────────────────────────────┘
                            ↕ MySQL Protocol
┌─────────────────────────────────────────────────────────────┐
│                   DATABASE LAYER                            │
│                MySQL Database                               │
│            smart_feedback_db                                │
└─────────────────────────────────────────────────────────────┘
```

**Full Architecture Details**: See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)

---

## 🚀 Quick Start

### Prerequisites
- Node.js 16+ and npm
- MySQL 8.0+
- Git

### Installation

1. **Install Dependencies**
   ```bash
   # Install frontend dependencies
   npm install
   
   # Install backend dependencies
   cd server
   npm install
   cd ..
   ```

2. **Setup MySQL Database**
   ```bash
   # Create database
   mysql -u root -p -e "CREATE DATABASE smart_feedback_db;"
   
   # Run schema
   mysql -u root -p smart_feedback_db < server/database/schema.sql
   ```

3. **Configure Environment**
   ```bash
   # Backend configuration
   cd server
   cp .env.example .env
   # Edit .env with your MySQL credentials
   ```

4. **Start the Application**
   ```bash
   # Terminal 1: Start backend
   cd server
   npm run dev
   
   # Terminal 2: Start frontend
   npm run dev
   ```

5. **Access the Application**
   - Frontend: http://localhost:5173
   - Backend API: http://localhost:5000
   - Default Admin: `admin@demo.com` / `admin123`

**Detailed Setup Guide**: See [docs/SETUP_GUIDE.md](docs/SETUP_GUIDE.md)

---

## 📚 Documentation

Comprehensive documentation is available in the `/docs` folder:

| Document | Description |
|----------|-------------|
| [ARCHITECTURE.md](docs/ARCHITECTURE.md) | System architecture, tech stack, data flow |
| [SETUP_GUIDE.md](docs/SETUP_GUIDE.md) | Complete installation and deployment guide |
| [WIREFRAMES.md](docs/WIREFRAMES.md) | UI/UX wireframes and design system |
| [TEST_DESIGN_DOCUMENT.md](docs/TEST_DESIGN_DOCUMENT.md) | Test design with 25 test cases |
| [TEST_CASES.md](docs/TEST_CASES.md) | Detailed test case templates |
| [TEST_SCENARIOS.md](docs/TEST_SCENARIOS.md) | High-level test scenarios |

---

## 📸 Screenshots

### Home Page
Clean, modern landing page with gradient design and feature highlights.

### Feedback Submission
Intuitive form for submitting feedback with instant sentiment analysis.

### Admin Dashboard
Comprehensive analytics with interactive charts and statistics.

### Sentiment Visualization
Pie and bar charts showing sentiment distribution in real-time.

---

## 🔌 API Endpoints

### Authentication
- `POST /api/auth/register` - Create new user account
- `POST /api/auth/login` - User login with JWT token

### Feedback
- `POST /api/feedback` - Submit feedback (public)
- `GET /api/feedback` - Get all feedback (admin only)
- `GET /api/feedback/user/:userId` - Get user's feedback
- `GET /api/summary` - Get sentiment statistics
- `DELETE /api/feedback` - Clear all feedback (admin only)

### Health
- `GET /api/health` - API health check

**Full API Documentation**: See [docs/ARCHITECTURE.md#api-endpoints](docs/ARCHITECTURE.md#6-api-endpoints)

---

## 🧪 Testing

### Test Coverage
- ✅ 25 comprehensive test cases
- ✅ Unit tests for API endpoints
- ✅ Integration tests for frontend-backend
- ✅ UI/UX validation tests
- ✅ Security and authorization tests

### Running Tests
```bash
# API Testing with Postman
# Import collection from docs/

# Manual Testing
# Follow test scenarios in docs/TEST_SCENARIOS.md
```

### Test Documentation
- [Test Design Document](docs/TEST_DESIGN_DOCUMENT.md)
- [Test Cases](docs/TEST_CASES.md)
- [Test Scenarios](docs/TEST_SCENARIOS.md)

---

## 🎓 Academic Project Details

### Project Objective
Build a full-stack web application that enables users to submit feedback through a responsive frontend interface, processes the input in the backend using sentiment analysis, stores the data in a structured database, and visualizes the results using dynamic web-based charts.

### Learning Outcomes
- ✅ Full-stack web development (Frontend + Backend + Database)
- ✅ RESTful API design and implementation
- ✅ Database design and SQL queries
- ✅ Authentication and authorization
- ✅ Sentiment analysis using NLP
- ✅ Data visualization techniques
- ✅ Responsive web design
- ✅ Software testing methodologies

### Deliverables
- ✅ Fully functional web application
- ✅ Source code (frontend and backend)
- ✅ MySQL database with schema
- ✅ Architecture documentation
- ✅ API documentation
- ✅ Test design documents
- ✅ Test cases and scenarios
- ✅ Setup and deployment guide
- ✅ UI/UX wireframes

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## 🙏 Acknowledgments

- **shadcn-ui** - For beautiful, accessible UI components
- **Recharts** - For powerful data visualization
- **Sentiment** - For NLP-based sentiment analysis
- **Tailwind CSS** - For utility-first styling

---

## 📞 Support

For issues, questions, or suggestions:
- 📧 Email: support@smartfeedback.com
- 🐛 Issues: [GitHub Issues](https://github.com/yourusername/smart-feedback/issues)
- 📖 Documentation: [docs/](docs/)

---

## 🚀 What's Next?

### Future Enhancements
- [ ] Advanced ML-based sentiment analysis
- [ ] Email notifications
- [ ] Export data to CSV/Excel
- [ ] Real-time WebSocket updates
- [ ] Multi-language support
- [ ] Feedback categorization
- [ ] Date range filters
- [ ] API rate limiting

---

**Built with ❤️ using React, Node.js, and MySQL**

**Star ⭐ this repository if you find it helpful!**
