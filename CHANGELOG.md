# Changelog

All notable changes to TravelMemory are documented here.

---

## [v2.0] - Full Stack Release

### Added
- React.js frontend application
- Component-based UI: `Card`, `FeaturedCard`, `Header`
- Pages: `Home`, `AddExperience`, `ExperienceDetails`
- React Router v6 for client-side routing
- Axios for HTTP requests to backend
- `url.js` for centralized backend URL configuration via environment variable
- Frontend `.env` support with `REACT_APP_BACKEND_URL`

### Changed
- Connected frontend to backend REST API
- Featured trips displayed separately on homepage

---

## [v1.0] - Backend Release

### Added
- Node.js + Express.js REST API server
- MongoDB connection via Mongoose (`conn.js`)
- Trip schema with validation (`trip.model.js`)
  - Required fields: `tripName`, `startDateOfJourney`, `endDateOfJourney`, `shortDescription`
  - Enum validation on `tripType`: `backpacking`, `leisure`, `business`
- REST API routes (`trip.routes.js`):
  - `POST /trip` — Add new trip
  - `GET /trip` — Fetch all trips
  - `GET /trip/:id` — Fetch trip by ID
- Controller layer (`trip.controller.js`) separating business logic from routes
- CORS enabled for cross-origin frontend requests
- `.env` support for `MONGO_URI` and `PORT`
- Health check endpoint: `GET /hello`
