# nodal
# Online Attendance Management System

A full-stack application built with the MERN stack (MongoDB, Express, React, Node.js) to manage and track student attendance.

## Features

- **Role-Based Access Control**: Separate dashboards for Admins, Teachers, and Students.
- **Attendance Tracking**: Teachers can mark and view attendance for their classes.
- **Dashboard Analytics**: Visualize attendance patterns and student performance.
- **Real-time Notifications**: Notify students/parents of absences.
- **Report Generation**: Export attendance reports in PDF/Excel format.

## Tech Stack

- **Frontend**: React.js, Vite, Tailwind CSS / Vanilla CSS.
- **Backend**: Node.js, Express.js.
- **Database**: MongoDB (Mongoose).
- **Authentication**: JSON Web Tokens (JWT).

## Getting Started

### Prerequisites

- Node.js (v16+)
- MongoDB (Local or Atlas)

### Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   ```

2. Install dependencies for the backend:
   ```bash
   cd backend
   npm install
   ```

3. Install dependencies for the frontend:
   ```bash
   cd ../frontend
   npm install
   ```

4. Set up environment variables:
   - Create a `.env` file in the `backend` directory.
   - Add your `MONGODB_URI` and `JWT_SECRET`.

### Running the Application

1. Start the backend:
   ```bash
   cd backend
   npm run dev
   ```

2. Start the frontend:
   ```bash
   cd frontend
   npm run dev
   ```

## License

ISC
