# Elder Care Support System

A comprehensive elder care support system designed to facilitate communication and coordination between elderly patients, their families, doctors, and caregivers.

## Features

- **Multi-role Support**: Elderly patients, family members, doctors, and caregivers
- **Appointment Management**: Schedule and manage medical appointments
- **Medication Tracking**: Track medications, dosages, and schedules
- **Real-time Notifications**: SMS and email notifications for important events
- **Profile Management**: Comprehensive user profiles with medical information
- **Dashboard Views**: Role-specific dashboards for different user types

## Tech Stack

### Backend
- Node.js
- Express.js
- MongoDB with Mongoose
- JWT Authentication
- Twilio (SMS notifications)
- Nodemailer (Email notifications)

### Frontend
- React.js
- React Router
- Axios (API calls)
- Material-UI or Bootstrap (UI components)

## Project Structure

```
elder-care-support-system/
├── backend/                          # Server-side (Node.js + Express)
│   ├── config/
│   │   └── db.js                     # MongoDB connection setup
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── userController.js
│   │   ├── doctorController.js
│   │   ├── caregiverController.js
│   │   └── appointmentController.js
│   ├── models/
│   │   ├── User.js
│   │   ├── Doctor.js
│   │   ├── Appointment.js
│   │   ├── Medication.js
│   │   └── Notification.js
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── userRoutes.js
│   │   ├── doctorRoutes.js
│   │   ├── caregiverRoutes.js
│   │   └── appointmentRoutes.js
│   ├── middleware/
│   │   └── authMiddleware.js
│   ├── server.js                     # Entry point for backend
│   └── package.json
├── frontend/                         # Client-side (React)
│   ├── public/
│   │   └── index.html
│   ├── src/
│   │   ├── components/
│   │   │   ├── Login.js
│   │   │   ├── Register.js
│   │   │   ├── ElderlyDashboard.js
│   │   │   ├── DoctorDashboard.js
│   │   │   ├── CaregiverDashboard.js
│   │   │   ├── AppointmentModule.js
│   │   │   ├── MedicationManagement.js
│   │   │   ├── Notifications.js
│   │   │   └── ProfileOverview.js
│   │   ├── pages/
│   │   │   ├── Home.js
│   │   │   ├── ForgotPassword.js
│   │   │   └── UserRoleSelection.js
│   │   ├── App.js
│   │   ├── index.js
│   │   └── api/
│   │       └── apiClient.js
│   ├── package.json
├── .env.example                      # Environment variables template
├── README.md
└── package.json                      # Root configuration
```

## Installation

### Prerequisites

- Node.js (v16 or higher)
- MongoDB (v4.4 or higher)
- npm or yarn

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd elder-care-support-system
   ```

2. **Install dependencies**
   ```bash
   npm run install-all
   ```

3. **Set up environment variables**
   ```bash
   cp .env.example .env
   ```
   
   Edit the `.env` file with your configuration:
   ```env
   # Database Configuration
   MONGODB_URI=mongodb://localhost:27017/elder-care-system
   DB_NAME=elder-care-system

   # JWT Configuration
   JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
   JWT_EXPIRE=7d

   # Server Configuration
   PORT=5000
   NODE_ENV=development

   # Frontend Configuration
   REACT_APP_API_URL=http://localhost:5000/api

   # Email Configuration (for notifications)
   EMAIL_HOST=smtp.gmail.com
   EMAIL_PORT=587
   EMAIL_USER=your-email@gmail.com
   EMAIL_PASS=your-app-password

   # Twilio Configuration (for SMS notifications)
   TWILIO_ACCOUNT_SID=your-twilio-account-sid
   TWILIO_AUTH_TOKEN=your-twilio-auth-token
   TWILIO_PHONE_NUMBER=your-twilio-phone-number
   ```

4. **Start MongoDB**
   Make sure MongoDB is running on your system:
   ```bash
   # On macOS with Homebrew
   brew services start mongodb-community

   # On Ubuntu/Debian
   sudo systemctl start mongod

   # On Windows
   net start MongoDB
   ```

5. **Start the development servers**
   ```bash
   npm run dev
   ```

   This will start both the backend (port 5000) and frontend (port 3000) servers.

6. **Access the application**
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:5000/api
   - API Health Check: http://localhost:5000/api/health

### Production Deployment

1. **Build the frontend**
   ```bash
   cd frontend
   npm run build
   ```

2. **Start the production server**
   ```bash
   cd backend
   npm start
   ```

3. **Environment Variables for Production**
   - Set `NODE_ENV=production`
   - Use a secure JWT secret
   - Configure production MongoDB URI
   - Set up proper email and SMS services

## User Roles

### Elderly Patient
- View upcoming appointments
- Track medications
- Receive notifications
- Update personal information

### Family Member
- Monitor elderly family member's health
- View appointments and medications
- Receive notifications about important events

### Doctor
- Manage patient appointments
- View patient medical history
- Update patient information
- Send notifications to patients and families

### Caregiver
- View assigned patients
- Track patient medications
- Update patient status
- Communicate with doctors and families

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - User login
- `GET /api/auth/profile` - Get current user profile
- `PUT /api/auth/profile` - Update user profile
- `PUT /api/auth/change-password` - Change password
- `POST /api/auth/forgot-password` - Request password reset
- `POST /api/auth/reset-password` - Reset password

### Users
- `GET /api/users/dashboard` - Get user dashboard data
- `GET /api/users/search` - Search users
- `GET /api/users/:id` - Get specific user
- `PUT /api/users/:id` - Update user
- `DELETE /api/users/:id` - Delete user (admin only)

### Appointments
- `GET /api/appointments` - Get all appointments
- `GET /api/appointments/user/:userId` - Get user's appointments
- `GET /api/appointments/:id` - Get specific appointment
- `POST /api/appointments` - Create appointment
- `PUT /api/appointments/:id` - Update appointment
- `PATCH /api/appointments/:id/status` - Update appointment status
- `DELETE /api/appointments/:id` - Delete appointment

### Doctors
- `GET /api/doctors` - Get all doctors
- `GET /api/doctors/:id` - Get specific doctor
- `GET /api/doctors/:doctorId/patients` - Get doctor's patients
- `GET /api/doctors/:doctorId/appointments` - Get doctor's appointments
- `GET /api/doctors/:doctorId/dashboard` - Get doctor dashboard
- `POST /api/doctors` - Create doctor profile (admin only)
- `PUT /api/doctors/:id` - Update doctor profile
- `PATCH /api/doctors/:id/availability` - Update doctor availability

### Caregivers
- `GET /api/caregivers` - Get all caregivers
- `GET /api/caregivers/:id` - Get specific caregiver
- `GET /api/caregivers/:caregiverId/patients` - Get caregiver's patients
- `GET /api/caregivers/:caregiverId/appointments` - Get caregiver's appointments
- `GET /api/caregivers/:caregiverId/dashboard` - Get caregiver dashboard
- `PUT /api/caregivers/:id` - Update caregiver profile
- `POST /api/caregivers/:caregiverId/assign/:patientId` - Assign caregiver to patient

### Medications
- `GET /api/medications` - Get all medications
- `GET /api/medications/patient/:patientId` - Get patient's medications
- `GET /api/medications/:id` - Get specific medication
- `POST /api/medications` - Add medication
- `PUT /api/medications/:id` - Update medication
- `DELETE /api/medications/:id` - Delete medication

### Notifications
- `GET /api/notifications` - Get user notifications
- `GET /api/notifications/:id` - Get specific notification
- `PATCH /api/notifications/:id/read` - Mark notification as read
- `PATCH /api/notifications/mark-all-read` - Mark all notifications as read
- `DELETE /api/notifications/:id` - Delete notification

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## License

This project is licensed under the MIT License.
