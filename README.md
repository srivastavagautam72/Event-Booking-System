# Event Booking System

## Demo
### **https://swiftseats.vercel.app/**

🎟️ SwiftSeats – Event Booking System
📌 Description

SwiftSeats is a full-stack Event Booking System that allows users to explore upcoming events, reserve tickets, and receive email confirmations. The platform also supports booking cancellation with automated email notifications.

The application is built using React.js (Frontend), Node.js & Express.js (Backend APIs), and MongoDB (Database) with integrated email services for real-time booking communication.

🚀 Key Requirements Implemented

✅ Browse upcoming events with detailed information

✅ Event booking and ticket reservation logic

✅ Secure data storage using MongoDB

✅ Email confirmation on successful booking

✅ Booking cancellation with email notification

✅ RESTful API for managing events and bookings

🛠️ Tech Stack & Tools Used
Frontend

React.js – Event listings and booking forms

React Router – Client-side navigation

Axios – API communication

Backend

Node.js – Server-side runtime

Express.js – REST API development

Database

MongoDB – Stores event, booking, and user data

Mongoose – MongoDB object modeling

Email Service

Nodemailer (or SendGrid) – Email notifications for bookings and cancellations

📂 **Project Structure (High-Level)
SwiftSeats/
│
├── client/              # React frontend
│   ├── components/
│   ├── pages/
│   └── routes/
│
├── server/              # Node & Express backend
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   └── config/
│
├── .env.example
├── package.json
└── README.md

⚙️ Features
👤 User Features**

Browse and view detailed event information

Book tickets securely

Receive email confirmation after booking

Cancel bookings with email notification

View booking history

🗂️ Admin / Organizer Features

Create and manage events

Update ticket availability

View bookings per event

🔌 API Documentation
Base URL
http://localhost:5000/api

1️⃣ Get All Events
GET /events

2️⃣ Get Single Event
GET /events/:id

3️⃣ Create Booking
POST /bookings


Request Body:

{
  "userId": "string",
  "eventId": "string",
  "tickets": 2,
  "email": "user@example.com"
}

4️⃣ Cancel Booking
DELETE /bookings/:id

📨 Email Notification Flow

On successful booking → Confirmation email sent

On cancellation → Cancellation email sent

Email service configured via environment variables

🔐 Environment Variables

Create a .env file in the root directory and add the following:

# Server
PORT=5000
MONGO_URI=your_mongodb_connection_string

# Email Configuration (Nodemailer Example)
EMAIL_SERVICE=gmail
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_app_password

# OR (SendGrid Example)
SENDGRID_API_KEY=your_sendgrid_api_key
EMAIL_FROM=your_verified_email@example.com

🧪 Getting Started (Setup Guide)
1️⃣ Clone the Repository
git clone https://github.com/srivastavagautam72/swiftseats.git
cd swiftseats

2️⃣ Install Dependencies
Install Backend Dependencies
cd server
npm install

Install Frontend Dependencies
cd ../client
npm install

3️⃣ Setup Environment Variables

Create a .env file in the server folder and add the required variables (see above).

4️⃣ Run the Application
Start Backend
cd server
npm start

Start Frontend
cd client
npm start


Frontend runs on:

http://localhost:3000


Backend runs on:

http://localhost:5000

📦 Deliverables

✔ Fully functional SwiftSeats Event Booking Application

✔ Email notifications for booking and cancellation

✔ MongoDB integration for event & booking storage

✔ Sample .env configuration

✔ REST API documentation

✔ Complete setup guide

📜 License

This project is licensed under the MIT License.
