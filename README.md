# Rural Attendance System

A web-based attendance management system for rural schools, built with Node.js, Express, MongoDB, and EJS. The platform supports teacher, government, and API workflows for student attendance, RFID and facial-recognition-based identification, reporting, and dropout-risk monitoring.

## Features

- Role-based authentication for teachers and government officials
- Student and school management
- Daily attendance tracking
- RFID-based attendance support
- Facial-recognition integration with `face-api.js`
- Government dashboards and attendance reports
- CSV report generation
- Chart-based analytics with Chart.js
- Dropout-risk prediction interfaces

## Tech Stack

- **Runtime:** Node.js
- **Framework:** Express.js
- **Database:** MongoDB with Mongoose
- **Views:** EJS
- **Authentication:** Express sessions and bcryptjs
- **File uploads:** Multer
- **Analytics:** Chart.js
- **Recognition:** face-api.js

## Project Structure

```text
rural-attendance/
├── middleware/       # Authentication and request middleware
├── models/           # Mongoose models
├── public/           # Static assets
├── routes/           # Auth, teacher, government, and API routes
├── views/            # EJS templates
├── server.js         # Application entry point
└── package.json      # Dependencies and scripts
```

## Prerequisites

- Node.js 18 or later
- npm
- MongoDB or a MongoDB Atlas connection

## Installation

1. Clone the repository:

```bash
git clone https://github.com/amansaini3103/rural-attendance.git
cd rural-attendance
```

2. Install dependencies:

```bash
npm install
```

3. Configure MongoDB.

   Update the database connection in `server.js`, or preferably replace the hard-coded connection with an environment variable:

```javascript
mongoose.connect(process.env.MONGODB_URI, {
  useNewUrlParser: true,
  useUnifiedTopology: true
});
```

4. Start the application:

```bash
npm start
```

For development with automatic restarts:

```bash
npm run dev
```

The application runs at `http://localhost:3000` by default.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm start` | Start the server with Node.js |
| `npm run dev` | Start the server with Nodemon |
| `npm test` | Placeholder test script; no tests are configured yet |

## Routes

- `/` — Main landing page
- `/auth` — Authentication pages and actions
- `/teacher` — Teacher dashboard and attendance workflows
- `/government` — Government dashboards and reports
- `/api` — API endpoints

## Security Notice

Before deploying this project, move database credentials and session secrets out of source control and into environment variables. Rotate any credentials that may already have been committed.

## License

MIT License. See `package.json` for package metadata.
