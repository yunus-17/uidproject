# 🛡️ Neighbourhood Watch Incident Logging System

A full-stack web application for community members to report, view, and manage incidents happening in their neighborhood. Built with React, Node.js, Express, and MongoDB.

## 📋 Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation & Setup](#installation--setup)
- [Running the Application](#running-the-application)
- [API Endpoints](#api-endpoints)
- [Screenshots](#screenshots)
- [Future Enhancements](#future-enhancements)

## ✨ Features

### Core Functionality
- 🏠 **Home Page**: Welcome section with quick access to report incidents and view recent incidents
- 📝 **Incident Reporting**: Comprehensive form to submit new incidents with validation
- 📊 **Incident Listing**: Display all incidents with filtering by category and search functionality
- 🔍 **Incident Details**: View complete information about any reported incident
- 👨‍💼 **Admin Dashboard**: Statistics, category distribution, and incident management

### Key Features
- ✅ Real-time incident reporting and tracking
- 🔎 Advanced search and filter capabilities
- 📈 Visual statistics and analytics
- 🗑️ Delete incidents (admin functionality)
- 📱 Fully responsive design for mobile and desktop
- 🎨 Modern, clean UI with Tailwind CSS
- ⚡ Fast and efficient with React + Vite

## 🛠️ Tech Stack

### Frontend
- **React 18** - UI library
- **Vite** - Build tool and dev server
- **React Router v6** - Client-side routing
- **Tailwind CSS** - Utility-first CSS framework
- **Lucide React** - Beautiful icon library
- **Axios** - HTTP client

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB Atlas** - Cloud database
- **Mongoose** - MongoDB ODM
- **CORS** - Cross-origin resource sharing
- **dotenv** - Environment variable management

## 📁 Project Structure

```
neighbourhood-watch-system/
├── client/                    # Frontend React application
│   ├── public/
│   ├── src/
│   │   ├── api/
│   │   │   └── axios.js      # Axios configuration
│   │   ├── components/
│   │   │   ├── Navbar.jsx
│   │   │   ├── Footer.jsx
│   │   │   └── IncidentCard.jsx
│   │   ├── pages/
│   │   │   ├── Home.jsx
│   │   │   ├── ReportIncident.jsx
│   │   │   ├── IncidentList.jsx
│   │   │   ├── IncidentDetail.jsx
│   │   │   └── AdminDashboard.jsx
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js
│   ├── tailwind.config.js
│   └── postcss.config.js
│
├── server/                    # Backend Express application
│   ├── models/
│   │   └── Incident.js       # Mongoose schema
│   ├── routes/
│   │   └── incidents.js      # API routes
│   ├── server.js             # Main server file
│   ├── package.json
│   ├── .env.example          # Environment variables template
│   └── .gitignore
│
└── README.md
```

## 📋 Prerequisites

Before you begin, ensure you have the following installed:
- **Node.js** (v16 or higher) - [Download](https://nodejs.org/)
- **npm** (comes with Node.js)
- **MongoDB Atlas Account** - [Sign up](https://www.mongodb.com/cloud/atlas/register)
- **Git** (optional) - [Download](https://git-scm.com/)

## 🚀 Installation & Setup

### Step 1: Clone or Download the Project

```bash
# If using Git
git clone <repository-url>
cd neighbourhood-watch-system

# Or download and extract the ZIP file
```

### Step 2: Set Up MongoDB Atlas

1. Go to [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. Create a free account or log in
3. Create a new cluster (free tier is sufficient)
4. Click "Connect" → "Connect your application"
5. Copy the connection string (it looks like: `mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/`)
6. Replace `<username>` and `<password>` with your database credentials
7. Add `/neighbourhood-watch` before the `?` in the connection string

### Step 3: Configure Backend Environment

1. Navigate to the server directory:
   ```bash
   cd server
   ```

2. Create a `.env` file by copying the example:
   ```bash
   copy .env.example .env
   ```

3. Open `.env` and add your MongoDB connection string:
   ```env
   MONGO_URI=mongodb+srv://your-username:your-password@cluster0.xxxxx.mongodb.net/neighbourhood-watch?retryWrites=true&w=majority
   PORT=5000
   ```

4. Install backend dependencies:
   ```bash
   npm install
   ```

### Step 4: Configure Frontend

1. Open a new terminal and navigate to the client directory:
   ```bash
   cd client
   ```

2. Install frontend dependencies:
   ```bash
   npm install
   ```

## ▶️ Running the Application

### Option 1: Run Both Servers Separately (Recommended for Development)

**Terminal 1 - Backend Server:**
```bash
cd server
npm start
```
The backend will run on `http://localhost:5000`

**Terminal 2 - Frontend Server:**
```bash
cd client
npm run dev
```
The frontend will run on `http://localhost:3000`

### Option 2: Using Nodemon for Backend (Auto-restart on changes)

```bash
cd server
npm run dev
```

### 🎉 Access the Application

Open your browser and navigate to:
- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:5000

## 🔌 API Endpoints

### Incidents

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/incidents` | Get all incidents (supports query params: category, startDate, endDate) |
| GET | `/api/incidents/:id` | Get single incident by ID |
| POST | `/api/incidents` | Create a new incident |
| DELETE | `/api/incidents/:id` | Delete an incident |
| GET | `/api/incidents/stats/summary` | Get statistics for admin dashboard |

### Request Body Example (POST /api/incidents)

```json
{
  "title": "Suspicious Vehicle",
  "description": "A white van has been parked on Oak Street for 3 days",
  "category": "Suspicious Activity",
  "location": "123 Oak Street",
  "dateTime": "2025-10-07T14:30:00",
  "reporterName": "John Doe"
}
```

## 📸 Application Pages

### 1. Home Page (`/`)
- Hero section with call-to-action
- Feature highlights
- Recent incidents display
- Quick access to report incidents

### 2. Report Incident (`/report`)
- Comprehensive form with validation
- Fields: Title, Category, Description, Location, Date/Time, Reporter Name
- Success/Error notifications
- Auto-redirect after successful submission

### 3. All Incidents (`/incidents`)
- Grid layout of all incidents
- Search functionality
- Category filter dropdown
- Results count display

### 4. Incident Detail (`/incidents/:id`)
- Complete incident information
- Delete functionality
- Formatted date/time display
- Category badge

### 5. Admin Dashboard (`/admin`)
- Total incidents count
- Category-wise statistics
- Visual distribution charts
- Recent incidents table
- Quick actions (view/delete)

## 🎨 Design Features

- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile
- **Modern UI**: Clean, professional interface with Tailwind CSS
- **Color-Coded Categories**: Visual distinction for different incident types
- **Loading States**: Smooth loading indicators
- **Error Handling**: User-friendly error messages
- **Accessibility**: Semantic HTML and ARIA labels

## 🔒 Security Notes

- Never commit `.env` file to version control
- Use environment variables for sensitive data
- Implement authentication for production use
- Add rate limiting for API endpoints
- Validate and sanitize all user inputs

## 🚀 Future Enhancements

- [ ] User authentication and authorization
- [ ] Email notifications for new incidents
- [ ] Map integration for location visualization
- [ ] Image upload for incident evidence
- [ ] Export incidents to PDF/CSV
- [ ] Real-time updates with WebSockets
- [ ] Mobile app (React Native)
- [ ] Multi-language support
- [ ] Advanced analytics and reporting
- [ ] Comment/Discussion feature on incidents

## 🐛 Troubleshooting

### MongoDB Connection Issues
- Ensure your IP address is whitelisted in MongoDB Atlas
- Check if the connection string is correct in `.env`
- Verify database user credentials

### Port Already in Use
```bash
# Kill process on port 5000 (backend)
npx kill-port 5000

# Kill process on port 3000 (frontend)
npx kill-port 3000
```

### Dependencies Issues
```bash
# Clear node_modules and reinstall
rm -rf node_modules package-lock.json
npm install
```

## 📝 License

This project is created for educational purposes. Feel free to use and modify as needed.

## 👥 Contributing

This is a college project, but suggestions and improvements are welcome!

## 📧 Support

For issues or questions, please create an issue in the repository or contact the development team.

---

**Built with ❤️ for Community Safety**
