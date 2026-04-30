# TravelMemory 🌍

A full-stack MERN application to document, store, and share travel experiences. Users can log trip details including hotels, places visited, costs, and personal experiences.

---

## Table of Contents

- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Backend Setup](#backend-setup)
- [Frontend Setup](#frontend-setup)
- [API Endpoints](#api-endpoints)
- [Data Model](#data-model)
- [Environment Variables](#environment-variables)
- [Deployment](#deployment)
- [Git Workflow](#git-workflow)
- [Releases](#releases)
- [License](#license)

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React.js 18, React Router v6, Axios |
| Backend | Node.js, Express.js |
| Database | MongoDB (Mongoose ODM) |
| DevOps | AWS EC2, ALB, AMI, Azure Pipelines |

---

## Project Structure

```
TravelMemory/
├── backend/
│   ├── controllers/
│   │   └── trip.controller.js       # Business logic for trip operations
│   ├── models/
│   │   └── trip.model.js            # Mongoose schema definition
│   ├── routes/
│   │   └── trip.routes.js           # Express route definitions
│   ├── conn.js                      # MongoDB connection setup
│   ├── index.js                     # Express app entry point
│   └── package.json
├── frontend/
│   ├── public/
│   └── src/
│       ├── components/
│       │   ├── UIC/
│       │   │   ├── Card.js          # Trip card component
│       │   │   ├── FeaturedCard.js  # Featured trip card
│       │   │   └── Header.js        # Navigation header
│       │   └── pages/
│       │       ├── Home.js          # Homepage with all trips
│       │       ├── AddExperience.js # Form to add new trip
│       │       └── ExperienceDetails.js # Single trip detail view
│       ├── App.js                   # Root component with routing
│       ├── url.js                   # Base URL config
│       └── index.js
├── Screenshots/                     # Deployment screenshots
├── README.md
└── azure-pipelines.yml              # CI/CD pipeline config
```

---

## Prerequisites

- Node.js v14+
- npm v6+
- MongoDB Atlas account (or local MongoDB)

---

## Backend Setup

```bash
# 1. Navigate to backend
cd backend

# 2. Install dependencies
npm install

# 3. Create .env file
touch .env
```

Add the following to `.env`:

```env
MONGO_URI='your_mongodb_connection_string'
PORT=3001
```

```bash
# 4. Start the server
node index.js
```

Backend runs at: `http://localhost:3001`

---

## Frontend Setup

```bash
# 1. Navigate to frontend
cd frontend

# 2. Install dependencies
npm install

# 3. Create .env file
touch .env
```

Add the following to `.env`:

```env
REACT_APP_BACKEND_URL=http://localhost:3001
```

```bash
# 4. Start the React app
npm start
```

Frontend runs at: `http://localhost:3000`

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/hello` | Health check |
| `POST` | `/trip` | Add a new trip |
| `GET` | `/trip` | Get all trips |
| `GET` | `/trip/:id` | Get trip by ID |

---

## Data Model

```json
{
  "tripName": "Incredible India",
  "startDateOfJourney": "19-03-2022",
  "endDateOfJourney": "27-03-2022",
  "nameOfHotels": "Hotel Namaste, Backpackers Club",
  "placesVisited": "Delhi, Kolkata, Chennai, Mumbai",
  "totalCost": 800000,
  "tripType": "leisure",
  "experience": "Detailed description of your travel experience...",
  "image": "https://your-image-url.jpg",
  "shortDescription": "India is a wonderful country with rich culture.",
  "featured": true
}
```

### Field Reference

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `tripName` | String | ✅ | 1–50 characters |
| `startDateOfJourney` | String | ✅ | Format: DD-MM-YYYY |
| `endDateOfJourney` | String | ✅ | Format: DD-MM-YYYY |
| `nameOfHotels` | String | ❌ | Comma-separated |
| `placesVisited` | String | ❌ | Comma-separated |
| `totalCost` | Number | ❌ | In INR |
| `tripType` | String | ❌ | `backpacking`, `leisure`, or `business` |
| `experience` | String | ❌ | Long description |
| `image` | String | ❌ | Image URL |
| `shortDescription` | String | ✅ | Brief summary |
| `featured` | Boolean | ❌ | Default: `false` |

---

## Environment Variables

### Backend (`backend/.env`)

| Variable | Description | Example |
|----------|-------------|---------|
| `MONGO_URI` | MongoDB connection string | `mongodb+srv://user:pass@cluster.mongodb.net/db` |
| `PORT` | Server port | `3001` |

### Frontend (`frontend/.env`)

| Variable | Description | Example |
|----------|-------------|---------|
| `REACT_APP_BACKEND_URL` | Backend API base URL | `http://localhost:3001` |

---

## Deployment

This project is deployed on AWS using:

- **EC2 Instances** — Separate instances for frontend and backend
- **Application Load Balancer (ALB)** — Distributes traffic across backend instances
- **Target Groups** — Routes requests to healthy EC2 instances
- **AMI** — Custom machine image for consistent instance replication
- **MongoDB Atlas** — Cloud-hosted database

Deployment screenshots are available in the `/Screenshots` directory.

---

## Git Workflow

This project follows a feature-branch workflow:

1. **`main`** — Production-ready code only
2. **Feature branches** — All new work done on separate branches
3. **Pull Requests** — Every feature merged via PR with code review
4. **Collaborators** — Team members added with appropriate access

### Branch Naming Convention

```
feature/<description>    # New features
fix/<description>        # Bug fixes
docs/<description>       # Documentation updates
```

### PR Process

1. Create branch from `main`
2. Push changes and open a Pull Request
3. Request review from collaborator
4. Address review comments
5. Merge after approval

---

## Releases

| Version | Description |
|---------|-------------|
| **v1.0** | Backend REST API with MongoDB integration — Express server, Mongoose schema, CRUD routes |
| **v2.0** | Full-stack release — React frontend connected to backend, component-based UI, routing |

---

## License

[MIT](./LICENSE)
