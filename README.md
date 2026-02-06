🏥 Doctor Appointment Backend API

A NestJS-based REST API for managing a doctor appointment system.
This project was developed as part of the Backend Developer Internship – Daily Task, focusing on system design, backend setup, and database connectivity.

📌 Overview

This repository demonstrates the complete setup required for a backend service, including:

Designing a complete ER diagram

Creating a Hello World API endpoint

Configuring a PostgreSQL database connection

All tasks are implemented in one single repository for clarity and ease of review.

🎯 Tasks Completed
✅ Task 1: Complete ER Diagram

Designed an ER diagram representing the doctor and patient experience

Focused on core entities such as users, doctors, patients, appointments, availability, and services

ER diagram is stored inside the docs/ folder

✅ Task 2: Hello World API Endpoint

Created a simple REST API endpoint using NestJS

Endpoint confirms the backend server is running correctly

✅ Task 3: PostgreSQL Database Connection

Installed and configured PostgreSQL locally

Integrated PostgreSQL with NestJS using TypeORM

Verified successful database connection at application startup

🧱 Project Structure
doctor-appointment-api/
│
├── docs/
│   └── er-diagram.pdf          # ER diagram for system design
│
├── src/
│   ├── app.controller.ts       # Root controller
│   ├── app.module.ts           # Root module (includes DB config)
│   ├── app.service.ts          # Root service
│   ├── main.ts                 # Application entry point
│   │
│   ├── hello/
│   │   ├── hello.controller.ts # GET /hello endpoint
│   │   ├── hello.module.ts     # Hello module
│   │   └── hello.controller.spec.ts
│
├── test/
│   └── app.e2e-spec.ts          # End-to-end tests
│
├── README.md
├── package.json
└── tsconfig.json

🛠️ Technologies Used

Framework: NestJS

Language: TypeScript

Database: PostgreSQL

ORM: TypeORM

Testing: Jest

Package Manager: npm

⚙️ Prerequisites

Make sure the following are installed on your system:

Node.js (version 18 or above)

npm

PostgreSQL (version 15 or 16)

pgAdmin 4 (comes with PostgreSQL)

📦 Installation & Setup
1️⃣ Clone the Repository
git clone https://github.com/<sarlabharath552>/doctor-appointment-api.git
cd doctor-appointment-api

2️⃣ Install Dependencies
npm install

3️⃣ PostgreSQL Setup

Ensure PostgreSQL service is running

Create a database named:

CREATE DATABASE doctor_appointment;


Update database credentials in src/app.module.ts if needed:

TypeOrmModule.forRoot({
  type: 'postgres',
  host: 'localhost',
  port: 5432,
  username: 'postgres',
  password: 'postgres',
  database: 'doctor_appointment',
  autoLoadEntities: true,
  synchronize: true,
})

▶️ Running the Application

Start the backend server:

npm run start

✅ Expected Console Output
TypeOrmModule dependencies initialized
Nest application successfully started

🔌 API Endpoints
Hello World Endpoint

Request

GET /hello


Response

{
  "message": "Hello World"
}


This endpoint verifies that:

NestJS server is running

Routing is working correctly

Backend setup is complete

🧪 Testing

Run unit tests:

npm run test


Run end-to-end tests:

npm run test:e2e


Generate test coverage report:

npm run test:cov